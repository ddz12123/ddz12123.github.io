# 1.3 第一个 API 程序

本节写出并启动第一个真正的 FastAPI 服务，看懂每一行代码，并用浏览器 `/docs` 和 `curl` 验证。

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

逐行拆解：

| 代码 | 含义 |
| --- | --- |
| `app = FastAPI(...)` | 创建应用对象，`title` 和 `version` 会显示在自动文档顶部 |
| `@app.get("/")` | 把 HTTP `GET /` 路由绑定到下面的函数（同理有 `post`/`put`/`patch`/`delete`） |
| `{name}` 与 `name: str` | 路径里的动态参数，自动匹配并传给同名函数参数 |
| `return {...}` | 直接返回字典或列表，FastAPI 自动序列化为 JSON 响应 |

## 2. 启动开发服务

**终端 1**（保持运行，按 `Ctrl + C` 停止）：

```bash
uvicorn main:app --reload
```

- `main:app`：`main` 是文件名 `main.py`，`app` 是里面的 `FastAPI()` 变量名；
- `--reload`：保存代码后自动重启（**仅限开发环境**，上线务必关闭）。

> 如果装了 `fastapi[standard]`，也可以用 `fastapi dev main.py`，底层同样是热重载开发服务。

## 3. 验证接口与自动文档

打开浏览器访问：

| 地址 | 作用 |
| --- | --- |
| `http://127.0.0.1:8000/` | 访问根接口，看到 JSON |
| `http://127.0.0.1:8000/greet/小明` | 访问带路径参数的接口 |
| `http://127.0.0.1:8000/docs` | **Swagger UI 交互式文档**，可直接在网页填参数点运行 |
| `http://127.0.0.1:8000/redoc` | ReDoc 只读文档 |
| `http://127.0.0.1:8000/openapi.json` | 自动生成的 OpenAPI 规范 JSON |

或在**终端 2** 用 `curl` 验证（Windows PowerShell 请改用 `curl.exe`）：

```bash
curl -i http://127.0.0.1:8000/
curl http://127.0.0.1:8000/greet/%E5%B0%8F%E6%98%8E
```

预期响应：

```text
HTTP/1.1 200 OK
content-type: application/json

{"message":"欢迎使用 FastAPI"}
{"message":"你好，小明"}
```

## 常见启动报错

| 报错 | 原因 | 解决办法 |
| --- | --- | --- |
| `Attribute "app" not found in module "main"` | 变量名不叫 `app`，或没在 `main.py` 所在目录启动 | 确认目录，并把 `main:app` 改成 `文件名:变量名` |
| `error while attempting to bind on address ('127.0.0.1', 8000)` | `8000` 端口被占（旧进程未关） | 加 `--port 8001` 换端口，或停掉旧进程 |
| `curl` 连不上服务器 | 终端 1 没在运行或启动报错 | 先查看终端 1 日志 |

## 本节小结

- 最小三步：`FastAPI()` → `@app.get(...)` → 返回 `dict`；
- 开发启动用 `uvicorn main:app --reload`；
- 访问 `/docs` 即可在线调试，无需手写 Swagger 注释。
