# 5.1 用户认证（JWT）

认证用于确认请求者身份。JWT 方案：用户登录后服务器签发一个签名的 Token，客户端之后每次请求在请求头带上它，服务器验签即可识别用户，无需在服务端保存会话。密码只存哈希。

## 1. Token 认证流程

HTTP 是无状态的，服务器不会记住谁登录过，Token 补上了这一步：

```text
1. 登录：客户端发用户名密码 → 服务器验证通过 → 签发一个 Token（一串加密字符串）
2. 之后每次请求：客户端在请求头带上 Token
   Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
3. 服务器验证 Token 有效 → 知道你是谁 → 放行
```

JWT（JSON Web Token）是最常用的 Token 格式，由三段组成：`头部.载荷.签名`。载荷存用户标识与过期时间；签名用服务器密钥生成，没有密钥无法伪造，因此服务器不用存储 Token，验签即可信任。

JWT 的载荷只是 Base64 编码，不是加密，任何人都能解码看到内容。载荷里只放用户 id 这类标识，不放敏感信息。

## 2. 安装依赖

```bash
pip install pyjwt "pwdlib[bcrypt]"
```

- `pyjwt`：生成和验证 JWT。
- `pwdlib[bcrypt]`：密码哈希库（FastAPI 官方文档当前推荐，老教程用的 passlib 已停止维护）。

## 3. 密码哈希存储

密码不能明文存储：数据库泄露会连带其他网站的同密码账号。正确做法是存 bcrypt 哈希——单向不可逆、每次加盐（同一密码两次哈希结果不同），验证时用专门的 verify 函数比对。

## 4. app/security.py：密码哈希与 JWT

安全相关工具集中在一个文件：

```python
from datetime import datetime, timedelta, timezone

import jwt
from pwdlib import PasswordHash

# ---------- 密码哈希 ----------

password_hash = PasswordHash.recommended()   # 默认使用 bcrypt 系算法


def hash_password(password: str) -> str:
    return password_hash.hash(password)


def verify_password(plain: str, hashed: str) -> bool:
    return password_hash.verify(plain, hashed)


# ---------- JWT ----------

# 密钥：签名用。生产环境必须换成随机长字符串并放环境变量！
# 生成方法：python -c "import secrets; print(secrets.token_hex(32))"
SECRET_KEY = "09d25e094faa6ca2556c818166b7a9563b93f7099f6f0f4caa6cf63b88e8d3e7"
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 60 * 24   # Token 有效期：1 天


def create_access_token(user_id: int) -> str:
    payload = {
        "sub": str(user_id),   # subject：JWT 规范要求是字符串
        "exp": datetime.now(timezone.utc)
        + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES),
    }
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)


def decode_access_token(token: str) -> int | None:
    """验证 Token，成功返回 user_id，失败（过期/伪造）返回 None"""
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        return int(payload["sub"])
    except (jwt.InvalidTokenError, KeyError, ValueError):
        return None
```

创建用户的地方改为导入真实现：

```python
# app/crud.py 顶部删掉占位的 hash_password，改为导入真实现
from app.security import hash_password
```

用占位哈希创建的用户无法用新逻辑登录，学习环境删掉 `blog.db` 重建即可。

## 5. 登录接口：app/routers/auth.py

FastAPI 对 OAuth2 密码模式有内置支持，登录接口按规范接收**表单**（表单用法见 2.5）：

```python
from typing import Annotated

from fastapi import APIRouter, Depends, HTTPException
from fastapi.security import OAuth2PasswordRequestForm
from pydantic import BaseModel

from app import crud
from app.database import SessionDep
from app.security import create_access_token, verify_password

router = APIRouter(tags=["认证"])


class Token(BaseModel):
    access_token: str
    token_type: str = "bearer"


@router.post("/login", response_model=Token)
def login(
    form: Annotated[OAuth2PasswordRequestForm, Depends()],
    db: SessionDep,
):
    """登录：用户名 + 密码 → Token"""
    user = crud.get_user_by_username(db, form.username)
    # 用户不存在和密码错误返回同一句话，不泄露用户名是否存在
    if user is None or not verify_password(form.password, user.hashed_password):
        raise HTTPException(status_code=401, detail="用户名或密码错误")
    if not user.is_active:
        raise HTTPException(status_code=403, detail="账号已被禁用")
    return Token(access_token=create_access_token(user.id))
```

`OAuth2PasswordRequestForm` 是 FastAPI 内置依赖，自动解析表单里的 `username` 和 `password` 字段。

## 6. 鉴权依赖：获取当前登录用户

写一个依赖，任何接口挂上它就要求登录：

