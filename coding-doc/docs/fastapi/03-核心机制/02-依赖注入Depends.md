# 3.2 依赖注入（Depends）完全指南

很多新手第一次看到 FastAPI 里的 `Depends(...)` 和 `Annotated[dict, Depends(...)]`，都会一头雾水：这堆括号到底是什么意思？为什么不直接在接口里调函数？

这一节不甩晦涩术语，用**“痛点对比 → 语法拆解 → 4 种常见写法 → 清理与测试”**的顺序，带你把 FastAPI 最核心的 `Depends` 彻底学明白。

## 一、先搞懂：什么是依赖注入？

假设你写了 10 个列表接口（文章列表、评论列表、订单列表……），每个接口都要接收分页参数 `page` 和 `size`，还要校验 `page >= 1`、`1 <= size <= 50`。

**不用 `Depends` 时**，你只能把同一段参数定义复制粘贴 10 遍：

```python
@app.get("/articles")
def list_articles(
    page: Annotated[int, Query(ge=1)] = 1,
    size: Annotated[int, Query(ge=1, le=50)] = 10,
):
    ...

@app.get("/comments")
def list_comments(
    page: Annotated[int, Query(ge=1)] = 1,   # 又抄一遍！
    size: Annotated[int, Query(ge=1, le=50)] = 10,
):
    ...
```

**用了 `Depends` 之后**，你把这段公共逻辑抽成一个普通函数 `common_page`，然后在接口参数上标注 `Depends(common_page)`。用一句大白话说：

> **依赖注入 = “我只声明我需要什么（比如分页参数、当前用户、数据库连接），FastAPI 在进我的接口函数之前，自动帮我把对应的函数跑一遍，把结果塞到参数里。”**

请求进来的执行顺序非常直观：

```mermaid
flowchart LR
    C["客户端请求<br/>GET /articles?page=2&size=5"] --> F["FastAPI 自动先调用<br/>common_page(page=2, size=5)"]
    F --> R["拿到返回值<br/>{'page': 2, 'size': 5}"]
    R --> E["把返回值塞进<br/>list_articles(paging=...)"]
    E --> O["返回 JSON 响应"]
```

完整跑一遍最简示例（保存为 `main.py`，用 `uvicorn main:app --reload` 启动）：

```python
from typing import Annotated

from fastapi import Depends, FastAPI, Query

app = FastAPI()


# 1. 定义“依赖函数”：它就是一个普通 Python 函数
def common_page(
    page: Annotated[int, Query(ge=1)] = 1,
    size: Annotated[int, Query(ge=1, le=50)] = 10,
) -> dict:
    return {"page": page, "size": size}


# 2. 在路由参数里使用 Depends(common_page)
@app.get("/articles")
def list_articles(paging: Annotated[dict, Depends(common_page)]):
    return {"resource": "articles", **paging}


@app.get("/comments")
def list_comments(paging: Annotated[dict, Depends(common_page)]):
    return {"resource": "comments", **paging}
```

用 `curl` 测一下：

```bash
curl "http://127.0.0.1:8000/articles?page=2&size=5"
```

返回结果：

```json
{"resource": "articles", "page": 2, "size": 5}
```

而且你打开 `/docs`，会发现 `page`、`size` 的参数说明和校验（比如传 `page=0` 自动返回 `422`）**全部自动生效了**！

## 二、彻底看懂两种语法（传统写法 vs `Annotated`）

网上老教程和新官方文档会有两种写法，其实**运行效果完全一样**：

```python
# 写法 A（老写法，很多旧教程常见）
def list_articles(paging: dict = Depends(common_page)):
    ...

# 写法 B（现代推荐写法，FastAPI 0.95+ 官方首推）
def list_articles(paging: Annotated[dict, Depends(common_page)]):
    ...
```

把 `Annotated[dict, Depends(common_page)]` 拆开看，一点都不神秘：

```text
paging: Annotated[dict, Depends(common_page)]
  │                 │            │
  │                 │            └── 告诉 FastAPI：“请先调用 common_page 函数拿结果”
  │                 └─────────────── 告诉编辑器/自己：“这个参数真正拿到的类型是 dict”
  └───────────────────────────────── 接口函数里用来接收结果的参数名
```

**为什么更推荐 `Annotated` 写法？** 最大的爽点是可以**起个类型别名反复复用**：

