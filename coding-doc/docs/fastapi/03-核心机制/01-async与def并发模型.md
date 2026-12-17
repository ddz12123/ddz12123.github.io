# 3.1 `async def` 与 `def` 怎么选

写 FastAPI 时最容易踩的一个性能大坑，就是**胡乱在所有接口前都加 `async def`**。这一节用一张图彻底讲透。

## FastAPI 底层怎么调度两种函数

```mermaid
flowchart TD
    Req["收到 HTTP 请求"] --> Check{"接口是怎么定义的？"}
    Check -->|"async def"| Loop["直接在主事件循环里跑<br/>遇到 await 才让出控制权"]
    Check -->|"普通 def"| Pool["自动丢进后台线程池跑<br/>不会卡住事件循环"]
```

关键差别在这里：

- **`async def`**：跑在**唯一的主事件循环**里。如果里面调用了**同步阻塞代码**（比如 `time.sleep(3)`、`requests.get(...)`、老版同步数据库驱动），**整个服务的所有其他请求都会跟着卡死 3 秒！**
- **普通 `def`**：FastAPI 会自动把它放到线程池里执行，虽然有轻微线程切换开销，但**不会阻塞主事件循环**。

## 对比体验

```python
import asyncio
import time

from fastapi import FastAPI

app = FastAPI()


# ✅ 正确：async def 里只用 await 异步操作
@app.get("/async-ok")
async def async_ok():
    await asyncio.sleep(2)
    return {"mode": "async", "blocking": False}


# ✅ 正确：同步阻塞操作写成普通 def（FastAPI 自动丢进线程池）
@app.get("/sync-ok")
def sync_ok():
    time.sleep(2)
    return {"mode": "threadpool", "blocking": False}


# ❌ 严重反例：async def 里写了同步阻塞，2 秒内整个服务动不了！
@app.get("/bad")
async def bad():
    time.sleep(2)
    return {"mode": "blocked-entire-server"}
```

你可以在两个终端同时请求 `/bad` 和 `/sync-ok` 感受区别：并发请求 `/bad` 时总耗时变成 `4 秒`（排队串行）；并发请求 `/sync-ok` 时总耗时只有 `2 秒`（并行）。

## 一条黄金法则

| 你接口里调用的库 | 怎么定义路由函数 | 常见例子 |
| --- | --- | --- |
| **异步库**（支持 `await`） | 用 **`async def`** | `httpx.AsyncClient`、异步 SQLAlchemy、`redis.asyncio`、`await file.read()` |
| **同步库**（不支持 `await`） | 用 **普通 `def`** | `requests`、同步 SQLAlchemy、`pandas`、本地文件读写、`time.sleep` |
| 不确定 / 纯内存计算 | **直接写普通 `def`**（更安全） | 简单计算、查内存字典 |

## 本节小结

- `async def` 跑在主事件循环里，**严禁调用阻塞 I/O**（如 `time.sleep`、`requests.get`）；
- 普通 `def` 会自动扔进线程池，适合一切同步库；
- 黄金法则：**用异步库写 `async def`，用同步库或拿不准就写普通 `def`**。
