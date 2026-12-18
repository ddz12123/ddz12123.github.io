# 11.3 协程与 async / await 入门

> 本节示例涉及 `asyncio` 事件循环，请复制到本地 `.py` 文件运行（建议 Python 3.11+）。

多线程能解决 I/O 并发，但如果要同时挂起几千个网络连接，开几千个线程的内存和切换开销会非常大。**协程（coroutine）**走的是另一条路：**只用 1 个线程 + 1 个事件循环（Event Loop）**，靠协程在 `await` 处主动“让出控制权”，轻松支撑海量高并发 I/O。

你可以把事件循环想象成餐厅服务员：给 1 号桌下单后不用站在旁边干等出菜，而是立刻转身去给 2 号桌倒水；哪个菜好了，再端回哪一桌。

```mermaid
sequenceDiagram
    participant L as 事件循环（单线程）
    participant A as 协程 A（请求接口1）
    participant B as 协程 B（请求接口2）
    L->>A: 开始执行 A
    A-->>L: await 等待网络，主动挂起
    L->>B: 趁 A 等待，切换执行 B
    B-->>L: await 等待网络，主动挂起
    Note over L: A、B 同时在等待外部响应
    L->>A: A 的响应回来了，恢复执行 A
    A-->>L: A 完成返回结果
    L->>B: B 的响应回来了，恢复执行 B
    B-->>L: B 完成返回结果
```

## 三大基础关键字

1. **`async def`**：定义协程函数。**调用它并不会立刻执行函数体**，而是返回一个协程对象（coroutine）。
2. **`await`**：只能在 `async def` 内部使用。作用是“挂起当前协程，等右边的结果回来再继续”，等待期间事件循环会去跑其他任务。
3. **`asyncio.run(main())`**：启动事件循环并运行入口协程，运行结束自动关闭事件循环。

```python
import asyncio

async def say_hello() -> str:
    await asyncio.sleep(0.1)     # 非阻塞等待，模拟网络 I/O
    return "你好，协程！"

async def main() -> None:
    coro = say_hello()           # 注意：此时函数体还没运行！
    print("拿到的是:", type(coro).__name__)
    result = await coro          # 真正触发并等待结果
    print("结果:", result)

asyncio.run(main())
```

预期输出：

```text
拿到的是: coroutine
结果: 你好，协程！
```

## 头号误区：连写两个 `await` 还是串行！

很多初学者以为加了 `async / await` 就自动并发了，结果写出来的代码一点没快：

```python
import asyncio
import time

async def fetch(name: str, delay: float) -> str:
    await asyncio.sleep(delay)
    return f"{name} 完成"

async def main() -> None:
    # 错误示范：逐个 await，总耗时 0.2 + 0.2 = 0.4s（还是串行！）
    t0 = time.perf_counter()
    r1 = await fetch("A", 0.2)
    r2 = await fetch("B", 0.2)
    print("串行:", r1, r2, f"耗时 {time.perf_counter() - t0:.2f}s")

    # 正确写法 1：asyncio.gather() 同时并发多个协程
    t1 = time.perf_counter()
    r1, r2 = await asyncio.gather(fetch("A", 0.2), fetch("B", 0.2))
    print("gather 并发:", r1, r2, f"耗时 {time.perf_counter() - t1:.2f}s")

    # 正确写法 2：create_task() 提前登记到事件循环，再统一 await
    t2 = time.perf_counter()
    task1 = asyncio.create_task(fetch("C", 0.2))
    task2 = asyncio.create_task(fetch("D", 0.2))
    print("create_task 并发:", await task1, await task2, f"耗时 {time.perf_counter() - t2:.2f}s")

asyncio.run(main())
```

预期输出：

```text
串行: A 完成 B 完成 耗时 0.40s
gather 并发: A 完成 B 完成 耗时 0.20s
create_task 并发: C 完成 D 完成 耗时 0.20s
```

### `gather()` 处理单个任务失败：`return_exceptions=True`

