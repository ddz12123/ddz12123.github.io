# 11.4 asyncio 进阶与异步生态

> 本节示例涉及 `asyncio` 事件循环，请复制到本地 `.py` 文件运行（建议 Python 3.11+）。

会写 `gather()` 只是刚入门。真实服务里你一定会遇到：**一个任务失败了怎么自动取消其余任务？怎么给请求加超时？怎么限制最多同时发 5 个请求？怎么写 `async with` 和 `async for`？** 这一节一次讲透。

## 结构化并发：`asyncio.TaskGroup`（Python 3.11+）

`asyncio.TaskGroup` 是现代 `asyncio` 推荐的并发写法：进入 `async with` 启动一组任务，**退出前一定会等所有任务结束**；只要其中任何一个失败，**自动取消其余未完成的任务**，避免出现“孤儿任务”后台乱跑。

```python
import asyncio

async def fetch(name: str, delay: float) -> str:
    await asyncio.sleep(delay)
    return f"{name} 数据"

async def main() -> None:
    async with asyncio.TaskGroup() as tg:
        t1 = tg.create_task(fetch("用户", 0.1))
        t2 = tg.create_task(fetch("订单", 0.15))

    # 能走到这里，说明 t1 和 t2 肯定都已经成功结束
    print(t1.result(), "|", t2.result())

asyncio.run(main())
```

预期输出：

```text
用户 数据 | 订单 数据
```

如果组内有多个任务同时失败，`TaskGroup` 会把它们打包成 `ExceptionGroup` 抛出，用 Python 3.11+ 的 **`except*`** 语法可以按类型分别接住：

```python
import asyncio

async def fail_fast(name: str) -> None:
    await asyncio.sleep(0.05)
    raise ValueError(f"{name} 失败")

async def main() -> None:
    try:
        async with asyncio.TaskGroup() as tg:
            tg.create_task(fail_fast("A"))
            tg.create_task(fail_fast("B"))
    except* ValueError as eg:
        print("捕获到异常组:", [str(e) for e in eg.exceptions])

asyncio.run(main())
```

预期输出：

```text
捕获到异常组: ['A 失败', 'B 失败']
```

## 超时与取消：`timeout` 与 `CancelledError`

### 1. 超时控制：`asyncio.timeout()`（3.11+）

```python
import asyncio

async def slow_api() -> str:
    await asyncio.sleep(1.0)
    return "太慢了"

async def main() -> None:
    try:
        async with asyncio.timeout(0.1):
            await slow_api()
    except TimeoutError:            # Python 3.11+ 中 asyncio.TimeoutError 就是内置 TimeoutError
        print("请求超时，已自动取消")

asyncio.run(main())
```

预期输出：

```text
请求超时，已自动取消
```

### 2. 手动取消与 `CancelledError` 的铁律

在协程里做完清理后，**绝不能吞掉 `asyncio.CancelledError`**（它继承自 `BaseException` 而非 `Exception`）：

```python
import asyncio

async def worker() -> None:
    try:
        await asyncio.sleep(10)
    except asyncio.CancelledError:
        print("收到取消信号，执行清理")
        raise                       # 必须重新抛出，否则取消机制失效！

async def main() -> None:
    task = asyncio.create_task(worker())
    await asyncio.sleep(0.05)
    task.cancel()
    try:
        await task
    except asyncio.CancelledError:
        print("任务已确认取消")

asyncio.run(main())
```

预期输出：

```text
收到取消信号，执行清理
任务已确认取消
```

## 并发原语：`Semaphore`、`Lock`、`Queue`

- **`asyncio.Semaphore(n)`**：**并发限流神器**——即使你有 1000 个协程同时跑，`async with sem:` 也能保证同一时刻最多只有 `n` 个在真正发请求，防止把对方接口打挂；
- **`asyncio.Lock()`**：在多个协程跨越 `await` 修改同一份共享异步状态时防止交错；
- **`asyncio.Queue()`**：异步版生产者-消费者队列。

```python
import asyncio

async def call_api(i: int, sem: asyncio.Semaphore) -> int:
    async with sem:                 # 最多同时允许 2 个协程进入
        print(f"开始 {i}")
        await asyncio.sleep(0.08)
        return i * 2

async def main() -> None:
    sem = asyncio.Semaphore(2)
    results = await asyncio.gather(*(call_api(i, sem) for i in range(4)))
    print("结果:", results)

asyncio.run(main())
```

预期输出：

```text
开始 0
开始 1
开始 2
开始 3
结果: [0, 2, 4, 6]
```