```python
# app/deps.py（存放公共依赖）
from typing import Annotated

from fastapi import Depends, HTTPException
from fastapi.security import OAuth2PasswordBearer

from app import crud, models
from app.database import SessionDep
from app.security import decode_access_token

# tokenUrl 指向登录接口，/docs 右上角据此显示 Authorize 按钮
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/login")


def get_current_user(
    token: Annotated[str, Depends(oauth2_scheme)],
    db: SessionDep,
) -> models.User:
    """从请求头解析 Token → 返回当前登录用户。失败一律 401。"""
    user_id = decode_access_token(token)
    if user_id is None:
        raise HTTPException(
            status_code=401,
            detail="无效或过期的登录凭证",
            headers={"WWW-Authenticate": "Bearer"},
        )
    user = crud.get_user(db, user_id)
    if user is None or not user.is_active:
        raise HTTPException(status_code=401, detail="用户不存在或已禁用")
    return user


# 类型别名：接口里写 current_user: CurrentUser 即可
CurrentUser = Annotated[models.User, Depends(get_current_user)]
```

`OAuth2PasswordBearer` 只做一件事：从请求头 `Authorization: Bearer xxx` 中取出 xxx，没带这个头直接 401。验签与查用户由上面的依赖完成。

## 7. 文章接口：登录才能发、只能改自己的

```python
from app.deps import CurrentUser

# 发文章：作者取当前登录用户，不再由前端传 author_id
# （schemas.PostCreate 里的 author_id 字段随之删掉）
@router.post("", response_model=schemas.PostOut, status_code=status.HTTP_201_CREATED)
def create_post(post_in: schemas.PostCreate, db: SessionDep, current_user: CurrentUser):
    return crud.create_post(db, post_in, author_id=current_user.id)


# 改文章：必须是作者本人
@router.patch("/{post_id}", response_model=schemas.PostOut)
def update_post(
    post_id: int, post_in: schemas.PostUpdate, db: SessionDep, current_user: CurrentUser
):
    post = crud.get_post(db, post_id)
    if post is None:
        raise HTTPException(status_code=404, detail="文章不存在")
    if post.author_id != current_user.id:
        raise HTTPException(status_code=403, detail="只能修改自己的文章")
    return crud.update_post(db, post, post_in)
```

删除接口在 404 检查之后再加一层作者校验：

```python
@router.delete("/{post_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_post(post_id: int, db: SessionDep, current_user: CurrentUser):
    """删除文章（仅作者本人）"""
    post = crud.get_post(db, post_id)
    if post is None:
        raise HTTPException(status_code=404, detail="文章不存在")
    if post.author_id != current_user.id:
        raise HTTPException(status_code=403, detail="只能删除自己的文章")
    crud.delete_post(db, post)
```

`DELETE /posts/{post_id}` 的四种结果：

| 请求情况 | 状态码 | 由谁拦下 |
|---|---|---|
| 没带 Token | 401 | `CurrentUser` 依赖 |
| 文章不存在 | 404 | 第一层 if |
| 登录了但不是作者 | 403 | 第二层 if |
| 作者本人删除 | 204 | 成功 |

`crud.create_post` 改为接收 `author_id` 参数：

```python
def create_post(db: Session, post_in: schemas.PostCreate, author_id: int) -> models.Post:
    post = models.Post(
        title=post_in.title,
        content=post_in.content,
        published=post_in.published,
        author_id=author_id,
        tags=get_or_create_tags(db, post_in.tags),
    )
    ...
```

「我是谁」接口放在 `routers/users.py`，注意定义在 `/{user_id}` 之前：

```python
from app.deps import CurrentUser

@router.get("/me", response_model=schemas.UserOut)
def read_me(current_user: CurrentUser):
    return current_user
```

在 `app/main.py` 挂载 auth 路由：

```python
# app/main.py
from app.routers import auth, posts, users   # 导入列表里加上 auth

app.include_router(users.router)
app.include_router(posts.router)
app.include_router(auth.router)              # 提供 POST /login
```

重启后 `/docs` 的「认证」分组下多出 `POST /login`，右上角出现 Authorize 按钮（来自 `tokenUrl="/login"`）。

## 8. 在 /docs 中测试

1. `POST /users` 注册一个新用户。
2. 点右上角 Authorize 按钮，输入用户名密码；登录成功后 Swagger 自动在后续请求带上 Token。
3. `GET /users/me` → 返回自己的信息。
4. `POST /posts` 发文章 → 成功，author 是自己。
5. 点 Authorize 里的 Logout 后再发 → 401。
6. 用另一个账号登录，`PATCH` 第一个人的文章 → 403。

命令行验证：

```bash
# 登录拿 token（表单格式）
curl -X POST http://127.0.0.1:8000/login -d "username=xiaoming&password=123456"

# 带 token 访问
curl http://127.0.0.1:8000/users/me -H "Authorization: Bearer <粘贴token>"
```

## 本章小结

- 密码用 bcrypt 哈希存储，登录时 verify 比对；错误信息不区分「用户不存在」与「密码错误」。
- JWT 是服务器用密钥签名的通行证，载荷放 user_id 和过期时间，可读不可伪造。
- `OAuth2PasswordBearer` 提取 Token，自写依赖验签查用户，`CurrentUser` 别名复用。
- 鉴权 = 挂依赖（401 未登录），授权 = 业务检查（403 不是自己的资源）。
- `SECRET_KEY` 生产环境用随机值并由环境变量注入。