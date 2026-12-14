# 1.3 第一个 API 程序

> 一句话：写出第一个 FastAPI 应用，看懂每行代码，学会启动服务、看自动文档并用 `TestClient` 验证。

## 知识点 1：编写最小 API 程序

新建 `main.py`：

```python
from fastapi import FastAPI
from fastapi.testclient import TestClient

app = FastAPI(title="我的第一个 API")


@app.get("/")
def home():
    return {"message": "欢迎使用 FastAPI"}


@app.get("/greet/{name}")
def greet(name: str):
    return {"message": f"你好，{name}"}


if __name__ == "__main__":
    client = TestClient(app)
    r1 = client.get("/")
    print("GET / ->", r1.status_code, r1.json())
    r2 = client.get("/greet/小明")
    print("GET /greet/小明 ->", r2.status_code, r2.json())
    r3 = client.get("/docs")
    print("GET /docs ->", r3.status_code, r3.headers["content-type"])
    r4 = client.get("/openapi.json")
    print("GET /openapi.json ->", r4.status_code, sorted(r4.json()["paths"].keys()))
```

运行 `python main.py`，运行结果：

```text
GET / -> 200 {'message': '欢迎使用 FastAPI'}
GET /greet/小明 -> 200 {'message': '你好，小明'}
GET /docs -> 200 text/html; charset=utf-8
GET /openapi.json -> 200 ['/', '/greet/{name}']
```

## 知识点 2：逐行解释

- `app = FastAPI(title=...)`：创建应用实例，`title` 会显示在接口文档标题栏。
- `@app.get("/")`：把 `GET /` 请求绑定到下面的函数（同理还有 `@app.post`、`@app.put`、`@app.patch`、`@app.delete`）。
- `{name}` 与 `def greet(name: str)`：路径里的动态参数，会自动传给同名函数参数。
- `return {...}`：直接返回 Python `dict` 或 `list`，FastAPI 自动序列化成 JSON 响应。
- `/docs` 和 `/openapi.json`：自动生成，零额外配置。

## 知识点 3：启动真实 HTTP 服务

在 `main.py` 所在目录执行：

```bash
uvicorn main:app --reload
```

- `main:app`：`main` 是文件名 `main.py`，`app` 是里面的 `FastAPI()` 变量名。
- `--reload`：改完代码保存后自动重启（只在开发时使用）。

服务启动后，在浏览器打开：

| 地址 | 作用 |
|------|------|
| `http://127.0.0.1:8000/` | 访问根接口，看到 JSON |
| `http://127.0.0.1:8000/greet/小明` | 访问带参数的接口 |
| `http://127.0.0.1:8000/docs` | Swagger 交互式文档（推荐调试） |
| `http://127.0.0.1:8000/redoc` | ReDoc 只读文档 |

也可用命令行 `curl` 验证：

```bash
curl http://127.0.0.1:8000/
```

:::tip
装了 `fastapi[standard]` 也可以用 `fastapi dev main.py` 启动，本质同样是带热重载的开发服务。
:::

## 常见错误

### 1. `uvicorn` 找不到 `app` 对象

报错：`Error loading ASGI app. Attribute "app" not found in module "main".`

原因：`main.py` 里变量名不叫 `app`，或者终端不在 `main.py` 所在目录。

✅ 解决：确认在 `main.py` 同目录执行，并把 `main:app` 改成 `文件名:变量名`。

### 2. 端口被占用

报错：`ERROR: [Errno 10048] error while attempting to bind on address ('127.0.0.1', 8000)`

✅ 解决：换一个端口启动：`uvicorn main:app --reload --port 8001`。

## 小结

- 核心三步：建 `FastAPI()` → 用 `@app.get(...)` 装饰函数 → 返回 `dict`。
- 开发启动用 `uvicorn main:app --reload`，换端口加 `--port 8001`。
- `/docs` 自动提供在线调试界面，`TestClient` 适合脚本/测试里直接调用。

## 练习

1. 新增一个 `GET /health` 接口，返回 `{"status": "ok"}`，用 `TestClient` 验证状态码为 200。

<details>
<summary>参考答案</summary>

```python
from fastapi import FastAPI
from fastapi.testclient import TestClient

app = FastAPI()


@app.get("/health")
def health():
    return {"status": "ok"}


client = TestClient(app)
r = client.get("/health")
print(r.status_code, r.json())
```

输出：

```text
200 {'status': 'ok'}
```

</details>

2. 新增一个 `GET /add/{a}/{b}` 接口（两个 `int` 参数），返回 `{"sum": a + b}`。

<details>
<summary>参考答案</summary>

```python
from fastapi import FastAPI
from fastapi.testclient import TestClient

app = FastAPI()


@app.get("/add/{a}/{b}")
def add(a: int, b: int):
    return {"sum": a + b}


client = TestClient(app)
r = client.get("/add/3/7")
print(r.status_code, r.json())
```

输出：

```text
200 {'sum': 10}
```

</details>