## 完整异步协议：`async with` 与 `async for`

### 1. `async with`：异步上下文管理器

和 10.2 的同步 `with` 一一对应：当**打开或关闭资源本身需要 `await`**（比如关闭数据库连接池、HTTP 会话）时，就用 `@contextlib.asynccontextmanager`（或实现 `__aenter__` / `__aexit__`）：

```python
import asyncio
from contextlib import asynccontextmanager

@asynccontextmanager
async def open_client(url: str):
    print(f"建立异步连接: {url}")
    await asyncio.sleep(0.05)
    client = {"url": url}
    try:
        yield client
    finally:
        await asyncio.sleep(0.05)
        print(f"关闭异步连接: {url}")

async def main() -> None:
    async with open_client("https://example.com") as cli:
        print("请求中:", cli["url"])

asyncio.run(main())
```

预期输出：

```text
建立异步连接: https://example.com
请求中: https://example.com
关闭异步连接: https://example.com
```

> 真实数据库项目里经常会看到 `async with SessionLocal() as s:`，详见 [SQLAlchemy 5.3 异步 SQLAlchemy](../../sqlalchemy/05-进阶主题/03-异步SQLAlchemy.md)。

### 2. `async for`：异步生成器与异步迭代器

函数里同时出现 `async def` 和 `yield`，就是**异步生成器**，适合按条流式读取消息队列或分页接口（底层协议为 `__aiter__` + `__anext__` + `StopAsyncIteration`）：

```python
import asyncio

async def stream_pages(total: int):
    for page in range(1, total + 1):
        await asyncio.sleep(0.03)
        yield f"第 {page} 页数据"

async def main() -> None:
    async for chunk in stream_pages(3):
        print("收到:", chunk)

asyncio.run(main())
```

预期输出：

```text
收到: 第 1 页数据
收到: 第 2 页数据
收到: 第 3 页数据
```

## 桥接同步阻塞代码：`asyncio.to_thread()`

如果必须在 `async def` 里调用某个没有异步版本的同步函数（如旧 SDK、大文件哈希计算），用 **`asyncio.to_thread()`** 把它丢到后台线程池执行，事件循环就不会被卡死：

```python
import asyncio
import time

def blocking_work(sec: float) -> str:
    time.sleep(sec)
    return "同步耗时工作完成"

async def main() -> None:
    result = await asyncio.to_thread(blocking_work, 0.1)
    print(result)

asyncio.run(main())
```

预期输出：

```text
同步耗时工作完成
```

## 常用异步生态速查

| 场景 | 同步库（别直接写进 `async def`） | 异步替代库 |
| --- | --- | --- |
| HTTP 客户端 | `requests` | `httpx`（`AsyncClient`）、`aiohttp` |
| Web 框架 | `Flask` / `Django`（同步视图） | `FastAPI`、`Starlette`、`Litestar` |
| 数据库 ORM / 驱动 | 同步 `SQLAlchemy`、`pymysql`、`psycopg` | 异步 `SQLAlchemy` + `asyncpg` / `aiomysql` / `aiosqlite` |
| Redis | `redis.Redis` | `redis.asyncio` |
| 文件读写 | `open()` | `aiofiles`（或 `asyncio.to_thread`） |

## 常见坑速查

| 现象 / 报错 | 原因 | 解法 |
| --- | --- | --- |
| 取消任务后卡住不退 | `except CancelledError:` 后忘了重新 `raise` | 做完清理后必须写 `raise` |
| `TypeError: object async_generator can't be used in 'await'` | 对异步生成器用了 `await` | 改用 `async for x in gen():` |
| `TypeError: ... does not support the asynchronous context manager protocol` | 对普通 `with` 对象误写了 `async with` | 确认库提供了异步上下文管理器（`__aenter__`/`__aexit__`） |
| 并发打爆第三方 API 返回 429 | 没限制最大并发数 | 用 `asyncio.Semaphore(N)` 控制并发上限 |

## 本节小结

- Python 3.11+ 优先用 `asyncio.TaskGroup()` 做结构化并发，异常组用 `except*` 捕获；
- 超时用 `asyncio.timeout(秒)`；捕获 `CancelledError` 清理后务必重新 `raise`；
- 限流用 `asyncio.Semaphore`，保护共享状态用 `asyncio.Lock`；
- 资源启停要 `await` 用 `async with` / `@asynccontextmanager`，流式异步产出用 `async for`；
- 避不开的同步阻塞函数，用 `await asyncio.to_thread(fn, ...)` 隔离出事件循环。
