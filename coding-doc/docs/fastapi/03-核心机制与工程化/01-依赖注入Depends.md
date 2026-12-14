# 3.1 依赖注入（Depends）

> 一句话：把分页参数、鉴权校验、资源创建与清理等公共逻辑抽成可复用依赖函数，用 `Depends` 自动注入。

## 知识点 1：公共依赖与 `Annotated` 别名

多个接口都需要同样参数（如分页）时，抽成一个普通函数并用 `Annotated[..., Depends(函数)]` 复用。

```python
from typing import Annotated

from fastapi import Depends, FastAPI, Query
from fastapi.testclient import TestClient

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


if __name__ == "__main__":
    c = TestClient(app)
    print(c.get("/articles?page=2&size=5").json())
    print(c.get("/comments").json())
```

运行结果：

```text
{'resource': 'articles', 'page': 2, 'size': 5}
{'resource': 'comments', 'page': 1, 'size': 10}
```

## 知识点 2：`yield` 清理、路由级依赖与测试覆盖

- `yield` 之前的代码在接口执行**前**运行，`finally` 里代码在响应返回**后**运行（非常适合管理需要关闭的临时资源）。
- 不需要返回值的校验依赖（如检查请求头）放在装饰器 `dependencies=[Depends(...)]` 里。
- `app.dependency_overrides[原依赖] = 假依赖` 可在测试时无缝替换依赖（见 4.2）。

```python
from typing import Annotated

from fastapi import Depends, FastAPI, Header, HTTPException
from fastapi.testclient import TestClient

events = []
app = FastAPI()


def get_resource():
    events.append("open")
    try:
        yield {"name": "cache"}
    finally:
        events.append("close")


def check_token(x_token: Annotated[str | None, Header()] = None):
    if x_token != "secret":
        raise HTTPException(status_code=401, detail="无效 Token")


@app.get("/data", dependencies=[Depends(check_token)])
def read_data(res: Annotated[dict, Depends(get_resource)]):
    events.append("handler")
    return {"using": res["name"]}


if __name__ == "__main__":
    c = TestClient(app)
    print("no header:", c.get("/data").status_code)
    print("bad header:", c.get("/data", headers={"X-Token": "wrong"}).status_code)
    events.clear()
    print("ok:", c.get("/data", headers={"X-Token": "secret"}).json())
    print("events:", events)

    app.dependency_overrides[get_resource] = lambda: {"name": "fake"}
    print("override:", c.get("/data", headers={"X-Token": "secret"}).json())
    app.dependency_overrides.clear()
```

运行结果：

```text
no header: 401
bad header: 401
ok: {'using': 'cache'}
events: ['open', 'handler', 'close']
override: {'using': 'fake'}
```

:::tip
依赖还可以**嵌套**（依赖函数 A 的参数里再写 `Depends(B)`），FastAPI 会自动按依赖图先执行 B 再执行 A。想给所有接口统一加依赖，写 `FastAPI(dependencies=[Depends(...)])`。
:::

## 常见错误

### 1. 忘了把 `Header()` 设为可选却期待返回 `401`

写成 `x_token: Annotated[str, Header()]` 时，不传请求头会先触发必填校验返回 `422`。想要没传也返回 `401`，写成 `Annotated[str | None, Header()] = None`。

### 2. 测试完忘了 `dependency_overrides.clear()`

残留的覆盖配置会影响后面的测试，建议在 `pytest` fixture 里收尾清理（见 4.2）。

## 小结

- `Depends` 把重复的参数解析、鉴权、资源生命周期抽离出接口函数。
- 推荐用 `Annotated[T, Depends(fn)]` 定义类型别名。
- 用 `yield` + `try/finally` 管理请求前后资源的创建与释放。
- `app.dependency_overrides` 是 FastAPI 单元测试的核心利器。

## 练习

1. 写一个 `require_admin` 依赖，检查请求头 `X-Role` 是否等于 `"admin"`，否则抛出 `403`。

<details>
<summary>参考答案</summary>

```python
from typing import Annotated

from fastapi import Depends, FastAPI, Header, HTTPException
from fastapi.testclient import TestClient

app = FastAPI()


def require_admin(x_role: Annotated[str | None, Header()] = None):
    if x_role != "admin":
        raise HTTPException(status_code=403, detail="需要管理员权限")


@app.get("/admin", dependencies=[Depends(require_admin)])
def admin_only():
    return {"ok": True}


c = TestClient(app)
print(c.get("/admin").status_code)
print(c.get("/admin", headers={"X-Role": "admin"}).status_code)
```

输出：

```text
403
200
```

</details>
