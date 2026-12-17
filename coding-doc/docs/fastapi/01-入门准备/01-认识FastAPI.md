# 1.1 FastAPI 架构与请求生命周期

FastAPI 是基于 Python 类型注解构建的 ASGI Web 框架，底层由 **Starlette**（ASGI 路由、中间件、WebSocket）与 **Pydantic v2**（数据解析、校验与 JSON 序列化）组成。

## 1. 请求处理管线

一次 HTTP 请求进入 FastAPI 应用后按以下顺序流转：

```mermaid
flowchart LR
    U["Uvicorn (ASGI Server)"] --> MW["Middleware<br/>（LIFO 洋葱模型）"]
    MW --> R["Starlette 路由匹配"]
    R --> D["Depends 依赖解析与注入"]
    D --> V["Pydantic 参数解析与校验<br/>（失败直接回 422）"]
    V --> H["路由函数执行<br/>（async 事件循环 / def 线程池）"]
    H --> S["响应模型过滤与 JSON 序列化"]
    S --> MW2["Middleware 后置处理"]
    MW2 --> U
```

## 2. ASGI vs WSGI

| 协议 | 代表框架 / 服务器 | 并发模型 | 长连接支持 |
| --- | --- | --- | --- |
| **WSGI**（同步） | Flask / Django + Gunicorn 同步 worker | 单线程处理单个请求，阻塞等待 I/O | 不原生支持 WebSocket / SSE |
| **ASGI**（异步） | FastAPI / Starlette + Uvicorn | 基于 `asyncio` 事件循环，并自动将同步 `def` 路由调度至线程池 | 原生支持 WebSocket、HTTP/2（经 Hypercorn/Nginx）、流式响应 |

## 3. 类型注解驱动的三项内置能力

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/users/{user_id}")
def get_user(user_id: int, lang: str = "zh"):
    return {"user_id": user_id, "lang": lang}
```

仅基于函数签名类型注解，FastAPI 自动生成：

1. **运行时解析与强制转换**：`GET /users/42?lang=en` 中路径片段 `"42"` 被解析为 `int(42)`；
2. **输入校验与 `422` 错误响应**：`GET /users/abc` 在进入函数体前被拦截，返回 HTTP `422` 与精确到 `loc` 的 JSON 错误明细；
3. **OpenAPI 3.1 Schema**：自动生成 `/openapi.json`，并渲染为 `/docs`（Swagger UI）与 `/redoc`。

## 4. 框架选型对比

| 框架 | 架构定位 | 内置组件 | 典型适用场景 |
| --- | --- | --- | --- |
| **FastAPI** | 现代异步 API 框架 | 路由 + Pydantic 校验 + OpenAPI + DI（无内置 ORM/Admin） | REST API、微服务、前后端分离后端、AI 推理接口 |
| **Flask** | 同步 WSGI 微框架 | 路由 + Jinja2 模板（校验/文档需第三方扩展） | 小型工具站、存量 WSGI 系统维护 |
| **Django** | 全栈 MVC/MVT 框架 | ORM、Migrations、Admin、Auth、模板引擎 | 依赖开箱即用后台管理的中大型业务系统 |

> FastAPI 不绑定数据库层，持久化通常搭配 [SQLAlchemy 2.0 教程](../../sqlalchemy/)。

## 本教程章节路线

```mermaid
flowchart LR
    A["01 入门准备"] --> B["02 请求与响应<br/>参数 / Pydantic v2 / 异常"]
    B --> C["03 核心机制<br/>async / Depends / 中间件"]
    C --> D["04 工程化与认证<br/>拆分 / Settings / JWT"]
    D --> E["05 实战测试与部署<br/>Todo API / pytest / Docker"]
```

## 本节小结

- FastAPI = Starlette（ASGI 路由/中间件）+ Pydantic v2（校验与序列化）。
- 请求依次经过 Middleware → 路由匹配 → `Depends` → 参数校验（`422`）→ 端点函数 → 响应过滤序列化。
- 不内置 ORM，可与 SQLAlchemy 2.0 独立组合。
