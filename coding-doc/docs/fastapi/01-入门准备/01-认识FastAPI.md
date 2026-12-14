# 1.1 认识 FastAPI

FastAPI 是用 Python 编写 Web API 的框架：负责解析 HTTP 请求、路由分发、数据校验与响应转换，业务逻辑仍由开发者编写。

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/hello")
def say_hello():
    return {"message": "你好，FastAPI！"}
```

访问 `http://localhost:8000/hello` 即可得到上述 JSON 响应。

## 1. Web API 与 HTTP

API（Application Programming Interface，应用程序接口）是调用方与服务端之间请求/响应的约定。浏览器或 App 发请求，服务端处理后返回数据（通常是 JSON）。

### 请求（Request）

- **URL**：请求的地址，如 `https://api.example.com/users/1`
- **方法（Method）**：表明操作意图

| 方法 | 语义 | 例子 |
|------|------|------|
| GET | 获取数据 | 查询用户列表 |
| POST | 创建数据 | 注册一个新用户 |
| PUT / PATCH | 修改数据 | 修改用户昵称 |
| DELETE | 删除数据 | 删除一篇文章 |

- **请求体（Body）**：POST/PUT 时携带的数据，通常是 JSON
- **请求头（Headers）**：附加信息，如身份令牌

### 响应（Response）

- **状态码（Status Code）**

| 状态码 | 含义 |
|--------|------|
| 200 | 成功 |
| 201 | 创建成功 |
| 404 | 找不到资源 |
| 422 | 请求数据格式不对（FastAPI 校验失败时返回） |
| 500 | 服务器内部出错（代码抛异常） |

- **响应体**：返回的数据，通常是 JSON

### JSON 与 Python 对象

JSON 是前后端传数据的常用格式，结构与 Python 字典相近：

```json
{
  "id": 1,
  "name": "小明",
  "tags": ["python", "fastapi"],
  "is_active": true
}
```

差异：JSON 用 `true/false/null` 与双引号字符串，Python 用 `True/False/None`。FastAPI 自动完成 Python 对象与 JSON 的转换。

## 2. FastAPI 的特点

- **性能**：基于 Starlette，支持异步。
- **自动校验**：声明参数类型后，FastAPI 自动校验请求数据，不合法时返回错误信息。
- **自动文档**：访问 `/docs` 可打开可交互的接口文档并直接发送测试请求。
- **类型提示**：全面使用 Python 类型注解，编辑器可据此补全与检查类型。

对比同类框架：上手比 Django 简单，工具链比 Flask 更现代。

## 3. SQLAlchemy

SQLAlchemy 是 Python 的 ORM 库：用 Python 类和对象操作数据库，不必手写 SQL。例如插入一条用户记录，不必写 `INSERT INTO users (name) VALUES ('小明')`：

```python
user = User(name="小明")
db.add(user)
db.commit()
```

分工：FastAPI 接收请求并返回响应，SQLAlchemy 读写数据库。数据库与 ORM 的详细内容见第 3 章。

## 4. 适用范围

独立开发以下后端时均可使用本教程的组合：

- 管理系统后端（用户管理、商品管理等）
- 小程序 / App 服务端接口
- 博客、论坛类网站的 API
- 为 Python 脚本或 AI 模型套一层 HTTP 接口对外提供服务

## 本章小结

- API 是请求/响应的约定；HTTP 方法：GET 查、POST 增、PUT/PATCH 改、DELETE 删。
- FastAPI 写 API，SQLAlchemy 操作数据库，两者结合构成完整后端。
