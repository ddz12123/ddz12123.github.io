---
sidebar_position: 0
---

# FastAPI 入门到实战教程

面向**学过 Python 基础**的开发者：按真实项目写法重构，不往 `main.py` 里塞测试代码，每节聚焦一个核心主题，覆盖 **`async def` vs `def`、依赖注入、中间件、`pydantic-settings`、JWT + RBAC、分层 Todo API、`pytest` 和生产部署**。

- 环境要求：**Python 3.10+**、**FastAPI 0.110+**、**Pydantic v2**、**Uvicorn**。
- 数据库衔接：本教程专注 HTTP API 层；持久化存库请搭配 [SQLAlchemy 2.0 教程](../sqlalchemy/)。

## 目录

### 第 1 章 入门准备
- [1.1 认识 FastAPI](01-入门准备/01-认识FastAPI.md) —— Starlette + Pydantic、框架选型与路线图
- [1.2 环境搭建](01-入门准备/02-环境搭建.md) —— `venv`（`python -m pip`）与 `uv` 搭建
- [1.3 第一个 API 程序](01-入门准备/03-第一个API程序.md) —— 干净的 `main.py`、`uvicorn` 启动与 `/docs`

### 第 2 章 请求与响应
- [2.1 路径参数与查询参数](02-请求与响应/01-路径与查询参数.md) —— 路由顺序、`Enum`、`:path`、`Query` 与别名
- [2.2 请求体与 Pydantic 模型](02-请求与响应/02-请求体与Pydantic模型.md) —— `BaseModel`、`Field`、`@field_validator`、`@model_validator` 与 `exclude_unset`
- [2.3 响应模型与状态码](02-请求与响应/03-响应模型与状态码.md) —— `-> OutModel` / `response_model`、泛型包装与响应类
- [2.4 表单与文件上传](02-请求与响应/04-表单与文件上传.md) —— `python-multipart`、`UploadFile` 安全校验与下载
- [2.5 错误处理](02-请求与响应/05-错误处理.md) —— `raise HTTPException`、业务异常与统一 404/422 格式

### 第 3 章 核心机制
- [3.1 `async def` 与 `def` 怎么选](03-核心机制/01-async与def并发模型.md) —— 事件循环 vs 线程池，避开阻塞性能大坑
- [3.2 依赖注入（Depends）](03-核心机制/02-依赖注入Depends.md) —— `Annotated` 语法拆解、嵌套/类/工厂依赖、`yield` 清理与 `dependency_overrides`
- [3.3 中间件与 CORS](03-核心机制/03-中间件与CORS.md) —— 洋葱模型、真实耗时/`X-Request-ID`、CORS 与 GZip

### 第 4 章 工程化与认证
- [4.1 项目拆分与生命周期](04-工程化与认证/01-项目拆分与生命周期.md) —— `APIRouter` 目录分层、`lifespan` 与 `BackgroundTasks`
- [4.2 配置管理](04-工程化与认证/02-配置管理.md) —— `pydantic-settings`、`.env.example` 与 `Depends(get_settings)`
- [4.3 JWT 认证与权限控制](04-工程化与认证/03-JWT认证与权限控制.md) —— `bcrypt` + `pyjwt`、对接配置、401 认证与 403 RBAC 鉴权

### 第 5 章 实战、测试与部署
- [5.1 分层版 Todo API 实战](05-实战测试与部署/01-TodoAPI实战.md) —— `schemas` / `services` / `routers` 分层 + 线程安全 CRUD
- [5.2 自动化测试](05-实战测试与部署/02-自动化测试.md) —— `pytest` + `TestClient` + `dependency_overrides` + `parametrize`
- [5.3 部署上线](05-实战测试与部署/03-部署上线.md) —— VM vs 容器 worker、非 root `Dockerfile`、`.dockerignore` 与 Nginx

### 附录
- [附录 A：常见错误排查](附录/01-常见错误排查.md)
- [附录 B：常用语法速查](附录/02-常用语法速查.md)

## 官方资料

- [FastAPI 中文官方文档](https://fastapi.tiangolo.com/zh/) / [Pydantic v2 文档](https://docs.pydantic.dev/latest/)
