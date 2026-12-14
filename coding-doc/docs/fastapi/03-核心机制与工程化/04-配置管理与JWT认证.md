# 3.4 配置管理与 JWT 认证

> 一句话：学会用 `pydantic-settings` 从环境变量读取配置，并实现纯内存版「注册 → 登录 → Bearer Token 鉴权」完整流程。

先安装依赖（直接用 `bcrypt`，避免老库 `passlib` 与 `bcrypt 5` 不兼容）：

```bash
pip install pydantic-settings bcrypt pyjwt python-multipart
```

## 知识点 1：用 `pydantic-settings` 读取配置

密钥、端口、超时等配置不要写死在代码里。继承 `BaseSettings` 会自动按同名环境变量（不区分大小写）和 `.env` 文件读取，`@lru_cache` 保证只读一次。

```python
from functools import lru_cache

from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    app_name: str = "FastAPI Demo"
    secret_key: str = "dev-secret-change-in-production-32bytes"
    expire_minutes: int = 30
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")


@lru_cache
def get_settings() -> Settings:
    return Settings()


if __name__ == "__main__":
    print(get_settings().model_dump())
```

运行结果（无 `.env` 文件且未设置环境变量时使用默认值）：

```text
{'app_name': 'FastAPI Demo', 'secret_key': 'dev-secret-change-in-production-32bytes', 'expire_minutes': 30}
```

:::warning
生产环境必须用环境变量覆盖 `SECRET_KEY`，生成命令：`python -c "import secrets; print(secrets.token_hex(32))"`。别把 `.env` 提交到 Git。
:::

## 知识点 2：纯内存版 JWT 注册、登录与鉴权

流程：`注册（存 bcrypt 哈希）` → `登录（表单校验密码，签发 JWT）` → `请求受保护接口时带 Authorization: Bearer <token>` → `依赖校验 Token 并取出用户`。

```python
from datetime import datetime, timedelta, timezone
from typing import Annotated

import bcrypt
import jwt
from fastapi import Depends, FastAPI, HTTPException
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from fastapi.testclient import TestClient
from pydantic import BaseModel, Field

SECRET_KEY = "dev-secret-change-in-production-32bytes"
ALGORITHM = "HS256"


def hash_password(plain: str) -> str:
    return bcrypt.hashpw(plain.encode("utf-8"), bcrypt.gensalt()).decode("utf-8")


def verify_password(plain: str, hashed: str) -> bool:
    return bcrypt.checkpw(plain.encode("utf-8"), hashed.encode("utf-8"))


def create_token(username: str, minutes: int = 30) -> str:
    exp = datetime.now(timezone.utc) + timedelta(minutes=minutes)
    return jwt.encode({"sub": username, "exp": exp}, SECRET_KEY, algorithm=ALGORITHM)


oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/login")
fake_users: dict[str, dict] = {}


class RegisterIn(BaseModel):
    username: str = Field(min_length=2)
    password: str = Field(min_length=6)


app = FastAPI()


@app.post("/register", status_code=201)
def register(body: RegisterIn):
    if body.username in fake_users:
        raise HTTPException(status_code=409, detail="用户名已存在")
    fake_users[body.username] = {"username": body.username, "hashed": hash_password(body.password)}
    return {"username": body.username}


@app.post("/login")
def login(form: Annotated[OAuth2PasswordRequestForm, Depends()]):
    user = fake_users.get(form.username)
    if not user or not verify_password(form.password, user["hashed"]):
        raise HTTPException(status_code=401, detail="用户名或密码错误")
    return {"access_token": create_token(user["username"]), "token_type": "bearer"}


def get_current_user(token: Annotated[str, Depends(oauth2_scheme)]) -> str:
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        username = payload.get("sub")
        if not username or username not in fake_users:
            raise HTTPException(status_code=401, detail="无效凭证")
        return username
    except jwt.InvalidTokenError:
        raise HTTPException(status_code=401, detail="Token 无效或已过期")


@app.get("/me")
def me(current_user: Annotated[str, Depends(get_current_user)]):
    return {"username": current_user}


if __name__ == "__main__":
    c = TestClient(app)
    print("register:", c.post("/register", json={"username": "alice", "password": "password123"}).status_code)
    print("dup:", c.post("/register", json={"username": "alice", "password": "password123"}).status_code)
    print("bad pwd:", c.post("/login", data={"username": "alice", "password": "wrong"}).status_code)
    r_tok = c.post("/login", data={"username": "alice", "password": "password123"})
    tok = r_tok.json()["access_token"]
    print("login:", r_tok.status_code, r_tok.json()["token_type"], "len=", len(tok))
    print("me ok:", c.get("/me", headers={"Authorization": f"Bearer {tok}"}).json())
    print("me no tok:", c.get("/me").status_code, c.get("/me").json())
    print("me bad tok:", c.get("/me", headers={"Authorization": "Bearer abc.def.ghi"}).status_code, c.get("/me", headers={"Authorization": "Bearer abc.def.ghi"}).json())
```

运行结果（`access_token` 每次签发内容不同，但长度与格式一致）：

```text
register: 201
dup: 409
bad pwd: 401
login: 200 bearer len= 124
me ok: {'username': 'alice'}
me no tok: 401 {'detail': 'Not authenticated'}
me bad tok: 401 {'detail': 'Token 无效或已过期'}
```

:::tip
需要持久化用户表时，把 `fake_users` 字典换成数据库查询即可（见 [SQLAlchemy 2.0 教程](../../sqlalchemy/)）。
:::

## 常见错误

### 1. 用 JSON 调 `OAuth2PasswordRequestForm` 登录接口

`OAuth2PasswordRequestForm` 接收的是**表单数据**（`data=...`），发 JSON 会返回 `422`。在 `/docs` 点右上角 **Authorize** 按钮时会自动发表单。

### 2. 用 `passlib` 搭 `bcrypt 5` 报错

老版 `passlib` 未适配 `bcrypt 4+/5+`，会出现 `AttributeError: module 'bcrypt' has no attribute '__about__'`。✅ 直接调用 `bcrypt.hashpw` 和 `bcrypt.checkpw`。

## 小结

- 用 `BaseSettings` + `.env` 集中管理配置，禁止把生产密钥写进代码。
- 密码只存 `bcrypt` 哈希，不存明文；JWT 用 `pyjwt` 签发并设置过期时间 `exp`。
- 受保护接口通过 `Depends(get_current_user)` 校验 `Authorization: Bearer` 请求头。

## 练习

1. 把 `create_token` 的 `minutes` 改成 `-1`（已过期），调用 `/me` 验证是否返回 `401`。

<details>
<summary>参考答案</summary>

```python
from datetime import datetime, timedelta, timezone

import jwt

key = "dev-secret-change-in-production-32bytes"
expired = jwt.encode(
    {"sub": "alice", "exp": datetime.now(timezone.utc) + timedelta(minutes=-1)},
    key,
    algorithm="HS256",
)
try:
    jwt.decode(expired, key, algorithms=["HS256"])
except jwt.ExpiredSignatureError:
    print("401 Token 已过期")
```

输出：

```text
401 Token 已过期
```

</details>
