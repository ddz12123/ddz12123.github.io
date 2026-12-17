# 3.2 依赖注入（Depends）与生命周期

FastAPI 的 `Depends` 基于参数签名构建**有向无环图（DAG）**，在每次请求进入路由前按拓扑顺序解析并注入共享参数、鉴权结果、数据库会话与服务实例，并自动合并至 OpenAPI Schema。

## 1. 公共依赖与 `Annotated` 类型别名

```python
from typing import Annotated

from fastapi import Depends, FastAPI, Query

app = FastAPI()


def common_page(
    page: Annotated[int, Query(ge=1)] = 1,
    size: Annotated[int, Query(ge=1, le=50)] = 10,
):
    return {"page": page, "size": size}


PageDep = Annotated[dict, Depends(common_page)]


@app.get("/articles")
def list_articles(p: PageDep):
    return {"resource": "articles", **p}


@app.get("/comments")
def list_comments(p: PageDep):
    return {"resource": "comments", **p}
```

- FastAPI 会递归检查 `common_page` 的签名，因此 `page` 和 `size` 的校验及 `/docs` 展示完全保留。
- 推荐以 `Annotated[ReturnType, Depends(fn)]` 定义可复用别名，避免旧式 `p: dict = Depends(common_page)` 带来的默认值与类型检查器冲突。

## 2. 依赖图解析与请求内缓存（`use_cache`）

```mermaid
flowchart LR
    DB["get_db()"] --> Repo["get_repo(db)"]
    DB --> Audit["get_audit_logger(db)"]
    Repo --> Route["路由函数"]
    Audit --> Route
```

- **默认 `use_cache=True`**：在同一次 HTTP 请求内，即便多个子依赖与路由同时声明 `Depends(get_db)`，FastAPI 也**仅执行一次 `get_db()`**，并复用同一返回值。
- 仅在确实需要每次注入都获取全新实例时，显式指定 `Depends(fn, use_cache=False)`。

## 3. `yield` 依赖的资源清理与异常传播

含 `yield` 的依赖在路由前后执行 setup 与 teardown：

```python
from typing import Annotated

from fastapi import Depends, FastAPI

app = FastAPI()


def get_session():
    session = {"connected": True}  # setup：路由执行前
    try:
        yield session              # 注入返回值
    except Exception:
        # 路由中抛出的未捕获异常会被 throw 进此处，可用于 rollback
        raise
    finally:
        session["connected"] = False  # teardown：无论成败均执行


@app.get("/data")
def read_data(session: Annotated[dict, Depends(get_session)]):
    return {"connected": session["connected"]}
```

执行时序（FastAPI ≥ 0.106 / 0.118+）：
1. 执行 `yield` 之前代码（setup）；
2. 将值注入路由函数（及下游子依赖）；
3. 路由函数执行完毕（若抛异常则传入 `except` 块）；
4. 执行 `finally` 清理代码（在响应发送阶段执行；注意 `BackgroundTasks` 运行时若需独立资源，勿复用已在 `finally` 关闭的 `Session`）。

> 若 `yield` 依赖是普通同步 `def`，setup 与 teardown 在线程池中运行；若为 `async def`，在事件循环中运行。

## 4. 类依赖与带参依赖工厂

### 类依赖（参数即构造器 `__init__`）

```python
class Pagination:
    def __init__(
        self,
        page: Annotated[int, Query(ge=1)] = 1,
        size: Annotated[int, Query(ge=1, le=50)] = 10,
    ) -> None:
        self.page = page
        self.size = size
        self.offset = (page - 1) * size


@app.get("/orders")
def list_orders(p: Annotated[Pagination, Depends()]):  # 省略参数即等价 Depends(Pagination)
    return {"page": p.page, "size": p.size, "offset": p.offset}
```

### 参数化依赖工厂（`__call__` 或闭包）

适用于 RBAC 角色校验（如 `Depends(require_roles("admin", "ops"))`）：

```python
from fastapi import HTTPException


def require_roles(*allowed: str):
    def _checker(user: dict = Depends(get_current_user)):
        if user["role"] not in allowed:
            raise HTTPException(status_code=403, detail="权限不足")
        return user

    return _checker
```

## 5. 无返回值依赖（路由 / 分组 / 全局）

仅做校验不需注入返回值时，置于 `dependencies=[Depends(...)]` 列表，可挂载于单路由、`APIRouter` 或 `FastAPI(...)` 全局：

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

- `Header()` 自动将 `x_api_key` 映射为大小写不敏感的请求头 `X-API-Key`（可通过 `convert_underscores=False` 关闭）。
- **状态码控制陷阱**：写成 `x_api_key: Annotated[str, Header()]`（无默认值）时，客户端漏传头会先被 Pydantic 拦截返回 **`422`**；设为 `str | None = None` 才能进入函数体自行抛出 **`401`**。

## 6. `app.dependency_overrides`

运行时可将任意依赖函数键映射为替代实现，无需修改业务代码：

```python
app.dependency_overrides[get_session] = lambda: {"connected": True, "fake": True}
# 测试 teardown 必须清理，防止污染后续用例
app.dependency_overrides.clear()
```

注意：字典键必须是**原始可调用对象本身**（如 `get_session`），而不是 `Depends(get_session)`。

## 本节小结

- `Depends` 基于 DAG 解析并默认在单次请求内缓存复用（`use_cache=True`）。
- 资源生命周期使用 `yield` + `try/except/finally`；无返回值守卫依赖挂载至 `dependencies=[Depends(...)]`。
- 需自行返回 `401` 时，请求头参数必须声明默认值 `= None` 避免被抢先返回 `422`。
- 测试时通过 `app.dependency_overrides[orig_fn] = fake_fn` 替换依赖并及时 `clear()`。
