# 3.3 中间件与 CORS

> 一句话：学会用中间件在所有请求前后统一执行逻辑（如耗时统计、日志），并用 `CORSMiddleware` 和 `GZipMiddleware` 处理跨域与压缩。

## 知识点 1：自定义中间件与洋葱模型

`@app.middleware("http")` 会在每个请求到达接口前、以及响应返回前执行代码。**后注册的中间件在最外层**（先进入、后退出），称为洋葱模型。

```python
from fastapi import FastAPI, Request
from fastapi.testclient import TestClient

order = []
app = FastAPI()


@app.middleware("http")
async def mw_a(request: Request, call_next):
    order.append("A-before")
    response = await call_next(request)
    order.append("A-after")
    return response


@app.middleware("http")
async def mw_b(request: Request, call_next):
    order.append("B-before")
    response = await call_next(request)
    response.headers["X-Process-Time"] = "0.001"
    order.append("B-after")
    return response


@app.get("/ping")
def ping():
    order.append("handler")
    return {"pong": True}


if __name__ == "__main__":
    c = TestClient(app)
    r = c.get("/ping")
    print("resp:", r.status_code, r.headers["x-process-time"], r.json())
    print("order:", order)
```

运行结果（实际项目里用 `time.perf_counter()` 计算真实耗时）：

```text
resp: 200 0.001 {'pong': True}
order: ['B-before', 'A-before', 'handler', 'A-after', 'B-after']
```

## 知识点 2：`CORSMiddleware` 跨域与 `GZipMiddleware` 压缩

前端（如 `http://localhost:5173`）调用不同端口的后端接口时，浏览器会拦截跨域请求（CORS）。配置 `CORSMiddleware` 放行允许的来源；`GZipMiddleware` 可自动压缩超过指定字节数的响应。

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.gzip import GZipMiddleware
from fastapi.testclient import TestClient

app = FastAPI()
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
app.add_middleware(GZipMiddleware, minimum_size=100)


@app.get("/big")
def big():
    return {"items": ["hello-fastapi"] * 20}


if __name__ == "__main__":
    c = TestClient(app)
    preflight = c.options(
        "/big",
        headers={
            "Origin": "http://localhost:5173",
            "Access-Control-Request-Method": "GET",
        },
    )
    print("cors:", preflight.status_code, preflight.headers.get("access-control-allow-origin"))
    bad = c.get("/big", headers={"Origin": "https://evil.com"})
    print("evil origin header:", bad.headers.get("access-control-allow-origin"))
    rgz = c.get("/big", headers={"Accept-Encoding": "gzip"})
    print("gzip:", rgz.status_code, rgz.headers.get("content-encoding"))
```

运行结果：

```text
cors: 200 http://localhost:5173
evil origin header: None
gzip: 200 gzip
```

:::warning
浏览器规范禁止 `allow_origins=["*"]` 同时搭配 `allow_credentials=True`。生产环境必须把 `allow_origins` 写成明确的前端域名白名单。
:::

## 常见错误

### 1. Postman 正常，浏览器报 CORS 错误

CORS 是**浏览器的安全限制**，Postman/curl 不受影响。✅ 检查 `CORSMiddleware` 的 `allow_origins` 是否精确匹配前端的「协议 + 域名 + 端口」（末尾不要多 `/`）。

### 2. 中间件忘了 `return response`

直接 `await call_next(request)` 而不返回 `response` 会导致服务抛出 `500`。

## 小结

- 中间件按洋葱模型执行：后注册的先进入、后退出。
- 自定义中间件必须 `return response`。
- 前后端分离项目用 `CORSMiddleware` 配置精确白名单，大响应加 `GZipMiddleware`。

## 练习

1. 写一个中间件，在每个响应头里加上 `X-Version: 1.0`，并用 `TestClient` 验证。

<details>
<summary>参考答案</summary>

```python
from fastapi import FastAPI, Request
from fastapi.testclient import TestClient

app = FastAPI()


@app.middleware("http")
async def add_version(request: Request, call_next):
    response = await call_next(request)
    response.headers["X-Version"] = "1.0"
    return response


@app.get("/")
def home():
    return {"ok": True}


c = TestClient(app)
r = c.get("/")
print(r.headers["x-version"])
```

输出：

```text
1.0
```

</details>
