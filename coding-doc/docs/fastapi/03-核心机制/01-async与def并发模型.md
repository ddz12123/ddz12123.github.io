# 3.1 `async def` 与 `def` 并发调度模型

FastAPI（基于 Starlette + AnyIO）对协程端点函数与普通同步端点函数采用完全不同的调度路径。选错声明方式会直接导致事件循环阻塞或吞吐退化。

## 1. 底层调度机制

```mermaid
flowchart TD
    Req["收到 HTTP 请求"] --> Check{"函数声明类型？"}
    Check -->|"async def"| Loop["主线程 asyncio 事件循环<br/>仅在 await 挂起时切换其他协程"]
    Check -->|"普通 def"| Pool["AnyIO 工作线程池<br/>anyio.to_thread.run_sync<br/>（默认容量 40 线程）"]
```

- **`async def`**：直接在**单线程事件循环**上运行。无线程切换开销，可同时挂起数千个等待 I/O 的请求；但如果函数体内执行了任意**同步阻塞调用**（`time.sleep`、`requests.get`、同步 `Session`、重磁盘 I/O），整个进程在阻塞期间无法处理任何其他请求（包括 `/health` 与 `/docs`）。
- **普通 `def`**：Starlette 自动经 `anyio.to_thread.run_sync` 派发至后台工作线程池执行，默认最大并发令牌为 **40**（可通过 `anyio.to_thread.current_default_thread_limiter().total_tokens = N` 调整）。同步阻塞操作只占一个工作线程，不会堵死事件循环。

> **子依赖遵循同样规则**：在 `async def` 路由中注入一个普通同步 `def` 依赖（如同步 `get_db()`）时，FastAPI 仍会把该同步依赖丢进线程池执行——但如果同步依赖返回了**同步 ORM 对象**，并在 `async def` 路由体内触发了懒加载 I/O，依然会阻塞主事件循环！

## 2. 并发行为实测对比

```python
import asyncio
import time

from fastapi import FastAPI
from starlette.concurrency import run_in_threadpool

app = FastAPI()


# 正确：纯异步等待，不阻塞事件循环
@app.get("/async-ok")
async def async_ok():
    await asyncio.sleep(2)
    return {"mode": "async"}


# 正确：同步阻塞逻辑声明为普通 def，由线程池并行执行
@app.get("/sync-ok")
def sync_ok():
    time.sleep(2)
    return {"mode": "threadpool"}


# 正确：必须在 async def 内调用偶发同步函数时，显式移交线程池
@app.get("/mixed-ok")
async def mixed_ok():
    await run_in_threadpool(time.sleep, 2)
    return {"mode": "explicit-threadpool"}


# 错误：同步阻塞占用主事件循环，并发请求退化为串行
@app.get("/bad")
async def bad():
    time.sleep(2)
    return {"mode": "blocked"}
```

同时发起 2 个并发请求的总耗时对比：

| 端点 | 并发 2 请求总耗时 | 原因 |
| --- | --- | --- |
| `/async-ok` | ~2s | 第一个 `await` 让出事件循环 |
| `/sync-ok` | ~2s | 分发至 2 个工作线程并行 |
| `/mixed-ok` | ~2s | `run_in_threadpool` 将阻塞调用移出事件循环 |
| `/bad` | ~4s | `time.sleep(2)` 锁死单线程事件循环，串行排队 |

## 3. CPU 密集型任务与 GIL 限制

普通 `def` 与 `run_in_threadpool` 仅解决 **I/O 阻塞**。由于 CPython **GIL**，CPU 密集计算（如图像编码、大表格聚合、模型推理）在多线程下无法并行利用多核，且会拖慢事件循环与线程调度。

处理方式：
- 短耗时（毫秒级）：可接受在线程池运行；
- 长耗时 / 高 CPU 占用：交由独立进程池（`ProcessPoolExecutor`）或异步任务队列（Celery / ARQ / Taskiq），接口层立即返回 `202 Accepted` 与任务 ID。

## 4. 选型决策表

| 端点调用的 I/O 类型 | 函数声明 | 典型库 |
| --- | --- | --- |
| 异步库（需 `await`） | `async def` | `httpx.AsyncClient`、SQLAlchemy `AsyncSession`、`redis.asyncio`、`UploadFile.read()` |
| 同步 I/O 库（无 `await`） | 普通 `def` | `requests`、同步 SQLAlchemy `Session`、`redis-py` 同步客户端、本地文件 I/O |
| `async def` 中混调少量同步阻塞函数 | `await run_in_threadpool(fn, ...)` | 在异步接口里调用同步 SDK |
| 拿不准 / 纯内存轻逻辑 | 普通 `def` | 避免意外阻塞事件循环 |

## 本节小结

- `async def` 跑在单线程事件循环上，严禁直接调用同步阻塞 I/O。
- 普通 `def` 自动委托至 AnyIO 线程池（默认 40 线程）；异步函数内偶发同步调用用 `run_in_threadpool()` 包装。
- CPU 密集重任务应移交进程池或任务队列，而非堆在 Web 线程中。
