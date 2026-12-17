# 4.3 JWT 认证与 RBAC 权限控制

HTTP 本身无状态。本节说明 JWT（RFC 7519）与 Session Cookie 的取舍、`bcrypt` 哈希细节、`pyjwt` 签发校验防攻击要点、OAuth2 密码表单依赖以及 `401` / `403` RBAC 分层实现。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as FastAPI
    C->>S: POST /login（application/x-www-form-urlencoded）
    S->>S: bcrypt.checkpw 校验密码哈希
    S-->>C: 返回 signed JWT access_token
    C->>S: GET /admin/stats（Header: Authorization: Bearer TOKEN）
    S->>S: jwt.decode（验签 + exp + algorithms 白名单）
    S->>S: 角色校验（401 vs 403）
    S-->>C: 200 / 401 / 403
```

## 1. JWT vs 服务端 Session Cookie

| 维度 | JWT（无状态 Bearer Token） | Session Cookie（有状态，如存 Redis） |
| --- | --- | --- |
| 服务端存储 | 无需查会话表（适合多服务校验） | 需集中存储（Redis/DB） |
| 主动吊销 / 强制踢下线 | **困难**（到期前持续有效，需额外黑名单或短有效期） | **简单**（直接删除服务端 Session 记录） |
| CSRF 风险 | 存于内存/Authorization 头时不受 CSRF 影响 | 浏览器自动带 Cookie，须配合 `SameSite` + CSRF token |
| XSS 风险 | 若存 `localStorage` 可被 JS 读取 | 配置 `HttpOnly` 后 JS 不可读取 |

> 生产中 JWT 常配合**短有效期 Access Token（15~30 分钟）+ 可吊销 Refresh Token（7~30 天，存 DB/Redis 或 `HttpOnly` Cookie 并做轮换 Rotation）**使用，兼顾无状态性能与注销/封号能力。

## 2. 安装依赖

```bash
python -m pip install bcrypt pyjwt python-multipart
```

直接使用 `bcrypt` 而非 `passlib`（后者长期未维护，与 `bcrypt >= 4.0` 存在兼容性报错）。

## 3. 密码哈希：`bcrypt` 工作机制与截断限制

- 输出为 60 字符 ASCII 字符串，格式：`$2b$<cost>$<22字符盐><31字符哈希>`。
- 默认 `bcrypt.gensalt(rounds=12)`（2¹² 次迭代），盐随机嵌入输出字符串中，相同明文每次哈希结果不同，`checkpw` 会自动从存储串中提取盐并做**常量时间比较**（防时序攻击）。
- **72 字节截断限制**：`bcrypt` 底层仅读取密码前 **72 字节**（UTF-8 编码后）。超过 72 字节的输入会被截断或在高版本 `bcrypt` 中抛 `ValueError`；接口校验应限制 `max_length=72`（按字节校验），或改用 `argon2-cffi`（OWASP 首选新算法）。

```python
import bcrypt


def hash_password(plain: str) -> str:
    return bcrypt.hashpw(plain.encode("utf-8"), bcrypt.gensalt(rounds=12)).decode("utf-8")


def verify_password(plain: str, hashed: str) -> bool:
    return bcrypt.checkpw(plain.encode("utf-8"), hashed.encode("utf-8"))
```

## 4. JWT（RFC 7519）结构、Claims 与验签安全

JWT 由三段 Base64URL 编码文本以 `.` 拼接：`Header.Payload.Signature`：

- **Header**：`{"alg": "HS256", "typ": "JWT"}`
- **Payload**：可读明文 JSON（**绝非加密**，禁止写入密码、手机号等敏感数据）。常用标准注册声明（Registered Claims）：
  - `sub`（Subject）：用户唯一标识（推荐不可变的 `user_id` 字符串而非可修改的用户名）
  - `exp`（Expiration Time）：UTC Unix 过期时间戳（**必设**）
  - `iat`（Issued At）：签发时间
  - `iss` / `aud`（Issuer / Audience）：签发方与受众（多服务场景校验）
  - `jti`（JWT ID）：唯一令牌 ID（用于黑名单吊销/审计）
- **Signature**：对称算法 `HS256` 使用共享 `SECRET_KEY` 计算 HMAC-SHA256；微服务跨信任域校验推荐非对称算法 **`RS256` / `EdDSA`**（认证中心持私钥签发，业务服务仅持公钥验签）。

**验签安全要点**：
- 调用 `jwt.decode(token, key, algorithms=[ALGORITHM])` 时**必须显式传算法白名单列表**（防止 `alg: none` 或 RS256→HS256 算法混淆攻击）；
- 时间统一使用 **`datetime.now(timezone.utc)`**；
- 校验失败统一捕获 `jwt.InvalidTokenError`（涵盖 `ExpiredSignatureError`、`InvalidSignatureError`、`DecodeError` 等子类）。

## 5. `OAuth2PasswordBearer` 与 `OAuth2PasswordRequestForm`

- `OAuth2PasswordBearer(tokenUrl="/login", auto_error=True)`：
  - 从 `Authorization` 请求头提取 `Bearer <token>`；缺失或非 `Bearer` 前缀时，在 `auto_error=True`（默认）下直接返回 **`401`** 并附带 `WWW-Authenticate: Bearer` 响应头；
  - 在 OpenAPI 中注册 Bearer 密码模式，启用 `/docs` 右上角 **Authorize** 按钮。
  - 若需支持“可选登录”端点（游客与登录用户都能访问），设 `auto_error=False` 并在依赖内判断 `token is None`。
- `OAuth2PasswordRequestForm`：按 OAuth2 RFC 6749 规范解析 **`application/x-www-form-urlencoded`** 表单中的 `username`、`password` 字段（**不接收 JSON**）。

## 6. 完整实现（对接 4.2 的 `Settings` 与 RBAC 工厂）

认证（`401`：你是谁？）与授权（`403`：权限是否足够？）通过嵌套 `Depends` 分离：

```python
from datetime import datetime, timedelta, timezone
from typing import Annotated