```python
# 在文件顶部定义一次别名
PageDep = Annotated[dict, Depends(common_page)]

# 后面 10 个接口直接写 p: PageDep，又短又清晰！
@app.get("/articles")
def list_articles(p: PageDep):
    return {"resource": "articles", **p}

@app.get("/comments")
def list_comments(p: PageDep):
    return {"resource": "comments", **p}
```

> **新手头号手滑坑**：`Depends(...)` 括号里传的是**函数名** `Depends(common_page)`，**千万不要加括号写成 `Depends(common_page())`**！加上括号就变成你在写代码定义路由时自己先调用了，FastAPI 会报错。

## 三、4 种最常用的依赖写法

除了上面的普通函数依赖，实际开发还会用到下面 3 种进阶写法。

### 1. 嵌套依赖（依赖套依赖）

一个依赖函数的参数里，还可以继续写 `Depends(...)`！比如经典的鉴权链：**先提取 Token → 再根据 Token 查当前用户 → 最后交给路由函数**。

```mermaid
flowchart LR
    T["get_token()<br/>读取请求头 X-Token"] --> U["get_current_user(token)<br/>校验并查询用户"]
    U --> R["get_profile(user)<br/>路由函数直接使用 user"]
```

```python
from typing import Annotated

from fastapi import Depends, FastAPI, Header, HTTPException

app = FastAPI()


# 第 1 层：只负责从请求头把 token 拿出来
def get_token(x_token: Annotated[str | None, Header()] = None) -> str:
    if not x_token:
        raise HTTPException(status_code=401, detail="缺少 X-Token 请求头")
    return x_token


# 第 2 层：依赖第 1 层拿到的 token，去换取用户信息
def get_current_user(token: Annotated[str, Depends(get_token)]) -> dict:
    if token != "secret-123":
        raise HTTPException(status_code=401, detail="Token 无效")
    return {"id": 1, "name": "小明", "role": "admin"}


# 第 3 层：路由函数直接拿到校验好的 user！
@app.get("/me")
def get_profile(user: Annotated[dict, Depends(get_current_user)]):
    return user
```

测试一下：

```bash
curl http://127.0.0.1:8000/me                                # 401 缺少 X-Token 请求头
curl -H "X-Token: secret-123" http://127.0.0.1:8000/me       # 200 {"id":1,"name":"小明","role":"admin"}
```

如果第 1 层 `get_token` 抛了 `HTTPException(401)`，后面的 `get_current_user` 和 `/me` 都**不会再执行**，请求直接被拦回给客户端。

### 2. 类依赖（想要 `p.page` 代码补全时用）

普通函数返回 `dict` 时，写 `p["paeg"]` 拼错了编辑器不会提醒。把依赖写成**类**，返回值就是一个对象，可以用 `p.page`、`p.offset`，既有补全又能顺手把衍生计算做好：

```python
from typing import Annotated

from fastapi import Depends, FastAPI, Query

app = FastAPI()


class Pagination:
    def __init__(
        self,
        page: Annotated[int, Query(ge=1)] = 1,
        size: Annotated[int, Query(ge=1, le=50)] = 10,
    ) -> None:
        self.page = page
        self.size = size
        self.offset = (page - 1) * size


# 语法糖：前面已经写了 Pagination，后面 Depends() 括号留空就等价于 Depends(Pagination)！
@app.get("/orders")
def list_orders(p: Annotated[Pagination, Depends()]):
    return {"page": p.page, "size": p.size, "offset": p.offset}
```

### 3. 带参数的依赖工厂（闭包写法）

如果不同接口需要**传不同的配置**给同一个依赖（比如 `/admin` 只允许 `admin` 角色访问，`/ops` 允许 `admin` 和 `ops` 访问），就在外面再包一层函数，把允许的角色传进去：

```python
from typing import Annotated

from fastapi import Depends, HTTPException


# 外层函数：接收配置参数 allowed，返回真正的依赖函数 _checker
def require_roles(*allowed: str):
    def _checker(user: Annotated[dict, Depends(get_current_user)]) -> dict:
        if user["role"] not in allowed:
            raise HTTPException(status_code=403, detail="权限不足")
        return user

    return _checker


# 注意：这里外层加括号是对的！因为 require_roles("admin", "ops") 返回的才是 _checker 函数
@app.delete("/orders/{order_id}")
def delete_order(
    order_id: int,
    admin: Annotated[dict, Depends(require_roles("admin", "ops"))],
):
    return {"deleted": order_id, "operator": admin["name"]}
```

