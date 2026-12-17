# 1.3 第一个 API 程序与 Uvicorn 参数

本节创建最小可运行的 FastAPI 应用，并说明 Uvicorn 常用启动参数与 OpenAPI 文档端点。

## 1. 编写 `main.py`

```python
from fastapi import FastAPI

app = FastAPI(title="我的第一个 API", version="1.0.0")


@app.get("/")
def home():
    return {"message": "欢迎使用 FastAPI"}


@app.get("/greet/{name}")
def greet(name: str):
    return {"message": f"你好，{name}"}
```

- `FastAPI(title=..., version=...)`：创建 ASGI 应用实例，`title` / `version` 写入 OpenAPI `info` 字段。
- `@app.get(...)`：注册 HTTP `GET` 方法路由（同类装饰器：`post`、`put`、`patch`、`delete`、`options`、`head`）。
- `{name}` 与函数形参 `name: str` 同名绑定，自动进行路径段提取与类型校验。
- 返回 `dict`、`list` 或 Pydantic 模型时，FastAPI 默认通过 `jsonable_encoder` 序列化为 `application/json`，状态码 `200`。

## 2. 启动命令与 Uvicorn 常用参数

```bash
uvicorn main:app --reload
```

`main:app` 格式为 `<模块导入路径>:<ASGI 实例变量名>`。

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `--host` | `127.0.0.1` | 监听地址；容器或局域网访问须设为 `0.0.0.0` |
| `--port` | `8000` | 监听端口 |
| `--reload` | 关闭 | 监听文件变化自动重启（**仅限开发环境**，不可用于生产） |
| `--reload-dir` | 当前目录 | 缩小文件监听范围，避免扫描 `.venv` 或大日志目录 |
| `--workers` | `1` | 进程数（VM 生产使用；不可与 `--reload` 同开） |
| `--log-level` | `info` | 日志级别：`debug` / `info` / `warning` / `error` / `critical` |
| `--proxy-headers` | 开启 | 解析反向代理传递的 `X-Forwarded-Proto` / `X-Forwarded-For` |
| `--forwarded-allow-ips` | `127.0.0.1` | 允许信任代理头的上游 IP（前置 Nginx/LB 在内网不同 IP 时须按需配置） |

## 3. 内置文档端点与 `curl` 验证

| 路径 | 用途 | 生产关闭方式 |
| --- | --- | --- |
| `/docs` | Swagger UI 交互式调试页面 | `FastAPI(docs_url=None)` |
| `/redoc` | ReDoc 只读 API 文档 | `FastAPI(redoc_url=None)` |
| `/openapi.json` | OpenAPI 3.1 JSON 规范（供代码生成/Apifox 导入） | `FastAPI(openapi_url=None)` |

（Windows PowerShell 中 `curl` 为别名，须使用 `curl.exe`。）

```bash
curl -i http://127.0.0.1:8000/
curl http://127.0.0.1:8000/greet/%E5%B0%8F%E6%98%8E
```

响应：

```text
HTTP/1.1 200 OK
content-type: application/json

{"message":"欢迎使用 FastAPI"}
{"message":"你好，小明"}
```

## 常见启动报错

| 报错 | 原因 | 解决办法 |
| --- | --- | --- |
| `Attribute "app" not found in module "main"` | 实例变量名非 `app` 或工作目录错误 | 在 `main.py` 所在目录运行，或修正为 `文件名:变量名` |
| `error while attempting to bind on address ('127.0.0.1', 8000)` | 端口被占用 | 关闭旧进程或添加 `--port 8001` |
| `curl` 返回 connection refused | 服务未启动或启动时抛异常 | 检查服务终端日志 |

## 本节小结

- 最小应用由 `FastAPI()`、路由装饰器 `@app.<method>(path)` 与可 JSON 序列化返回值构成。
- 开发用 `uvicorn main:app --reload`；`--host`、`--workers`、`--proxy-headers` 用于部署调优。
- 默认提供 `/docs`、`/redoc`、`/openapi.json`，生产可按需传 `None` 关闭。
