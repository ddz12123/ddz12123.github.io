# 5.2 中间件与 CORS

中间件（Middleware）是包在所有接口外面的一层处理逻辑，每个请求都会经过它。跨域处理、请求日志、响应压缩都由中间件实现。CORS 是浏览器同源策略下的跨域许可声明，FastAPI 用 `CORSMiddleware` 提供。

## 1. 中间件的执行顺序

```text
请求 → 中间件A前半 → 中间件B前半 → 接口函数 → 中间件B后半 → 中间件A后半 → 响应
```

典型用途：跨域处理、请求日志、统计耗时、全局限流、压缩响应。

与依赖注入的区别：依赖由接口按需声明，中间件无差别拦截所有请求。

## 2. CORS：跨域请求

### 现象

前端在 `http://localhost:5173`（Vite 开发服务器）调用 `http://localhost:8000` 的接口，浏览器控制台报错：

```text
Access to fetch at 'http://localhost:8000/posts' from origin 'http://localhost:5173'
has been blocked by CORS policy...
```

### 原因

浏览器的同源策略：网页只能请求「协议 + 域名 + 端口」都相同的地址。跨域请求需要服务器明确声明允许，这个声明机制就是 CORS（跨域资源共享）。

同源策略是浏览器的安全机制，curl、Postman、后端之间的调用都不受影响。「Postman 能通、前端不通」基本都是 CORS 问题。

### 解决：CORSMiddleware

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "http://localhost:5173",     # 前端开发地址
        "https://www.example.com",   # 上线后的前端域名
    ],
    allow_credentials=True,
    allow_methods=["*"],     # 允许所有 HTTP 方法
    allow_headers=["*"],     # 允许所有请求头（包括 Authorization）
)
```

- `allow_origins`：允许的来源。开发时可写 `["*"]`，生产环境必须列明具体域名；`allow_credentials=True` 时规范禁止使用 `*`。
- `allow_methods` / `allow_headers`：一般 `["*"]` 即可。

## 3. 自定义中间件：请求日志

用 `@app.middleware("http")` 装饰器记录每个请求的耗时：

```python
import logging
import time

from fastapi import Request

logger = logging.getLogger("app.access")
logging.basicConfig(level=logging.INFO)


@app.middleware("http")
async def log_requests(request: Request, call_next):
    start = time.perf_counter()

    response = await call_next(request)   # 调用后续处理（其他中间件和接口）

    elapsed_ms = (time.perf_counter() - start) * 1000
    logger.info(
        "%s %s → %d (%.1fms)",
        request.method,
        request.url.path,
        response.status_code,
        elapsed_ms,
    )
    return response
```

`call_next(request)` 之前的代码在请求阶段执行，之后的代码在响应阶段执行。重启后每个请求打印一行：

```text
INFO:app.access:GET /posts → 200 (12.3ms)
INFO:app.access:POST /login → 401 (45.6ms)
```

中间件必须用 `async def`，内部不做耗时同步操作。

## 4. 常用现成中间件

```python
# 响应压缩：大 JSON 自动 gzip
from fastapi.middleware.gzip import GZipMiddleware
app.add_middleware(GZipMiddleware, minimum_size=1000)

# 强制 HTTPS 跳转（生产环境）
from fastapi.middleware.httpsredirect import HTTPSRedirectMiddleware

# 限制 Host 头，防 Host 攻击（生产环境）
from fastapi.middleware.trustedhost import TrustedHostMiddleware
app.add_middleware(TrustedHostMiddleware, allowed_hosts=["api.example.com"])
```

### 验证 Gzip 生效

先发几篇文章，让 `/posts` 的响应超过 `minimum_size` 的 1000 字节，然后：

```bash
# 1) 不声明支持 gzip：拿到原始 JSON
curl -s http://127.0.0.1:8000/posts -o /dev/null -w "%{size_download} bytes\n"
# 9742 bytes

# 2) 请求头声明接受 gzip，-I 只看响应头
curl -H "Accept-Encoding: gzip" -I http://127.0.0.1:8000/posts
# HTTP/1.1 200 OK
# content-encoding: gzip        ← 压缩已生效
# content-length: 1287          ← 压缩后的长度
```

压缩需要双方协商：客户端用 `Accept-Encoding: gzip` 声明支持，服务端才压缩；响应小于 `minimum_size` 时不压缩（收益不足）。浏览器请求默认带这个头，前端代码无需修改。

## 本章小结

- 中间件包裹所有请求，适合日志、跨域、压缩等横切逻辑。
- 前端浏览器调不通、Postman 能通，基本是 CORS，加 `CORSMiddleware` 解决。
- 生产环境 `allow_origins` 必须写具体域名，不能用 `*`。
- 自定义中间件模板：处理前逻辑 → `await call_next(request)` → 处理后逻辑。