> 记住区分刚才说的“别加括号”：
> - 普通依赖函数本身返回**数据** → `Depends(common_page)`（不加括号）；
> - 依赖工厂函数返回**另一个函数** → `Depends(require_roles("admin"))`（外层加括号，传给 `Depends` 的其实是里面返回的 `_checker`）。

## 四、同一次请求里的自动缓存（`use_cache`）

假设一个接口同时依赖 `get_repo(db)` 和 `get_audit_logger(db)`，而它们俩都声明了 `Depends(get_db)`。

```mermaid
flowchart LR
    DB["get_db()<br/>只执行 1 次！"] --> Repo["get_repo(db)"]
    DB --> Audit["get_audit_logger(db)"]
    Repo --> Route["路由函数"]
    Audit --> Route
```

**FastAPI 默认开启了 `use_cache=True`**：

- 在**同一次 HTTP 请求**里，不管多少个地方写了 `Depends(get_db)`，FastAPI 只会执行 **1 次** `get_db()`，然后把同一个结果分给大家共用（保证同一个请求里用的是同一条数据库连接和同一个事务）；
- 等**下一次新的 HTTP 请求**进来时，会重新执行 `get_db()`；
- 只有当你确实希望“每次写 `Depends` 都重新执行一遍拿全新对象”时，才显式传 `Depends(fn, use_cache=False)`。

## 五、带 `yield` 的依赖：用前准备、用完自动善后

有些资源（最典型的就是数据库 `Session`）需要**“请求开始时打开，请求结束时不管成功还是报错都必须关闭”**。这和 Python 里的 [`with` 上下文管理器](../../python/10-进阶特性/02-上下文管理器与with.md) 是一个思想：

```mermaid
flowchart TD
    A["1. 执行 yield 之前的代码<br/>（打开连接）"] --> B["2. 把 yield 出来的值<br/>注入给路由函数"]
    B --> C{"3. 路由函数执行出错了吗？"}
    C -->|出错| D["进入 except 分支<br/>（比如回滚事务，再 raise）"]
    C -->|正常| E["4. 执行 finally 代码<br/>（关闭连接、归还连接池）"]
    D --> E
```

用带 `print` 的小例子亲眼看一遍执行顺序：

```python
from typing import Annotated

from fastapi import Depends, FastAPI

app = FastAPI()


def get_session():
    print("1. 打开数据库连接")
    session = {"connected": True}
    try:
        yield session                # 暂停在这里，把 session 交给路由函数用
    except Exception:
        print("出错了，回滚事务！")   # 路由抛未捕获异常时会进入这里
        raise                        # 回滚完继续把异常抛出去
    finally:
        session["connected"] = False
        print("3. 关闭数据库连接")


@app.get("/data")
def read_data(session: Annotated[dict, Depends(get_session)]):
    print("2. 路由正在执行，连接状态:", session["connected"])
    return {"connected": session["connected"]}
```

访问 `GET /data`，控制台打印顺序清清楚楚：

```text
1. 打开数据库连接
2. 路由正在执行，连接状态: True
3. 关闭数据库连接
```

两个实用提醒：

- 如果 `yield` 依赖写成普通 `def`，准备和清理逻辑会在**线程池**中运行；写成 `async def`，则在主**事件循环**中运行（与 3.1 节规则完全一致）。
- **`finally` 会等响应准备完成后才运行**；但如果你在路由里挂载了耗时较长的 `BackgroundTasks` 后台任务，**不要**把已经交给 `finally` 关闭的 `Session` 传进后台任务，后台任务应该自己重新打开一个连接。

## 六、只做检查、不需要返回值：`dependencies=[Depends(...)]`

有些依赖只负责“**拦门禁**”（比如校验 API Key 是否正确），校验通过后路由函数根本用不到它的返回值。这时不需要往函数参数里塞一个用不上的变量，直接放到装饰器的 **`dependencies=[Depends(...)]`** 列表里即可：

