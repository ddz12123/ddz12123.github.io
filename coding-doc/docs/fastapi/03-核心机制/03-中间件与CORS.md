# 3.3 中间件、CORS 与执行顺序

中间件在 ASGI 应用最外层拦截全部请求与响应，适用于跨路由横切逻辑（请求 ID、耗时观测、CORS、GZip 压缩、Host 白名单）。

## 1. 注册顺序与洋葱模型（LIFO）

Starlette 采用**后进先出（LIFO）**包裹中间件：**后调用 `add_middleware` / `@app.middleware("http")` 的中间件处于最外层**，请求最先进入、响应最后离开。

```mermaid
flowchart LR
    Req["请求"] --> B1["mw_b 前（后注册）"]
    B1 --> A1["mw_a 前（先注册）"]
    A1 --> H["路由函数"]
    H --> A2["mw_a 后"]
    A2 --> B2["mw_b 后"]
    B2 --> Resp["响应"]
```

因此若希望 `CORSMiddleware` 为其他中间件返回的异常/响应也附带跨域头，通常应将 `CORSMiddleware` 放在较外层（靠后注册）。

## 2. 自定义 HTTP 中间件与 `ContextVar`

```python
import time
from contextvars import ContextVar
from uuid import uuid4

from fastapi import FastAPI, Request

request_id_var: ContextVar[str] = ContextVar("request_id", default="")
app = FastAPI()


@app.middleware("http")
async def request_context_middleware(request: Request, call_next):
    request_id = request.headers.get("X-Request-ID") or uuid4().hex
    token = request_id_var.set(request_id)
    start = time.perf_counter()
    try:
        response = await call_next(request)
    finally:
        request_id_var.reset(token)

    cost_ms = (time.perf_counter() - start) * 1000
    response.headers["X-Request-ID"] = request_id
    response.headers["X-Process-Time-Ms"] = f"{cost_ms:.2f}"
    return response


@app.get("/ping")
def ping():
    return {"pong": True, "request_id": request_id_var.get()}
```

技术要点：
- **必须 `return response`**，否则返回 `None` 导致 ASGI 响应阶段抛 `500`。
- 耗时测量使用 **`time.perf_counter()`**（单调时钟），而非受 NTP 校时影响的 `time.time()`。
- **`ContextVar`** 在 `asyncio` 协程间与线程池调用间隔离请求上下文（适合日志 filter 自动附带 `request_id`）；务必在 `finally` 中 `reset(token)`。
- **性能与流式注意事项**：`@app.middleware("http")` 底层基于 Starlette `BaseHTTPMiddleware`，会为每次请求额外创建任务组并包装响应流；高频高吞吐服务或需要零开销操作响应体/SSE 流时，应改写为纯 ASGI 中间件类（实现 `__init__(self, app)` 与 `async def __call__(self, scope, receive, send)`）。

> **中间件 vs `Depends`**：全站无差别逻辑（耗时、CORS、GZip）用中间件；仅作用于部分路由或需将解析值注入路由签名的逻辑（鉴权用户、DB `Session`）用 `Depends`。

## 3. CORS（跨域资源共享）机制与配置

**同源判定**：协议（scheme）、域名（host）、端口（port）三者必须完全一致。`http://localhost:5173` 与 `http://127.0.0.1:8000` 属于跨域。同源策略仅由**浏览器**强制执行，因此 `curl`/Postman 不受影响。

浏览器在发送含自定义头（如 `Authorization`）、非简单方法（`PUT`/`PATCH`/`DELETE`）或 `Content-Type: application/json` 的跨域请求前，会先发 **`OPTIONS` 预检请求（Preflight）**，包含：
- `Origin`
- `Access-Control-Request-Method`
- `Access-Control-Request-Headers`

`CORSMiddleware` 常用参数：

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.gzip import GZipMiddleware
from starlette.middleware.trustedhost import TrustedHostMiddleware

app = FastAPI()

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],       # 精确匹配，末尾不得带 /
    allow_credentials=True,                        # 允许 Cookie / Authorization
    allow_methods=["GET", "POST", "PATCH", "DELETE", "OPTIONS"],
    allow_headers=["Authorization", "Content-Type", "X-Request-ID"],
    expose_headers=["X-Request-ID"],               # 允许前端 JS 读取的自定义响应头
    max_age=600,                                   # 浏览器缓存预检结果秒数
)
app.add_middleware(GZipMiddleware, minimum_size=1000)
# 生产防 Host Header 注入（可选）：
# app.add_middleware(TrustedHostMiddleware, allowed_hosts=["api.example.com", "localhost"])
```

关键约束：
- **`allow_origins=["*"]` 与 `allow_credentials=True` 互斥**：Fetch/CORS 规范禁止两者同时生效，带凭证时必须指定明确域名列表（或使用 `allow_origin_regex`）。
- 自定义响应头（如 `X-Request-ID`）若需被前端 `response.headers.get(...)` 读取，必须列入 `expose_headers`。
- `GZipMiddleware` 默认不压缩小于 `minimum_size` 字节的响应；前置 Nginx 已统一开启 gzip/brotli 时，应用层可省略以避免重复压缩开销。

## 4. `curl` 验证

```bash
curl -i http://127.0.0.1:8000/ping
curl -i -X OPTIONS http://127.0.0.1:8000/ping \
  -H "Origin: http://localhost:5173" \
  -H "Access-Control-Request-Method: GET" \
  -H "Access-Control-Request-Headers: Authorization"
```

预检响应应包含 `access-control-allow-origin: http://localhost:5173` 与 `access-control-allow-credentials: true`。

## 常见坑

| 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| 自定义中间件使全站返回 `500` | 漏写 `return response` | 函数末尾返回 `response` |
| 配置了 `CORSMiddleware` 仍被浏览器拦截 | `allow_origins` 含末尾 `/`、混淆 `localhost`/`127.0.0.1`，或 `*` 配 `allow_credentials=True` | 严格核对 scheme+host+port 白名单 |
| 前端 JS 读不到 `X-Request-ID` 响应头 | 未配置 `expose_headers` | 将其加入 `expose_headers=["X-Request-ID"]` |
| 后端报错 `500` 时浏览器只提示 CORS 错误 | 未捕获异常在 `CORSMiddleware` 之外被 `ServerErrorMiddleware` 处理 | 注册 `Exception` 全局处理器并确保 `CORSMiddleware` 后注册（更外层） |

## 本节小结

- 中间件按 LIFO 洋葱模型执行；自定义 `@app.middleware("http")` 必须 `return response`，计时用 `time.perf_counter()`，请求上下文用 `ContextVar` + `finally: reset`。
- `CORSMiddleware` 须精确配置源白名单、避免 `*` 与 `allow_credentials=True` 组合，必要时暴露 `expose_headers`。
- 极高吞吐或流式响应场景优先编写纯 ASGI 中间件而非 `BaseHTTPMiddleware`。
