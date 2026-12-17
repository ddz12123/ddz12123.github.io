# 4.3 JWT 认证与权限控制

**JWT（JSON Web Token）**是最常见的无状态接口鉴权方案：服务器验证密码后签发一段带签名和过期时间的字符串，前端每次请求放在 `Authorization: Bearer <token>` 头里发回。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as FastAPI
    C->>S: POST /login（表单：用户名 + 密码）
    S-->>C: 返回 JWT access_token
    C->>S: GET /me（Header: Authorization: Bearer token）
    S->>S: 验签 + 查过期时间 + 取用户信息
    S-->>C: 200 返回当前用户 / 401 拒绝
```

## 1. 安装依赖

直接用 **`bcrypt`**（避免老库 `passlib` 与新版 `bcrypt 4+/5+` 报错不兼容）和 **`pyjwt`**：

```bash
python -m pip install bcrypt pyjwt python-multipart
```

## 2. 完整可运行实现（直接衔接 4.2 的 `get_settings()`）

下面实现了：**注册（存 bcrypt 哈希） → 登录签发 JWT → `401` 认证依赖 → `403` 管理员角色校验依赖**。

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

# 演示用内存表；接数据库时替换为 SQLAlchemy 查询（见 SQLAlchemy 教程）
users_db: dict[str, dict] = {}

app = FastAPI()


def hash_password(plain: str) -> str:
    return bcrypt.hashpw(plain.encode("utf-8"), bcrypt.gensalt()).decode("utf-8")


def verify_password(plain: str, hashed: str) -> bool:
    return bcrypt.checkpw(plain.encode("utf-8"), hashed.encode("utf-8"))


def create_access_token(username: str, role: str, settings: Settings) -> str:
    exp = datetime.now(timezone.utc) + timedelta(minutes=settings.access_token_expire_minutes)
    payload = {"sub": username, "role": role, "exp": exp}
    return jwt.encode(payload, settings.secret_key, algorithm=ALGORITHM)


class RegisterIn(BaseModel):
    username: str = Field(min_length=2, max_length=32)
    password: str = Field(min_length=6)
    role: str = "user"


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
        raise HTTPException(status_code=401, detail="用户名或密码错误")
    token = create_access_token(user["username"], user["role"], settings)
    return {"access_token": token, "token_type": "bearer"}


# 认证（你是谁？失败返回 401）
def get_current_user(
    token: Annotated[str, Depends(oauth2_scheme)],
    settings: Annotated[Settings, Depends(get_settings)],
) -> dict:
    try:
        payload = jwt.decode(token, settings.secret_key, algorithms=[ALGORITHM])
        username = payload.get("sub")
        user = users_db.get(username) if username else None
        if not user:
            raise HTTPException(status_code=401, detail="无效凭证")
        return {"username": user["username"], "role": user["role"]}
    except jwt.InvalidTokenError:
        raise HTTPException(status_code=401, detail="Token 无效或已过期")


# 授权（你有没有权限？失败返回 403）
def require_admin(user: Annotated[dict, Depends(get_current_user)]) -> dict:
    if user["role"] != "admin":
        raise HTTPException(status_code=403, detail="需要管理员权限")
    return user


@app.get("/me")
def me(user: Annotated[dict, Depends(get_current_user)]):
    return user


@app.get("/admin/stats")
def admin_stats(admin: Annotated[dict, Depends(require_admin)]):
    return {"operator": admin["username"], "user_count": len(users_db)}
```

> **安全提醒**：真实项目中注册接口不能让用户自己传 `role="admin"`！上面的 `role` 字段仅为了方便演示 `403` 与 `200` 对比。

## 3. `curl` 验证全链路

```bash
# 1. 注册普通用户
curl -X POST http://127.0.0.1:8000/register \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","password":"password123"}'

# 2. 登录（注意：必须用表单 -d，不能发 JSON！）
curl -X POST http://127.0.0.1:8000/login -d "username=alice&password=password123"

# 3. 携 Token 访问 /me（200）和 /admin/stats（403）
curl -H "Authorization: Bearer <你的token>" http://127.0.0.1:8000/me
curl -i -H "Authorization: Bearer <你的token>" http://127.0.0.1:8000/admin/stats
```

（在浏览器打开 `/docs`，点右上角 **Authorize** 填入账号密码，会自动完成表单登录并给后续请求带上 Token。）

## 常见坑

| 报错 / 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| 调 `/login` 返回 `422` | 给 `OAuth2PasswordRequestForm` 发了 JSON | 改用表单提交（`curl -d` / `httpx data=`） |
| `AttributeError: module 'bcrypt' has no attribute '__about__'` | 旧版 `passlib` 不兼容新版 `bcrypt` | 直接用 `bcrypt.hashpw` / `bcrypt.checkpw` |
| `401` 和 `403` 混用 | 没分清“未登录”和“无权限” | 未带/无效 Token 回 `401`，已登录但角色不够回 `403` |

## 本节小结

- 密码永远存 **`bcrypt` 哈希**，绝不存明文；
- JWT 签发与校验统一使用 `settings.secret_key` 并设置 `exp` 过期时间；
- 认证（`get_current_user` → `401`）和授权（`require_admin` → `403`）通过嵌套 `Depends` 清晰分层。
