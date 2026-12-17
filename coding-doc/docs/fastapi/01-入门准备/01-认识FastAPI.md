# 1.1 认识 FastAPI

FastAPI 是目前最受欢迎的 Python Web API 框架，专门用来写返回 JSON 的后端接口。它底层由两个成熟组件组成：

- **Starlette**：负责路由匹配、HTTP 请求/响应、中间件、WebSocket；
- **Pydantic**：负责参数校验、类型转换和 JSON 序列化。

你只需要写好**标准 Python 类型注解**，FastAPI 自动帮你免费送三件事：**参数校验、可读错误提示、可在线调试的 `/docs` 接口文档**。

## 一眼看懂最小 FastAPI 程序

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/users/{user_id}")
def get_user(user_id: int, lang: str = "zh"):
    return {"user_id": user_id, "lang": lang}
```

客户端请求：

- `GET /users/42?lang=en` → 自动返回 `200` 和 `{"user_id": 42, "lang": "en"}`（且 `user_id` 已经是 `int`）；
- `GET /users/abc` → 自动拦截并返回 `422` 和详细字段报错，连一行 `if` 校验都不用写。

## 与 Flask / Django 怎么选

| 框架 | 定位 | 适合场景 |
| --- | --- | --- |
| **FastAPI** | 现代异步 API 框架 | REST API、前后端分离后端、微服务、AI / 大模型接口（首选） |
| **Flask** | 极简微框架 | 极小工具站或老项目维护 |
| **Django** | 全家桶（自带 Admin、ORM、模板） | 需要开箱即用后台管理系统的大型传统网站 |

> FastAPI **不绑定数据库**，只专注做好 HTTP 接口层；需要接 MySQL/PostgreSQL 时，可独立搭配 [SQLAlchemy 2.0 教程](../../sqlalchemy/)。

## 本教程路线

```mermaid
flowchart LR
    A["01 入门准备"] --> B["02 请求与响应"]
    B --> C["03 核心机制<br/>async / Depends / 中间件"]
    C --> D["04 工程化与认证<br/>拆分 / 配置 / JWT"]
    D --> E["05 实战测试与部署"]
```

教程中所有接口代码均按**真实项目写法**编写（不把测试代码混进 `main.py`），统一用 `uvicorn` 启动 + `curl` 或 `/docs` 验证；自动化测试（`pytest` + `TestClient`）在 5.2 集中讲解。
