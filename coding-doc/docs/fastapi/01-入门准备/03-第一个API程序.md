# 1.3 第一个 API 程序

FastAPI 程序由应用实例与路径操作函数组成：用装饰器把函数注册为接口，函数返回值自动转为 JSON 响应。

## 1. Hello World

在项目目录新建 `main.py`：

```python
from fastapi import FastAPI

# 创建应用实例，整个项目的核心对象
app = FastAPI()


# 定义一个接口：当有人用 GET 方法访问 "/" 时，执行下面的函数
@app.get("/")
def read_root():
    return {"message": "Hello, FastAPI!"}
```

逐行说明：

1. `from fastapi import FastAPI`：导入框架。
2. `app = FastAPI()`：创建应用实例，即整个后端服务的核心对象。
3. `@app.get("/")`：装饰器，把下面的函数注册为路径为 `/`、方法为 GET 的接口。被注册的函数叫路径操作函数。
4. `return {"message": ...}`：返回字典，FastAPI 自动转为 JSON 响应。

## 2. 启动服务

在终端（虚拟环境已激活）执行：

```bash
fastapi dev main.py
```

`fastapi dev` 是官方推荐的开发模式启动命令。等价的老写法：

```bash
uvicorn main:app --reload
```

其中 `main` 是文件名（main.py），`app` 是文件中的变量名，`--reload` 表示改代码后自动重启。

启动成功输出类似：

```text
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Application startup complete.
```

## 3. 访问接口

浏览器访问 http://127.0.0.1:8000 ，得到：

```json
{"message": "Hello, FastAPI!"}
```

说明：

- `127.0.0.1`（即 `localhost`）表示本机，`8000` 是端口号。
- 在浏览器地址栏访问即发送 GET 请求；POST 等方法需用 `/docs` 页面测试。
- 在终端按 `Ctrl+C` 停止服务。

## 4. 自动交互文档

服务运行时访问 http://127.0.0.1:8000/docs 。这是 Swagger UI 交互文档：每个接口自动出现，可直接在页面测试——点开接口、点击 `Try it out`、点击 `Execute`，下方显示真实的请求与响应结果。

只读文档在 http://127.0.0.1:8000/redoc 。

## 5. 多个接口

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def read_root():
    return {"message": "Hello, FastAPI!"}


@app.get("/ping")
def ping():
    """健康检查接口，常用于确认服务是否存活"""
    return {"status": "ok"}


@app.get("/users")
def list_users():
    # 先用写死的假数据模拟，学了数据库后换成真数据
    return [
        {"id": 1, "name": "小明"},
        {"id": 2, "name": "小红"},
    ]


@app.post("/users")
def create_user():
    # POST 方法：注意在浏览器地址栏是无法直接测试 POST 的，要用 /docs 页面
    return {"message": "用户创建成功（假装的）"}
```

保存后服务自动重启，刷新 `/docs` 可看到四个接口。

## 6. 给文档加点信息（可选）

```python
app = FastAPI(
    title="我的第一个 API",
    description="跟着教程学习 FastAPI",
    version="0.1.0",
)
```

刷新 `/docs` 可以看到标题变化。

## 7. 常见问题

**端口被占用：**

```bash
fastapi dev main.py --port 8001
```

**改了代码没生效：** 确认使用 `fastapi dev`（自带热重载）；查看终端报错，语法错误会导致重启失败。

**其他设备访问：**

```bash
fastapi dev main.py --host 0.0.0.0
```

再用电脑的局域网 IP（如 `192.168.1.100:8000`）访问。

## 本章小结

- `app = FastAPI()` 创建应用，`@app.get("/路径")` 注册接口。
- `fastapi dev main.py` 启动开发服务器，改代码自动重启。
- 返回字典/列表会自动变成 JSON。
- `/docs` 是自动生成的交互文档，是主要的调试工具。