```python
from typing import Annotated

from fastapi import APIRouter, Depends, FastAPI, Header, HTTPException

def check_api_key(x_api_key: Annotated[str | None, Header()] = None):
    if x_api_key != "secret-key":
        raise HTTPException(status_code=401, detail="API Key 无效")


# 挂载方式 1：只保护某一个接口
app = FastAPI()

@app.get("/secret", dependencies=[Depends(check_api_key)])
def secret():
    return {"ok": True}


# 挂载方式 2：保护整个分组（APIRouter）下的所有接口
admin_router = APIRouter(prefix="/admin", dependencies=[Depends(check_api_key)])


# 挂载方式 3：保护整个应用的所有接口（全局依赖）
# app = FastAPI(dependencies=[Depends(check_api_key)])
```

> **必须记住的两个 `Header()` 细节**：
> 1. FastAPI 会自动把参数名里的下划线转成连字符，所以 `x_api_key` 对应的 HTTP 请求头是 **`X-API-Key`**（大小写不敏感）。
> 2. 参数必须写成 **`Annotated[str | None, Header()] = None`**！如果你偷懒写成 `Annotated[str, Header()]`（没有默认值 `= None`），客户端漏传请求头时会在进函数**之前**就被拦截并返回 **`422`**，根本走不到你写的 `raise HTTPException(status_code=401)`。

## 七、测试时替换依赖：`app.dependency_overrides`

写自动化测试时，我们不想真的连生产数据库、也不想真的去登录拿 Token。FastAPI 内置了一个字典 **`app.dependency_overrides`**，可以让你在不改任何业务代码的情况下“偷梁换柱”换掉依赖：

```python
def fake_session():
    yield {"connected": True, "fake": True}


# 1. 把原依赖函数映射成假的实现
app.dependency_overrides[get_session] = fake_session

# ... 这里用 TestClient(app) 跑测试 ...

# 2. 测完一定要清空，否则会影响后面的测试用例！
app.dependency_overrides.clear()
```

两条铁律：

- 字典的键是**原依赖函数本身**（`get_session`），**不是** `Depends(get_session)`；
- 每条测试结束务必调用 `app.dependency_overrides.clear()`。

## 八、一页速查表

### 场景选型

| 你的需求 | 推荐写法 |
| --- | --- |
| 多个接口复用分页/查询参数 | 普通函数 + `PageDep = Annotated[dict, Depends(common_page)]` |
| 复用参数且想有 `.page` 补全 | 类依赖 + `Annotated[Pagination, Depends()]` |
| 先取 Token 再查用户 | 嵌套依赖（依赖函数的参数里继续写 `Depends(...)`） |
| 按接口传入不同角色/配置 | 依赖工厂函数 `Depends(require_roles("admin"))` |
| 打开和关闭数据库连接/文件 | `yield` 依赖 + `try / except / finally` |
| 只校验门禁、不用返回值 | `dependencies=[Depends(check_api_key)]` |
| 单元测试替换真实依赖 | `app.dependency_overrides[原函数] = 假函数` |

### 常见坑速查

| 现象 / 报错 | 原因 | 解法 |
| --- | --- | --- |
| 路由注册时报错或参数没生效 | 写成 `Depends(common_page())` 多加了括号 | 去掉括号，写 `Depends(common_page)` |
| 漏传 `X-API-Key` 返回 `422` 而非 `401` | `Header()` 参数没设默认值 | 改成 `Annotated[str \| None, Header()] = None` |
| `dependency_overrides` 没生效 | 键写成了 `Depends(get_session)` | 键直接写函数名 `get_session` |
| 路由抛异常后连接没关闭 | `yield` 没放进 `try...finally` | 把清理代码写进 `finally:` |
| 测试用例之间数据互相串了 | 忘记清理依赖覆盖 | 测试 teardown 调用 `app.dependency_overrides.clear()` |

## 本节小结

- `Depends` 就是把公共逻辑抽成函数/类，由 FastAPI 在进接口前自动执行并把结果塞进参数；
- 现代写法统一用 `Annotated[返回类型, Depends(依赖函数)]`，常用依赖可以起类型别名复用；
- 普通依赖传函数名不加括号；工厂函数（返回内层函数）外层才加括号；类依赖可用 `Depends()` 留空简写；
- 同一次请求内默认自动缓存（`use_cache=True`）；需要善后清理用 `yield` + `try/except/finally`；只需守卫不用返回值用 `dependencies=[Depends(...)]`。
