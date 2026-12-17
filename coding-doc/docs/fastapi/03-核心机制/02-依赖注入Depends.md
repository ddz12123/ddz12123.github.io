# 3.2 依赖注入（Depends）

**依赖注入（`Depends`）**是 FastAPI 最招牌的设计：把**分页参数、鉴权校验、数据库连接、业务 Service 创建与资源清理**抽成一个个可复用函数，框架在每次请求时自动按依赖关系组装并传入接口。

```mermaid
flowchart LR
    DB["get_db()<br/>yield 会话 + finally 关闭"] --> Svc["get_service(db)"]
    Auth["get_current_user()"] --> Route["接口函数"]
    Svc --> Route
```

## 1. 公共参数依赖 + `Annotated` 复用

```python
from typing import Annotated

from fastapi import Depends, FastAPI, Query

app = FastAPI()


def common_page(
    page: Annotated[int, Query(ge=1)] = 1,
    size: Annotated[int, Query(ge=1, le=50)] = 10,
):
    return {"page": page, "size": size}


# 起个类型别名，后面所有列表接口直接写 p: PageDep
PageDep = Annotated[dict, Depends(common_page)]


@app.get("/articles")
def list_articles(p: PageDep):
    return {"resource": "articles", **p}


@app.get("/comments")
def list_comments(p: PageDep):
    return {"resource": "comments", **p}
```

`/docs` 会自动识别出 `page` 和 `size` 两个查询参数并带上校验范围。

## 2. `yield` 依赖：请求前打开、响应后自动关闭

像数据库连接、临时文件这类需要收尾的资源，用 `yield` + `try / finally` 写成依赖函数：

```python
from typing import Annotated

from fastapi import Depends, FastAPI

app = FastAPI()


def get_session():
    session = {"connected": True}  # 请求进来时：打开资源
    try:
        yield session              # 把资源交给接口函数使用
    finally:
        session["connected"] = False  # 响应返回后：无论成功报错都会清理


@app.get("/data")
def read_data(session: Annotated[dict, Depends(get_session)]):
    return {"connected": session["connected"]}
```

> 依赖还可以**多层嵌套**（例如 `get_service` 的参数里写 `Depends(get_session)`），同一个请求内默认会缓存结果——多个地方同时依赖 `get_session()` 也只会创建和关闭**一次**。

## 3. 不需要返回值的依赖：挂在路由/分组/全局

如果某个依赖只负责检查（比如校验请求头、鉴权），函数里用不到它的返回值，可以直接挂在装饰器或 `FastAPI` / `APIRouter` 上：

```python
from typing import Annotated

from fastapi import Depends, FastAPI, Header, HTTPException

app = FastAPI()


def check_api_key(x_api_key: Annotated[str | None, Header()] = None):
    if x_api_key != "secret-key":
        raise HTTPException(status_code=401, detail="API Key 无效")


@app.get("/secret", dependencies=[Depends(check_api_key)])
def secret():
    return {"ok": True}
```

**常见坑**：写成 `x_api_key: Annotated[str, Header()]`（不给默认值 `= None`）时，客户端漏传请求头会先报 **`422`** 而不是 **`401`**！想自己控状态码就设为 `str | None = None`。

## 4. 测试利器：`dependency_overrides`

写单元测试时，可以一行把真实依赖（如数据库、第三方客户端）替换成假实现，完全不用改业务代码（完整用法见 5.2）：

```python
app.dependency_overrides[get_session] = lambda: {"connected": True, "fake": True}
# 测试结束后记得清理：
app.dependency_overrides.clear()
```

## 本节小结

- `Depends` 把重复参数、鉴权、资源创建/清理抽离出路由函数；
- 推荐用 `PageDep = Annotated[dict, Depends(common_page)]` 定义可复用别名；
- 资源管理用 `yield` + `try/finally`，同一次请求内默认复用同一依赖实例；
- 仅校验不取值的依赖放进 `dependencies=[Depends(...)]`；测试时用 `app.dependency_overrides` 替换。