import bcrypt
import jwt
from fastapi import Depends, FastAPI, HTTPException
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from pydantic import BaseModel, Field

from app.core.config import Settings, get_settings

ALGORITHM = "HS256"
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/login")

# 演示用内存表；接数据库时替换为 SQLAlchemy Repository 查询
users_db: dict[str, dict] = {}
app = FastAPI()


def hash_password(plain: str) -> str:
    return bcrypt.hashpw(plain.encode("utf-8"), bcrypt.gensalt(rounds=12)).decode("utf-8")


def verify_password(plain: str, hashed: str) -> bool:
    return bcrypt.checkpw(plain.encode("utf-8"), hashed.encode("utf-8"))


def create_access_token(username: str, role: str, settings: Settings) -> str:
    now = datetime.now(timezone.utc)
    payload = {
        "sub": username,
        "role": role,
        "iat": now,
        "exp": now + timedelta(minutes=settings.access_token_expire_minutes),
    }
    return jwt.encode(payload, settings.secret_key.get_secret_value(), algorithm=ALGORITHM)


class RegisterIn(BaseModel):
    username: str = Field(min_length=2, max_length=32)
    password: str = Field(min_length=6, max_length=72)
    role: str = "user"  # 仅用于演示 403/200 对比；生产注册接口禁止由客户端指定 role


@app.post("/register", status_code=201)
def register(body: RegisterIn):
    if body.username in users_db:
        raise HTTPException(status_code=409, detail="用户名已存在")
    users_db[body.username] = {
        "username": body.username,
        "hashed": hash_password(body.password),
        "role": body.role,
    }
    return {"username": body.username, "role": body.role}


@app.post("/login")
def login(
    form: Annotated[OAuth2PasswordRequestForm, Depends()],
    settings: Annotated[Settings, Depends(get_settings)],
):
    user = users_db.get(form.username)
    if not user or not verify_password(form.password, user["hashed"]):
        # 不区分“用户不存在”与“密码错误”，防账号枚举
        raise HTTPException(
            status_code=401,
            detail="用户名或密码错误",
            headers={"WWW-Authenticate": "Bearer"},
        )
    token = create_access_token(user["username"], user["role"], settings)
    return {"access_token": token, "token_type": "bearer"}


def get_current_user(
    token: Annotated[str, Depends(oauth2_scheme)],
    settings: Annotated[Settings, Depends(get_settings)],
) -> dict:
    credentials_exc = HTTPException(
        status_code=401,
        detail="Token 无效或已过期",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        payload = jwt.decode(
            token,
            settings.secret_key.get_secret_value(),
            algorithms=[ALGORITHM],
        )
        username = payload.get("sub")
    except jwt.InvalidTokenError:
        raise credentials_exc

    user = users_db.get(username) if isinstance(username, str) else None
    if not user:
        raise credentials_exc
    return {"username": user["username"], "role": user["role"]}


def require_roles(*allowed: str):
    def _checker(user: Annotated[dict, Depends(get_current_user)]) -> dict:
        if user["role"] not in allowed:
            raise HTTPException(status_code=403, detail="权限不足")
        return user

    return _checker


@app.get("/me")
def me(user: Annotated[dict, Depends(get_current_user)]):
    return user


@app.get("/admin/stats")
def admin_stats(admin: Annotated[dict, Depends(require_roles("admin"))]):
    return {"operator": admin["username"], "user_count": len(users_db)}
```

## 7. `curl` 验证

```bash
curl -X POST http://127.0.0.1:8000/register \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","password":"password123"}'

# 必须使用表单 -d，不能传 JSON
curl -X POST http://127.0.0.1:8000/login -d "username=alice&password=password123"

curl -H "Authorization: Bearer <token>" http://127.0.0.1:8000/me
curl -i -H "Authorization: Bearer <token>" http://127.0.0.1:8000/admin/stats
```

## 常见坑

| 报错 / 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `/login` 返回 `422` | 给 `OAuth2PasswordRequestForm` 发送了 JSON | 改为 `application/x-www-form-urlencoded`（`curl -d` / `httpx data=`） |
| `AttributeError: module 'bcrypt' has no attribute '__about__'` | 使用了过时的 `passlib` | 直接调用 `bcrypt.hashpw` / `bcrypt.checkpw` |
| `jwt.decode` 报 `TypeError: Expected a string or bytes` | 直接传入 `SecretStr` 对象 | 调用 `settings.secret_key.get_secret_value()` |
| 密码超长抛错或后半段不参与校验 | `bcrypt` 72 字节输入上限 | 限制 `max_length=72`（字节）或迁移至 `argon2-cffi` |
| 混用 `401` 与 `403` | 未区分认证与授权 | 凭证缺失/无效/过期回 `401`（带 `WWW-Authenticate: Bearer`）；权限不足回 `403` |

## 本节小结

- 密码用 `bcrypt`（注意 72 字节限制）或 `argon2` 哈希存储；登录错误信息统一不区分账号/密码错误。
- JWT Payload 仅 Base64 编码非加密，必设 `exp`、`algorithms=[ALGORITHM]` 白名单与 `WWW-Authenticate: Bearer`。
- `get_current_user`（`401`）与 `require_roles(...)`（`403`）通过嵌套 `Depends` 分层；`SecretStr` 须调用 `.get_secret_value()`。