默认情况下，`gather()` 里只要有一个任务抛异常，异常会直接炸到调用方。如果希望“某个请求失败不影响拿到其他成功的结果”，加上 `return_exceptions=True`：

```python
import asyncio

async def work(n: int) -> int:
    await asyncio.sleep(0.05)
    if n == 2:
        raise ValueError("第 2 个任务出错")
    return n * 10

async def main() -> None:
    results = await asyncio.gather(work(1), work(2), work(3), return_exceptions=True)
    for idx, res in enumerate(results, start=1):
        if isinstance(res, Exception):
            print(f"任务 {idx} 失败: {res}")
        else:
            print(f"任务 {idx} 成功: {res}")

asyncio.run(main())
```

预期输出：

```text
任务 1 成功: 10
任务 2 失败: 第 2 个任务出错
任务 3 成功: 30
```

## 可等待对象（Awaitable）三兄弟

能放在 `await` 后面的对象叫**可等待对象**，主要有三种：

| 类型 | 是什么 | 常用场景 |
| --- | --- | --- |
| **`Coroutine`（协程）** | 调用 `async def` 得到的对象 | 直接 `await fn()` 或丢进 `gather` / `create_task` |
| **`Task`（任务）** | `asyncio.create_task(coro)` 包装后，**已开始调度**的协程 | 并发跑多个任务、取消任务、设回调 |
| **`Future`（期物）** | 代表未来某个结果的底层占位对象 | 框架/驱动底层开发用，业务代码极少手动创建 |

## 头号性能大坑：别在 `async def` 里调用同步阻塞代码！

协程是**单线程协作式**的。如果你在 `async def` 里写了 **`time.sleep(2)`** 或 **`requests.get(...)`**，它**不会让出事件循环**，整个进程的所有其他任务都会原地卡死！

| 不要在 `async def` 里写（阻塞） | 应改用（非阻塞 / 移交线程池） |
| --- | --- |
| `time.sleep(1)` | `await asyncio.sleep(1)` |
| `requests.get(url)` | `httpx.AsyncClient` 或 `aiohttp` |
| 同步数据库客户端 | `aiosqlite` / `asyncpg` / SQLAlchemy `AsyncSession` |
| 避不开的同步阻塞函数 | `await asyncio.to_thread(fn, ...)`（见 11.4） |

> 在 Web 后端中，这条规则直接决定了服务会不会雪崩，详见 [FastAPI 3.1 async def 与 def 并发模型](../../fastapi/03-核心机制/01-async与def并发模型.md)。

## 常见报错速查

| 现象 / 报错 | 原因 | 解法 |
| --- | --- | --- |
| `RuntimeWarning: coroutine 'fetch' was never awaited` | 调了协程函数却忘了 `await` / `create_task` / `asyncio.run` | 补上 `await` 或交给事件循环调度 |
| `SyntaxError: 'await' outside async function` | 在普通 `def` 或模块顶层写了 `await` | 把外层函数改成 `async def`，入口用 `asyncio.run()` |
| `RuntimeError: asyncio.run() cannot be called from a running event loop` | 已经在 `async def` 或 Jupyter 里又调了 `asyncio.run()` | 在协程内部直接 `await`；切勿嵌套调用 `asyncio.run()` |
| 改用了 `async/await` 速度完全没变 | 逐行顺序 `await`，或内部调用了 `time.sleep`/`requests` | 用 `gather` / `TaskGroup` 并发，并换成异步库 |

## 本节小结

- `async def` 定义协程（调用不立即运行），`await` 在 I/O 处主动让出线程，`asyncio.run()` 启动事件循环；
- 连续 `await` 是串行；并发执行必须用 `asyncio.gather()`、`create_task()` 或 11.4 的 `TaskGroup`；
- `gather(..., return_exceptions=True)` 可收集失败异常而不中断其他任务；
- 严禁在 `async def` 中直接调用 `time.sleep()`、`requests` 等同步阻塞操作。
