# 3.3 中间件与 CORS

中间件用来在**所有请求到达接口之前、响应返回之后**统一执行公共逻辑（耗时统计、请求 ID、CORS 跨域、GZip 压缩）。

## 1. 洋葱模型：后注册的在最外层

```mermaid
flowchart LR
    Req["请求"] --> B1["mw_b 前（后注册）"]
    B1 --> A1["mw_a 前"]
    A1 --> H["业务接口"]
    H --> A2["mw_a 后"]
    A2 --> B2["mw_b 后"]
    B2 --> Resp["响应"]
```

## 2. 自定义中间件：真实耗时与 `X-Request-ID`

```python
import time
from uuid import uuid4

from fastapi import FastAPI, Request

app = FastAPI()


@app.middleware("http")
async def add_process_time_and_request_id(request: Request, call_next):
    request_id = request.headers.get("X-Request-ID") or uuid4().hex
    start = time.perf_counter()

    response = await call_next(request)  # 交给下一层中间件或路由函数

    cost_ms = (time.perf_counter() - start) * 1000
    response.headers["X-Request-ID"] = request_id
    response.headers["X-Process-Time-Ms"] = f"{cost_ms:.2f}"
    return response  # ⚠️ 必须 return response！


@app.get("/ping")
def ping():
    return {"pong": True}
```

## 3. `CORSMiddleware` 跨域与 `GZipMiddleware` 压缩

只要 **协议、域名、端口** 三者有一个不同就算跨域（例如前端 `http://localhost:5173` 调后端 `http://127.0.0.1:8000`）。浏览器会拦截未授权的跨域响应，并在带 `Authorization` 或 JSON 请求体前先发一次 **`OPTIONS` 预检请求**。

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.gzip import GZipMiddleware

app = FastAPI()

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],  # 生产环境写精确前端域名白名单
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# 响应体大于 1000 字节时自动 gzip 压缩
app.add_middleware(GZipMiddleware, minimum_size=1000)


@app.get("/big")
def big():
    return {"items": ["hello-fastapi"] * 100}
```

## 4. `curl` 验证预检头与响应头

```bash
curl -i http://127.0.0.1:8000/ping
curl -i -X OPTIONS http://127.0.0.1:8000/big \
  -H "Origin: http://localhost:5173" \
  -H "Access-Control-Request-Method: GET"
```

## 常见坑

| 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| 接口直接 `500` | 自定义中间件忘了 `return response` | 末尾务必写 `return response` |
| Postman 正常，浏览器报 CORS 错误 | 同源策略只由浏览器执行 | 检查 `allow_origins` 是否精确匹配「协议+域名+端口」（末尾**不要**多 `/`） |
| 带 Cookie 时浏览器拒绝 `Access-Control-Allow-Origin: *` | 规范禁止 `*` 与 `allow_credentials=True` 同时使用 | 改为明确域名白名单 |

## 本节小结

- 中间件按洋葱模型执行，**后注册的在最外层**；自定义中间件必须 `return response`；
- 计时用 `time.perf_counter()`，别用 `time.time()`（系统校时可能跳变）；
- 跨域用 `CORSMiddleware` 写精确白名单，大响应加 `GZipMiddleware`。
