# 1.1 认识 FastAPI

> 一句话：了解 FastAPI 是什么、能做什么、有什么特点，并看一眼最小 API 程序。

## 知识点 1：FastAPI 是什么

- **FastAPI** 是现代 Python Web API 框架，专门用来写返回 JSON 的后端接口。
- 底层基于 **Starlette**（处理路由、HTTP、中间件）和 **Pydantic**（参数校验与 JSON 序列化）。
- 写好类型注解，自动得到：**参数校验**、**报错信息**、**交互式文档**（`/docs`）。

## 知识点 2：核心特点

- **写法简洁**：函数加装饰器就是一个接口，比 Django 轻很多。
- **自动校验**：写 `item_id: int`，传 `"abc"` 自动返回 HTTP `422` 错误。
- **自动文档**：启动后打开 `/docs`，直接在网页里点按钮测接口。
- **性能高**：支持 `async def` 异步，也兼容普通 `def`。

## 知识点 3：一个最小的 FastAPI 程序

```python
from fastapi import FastAPI
from fastapi.testclient import TestClient

app = FastAPI()


@app.get("/")
def read_root():
    return {"message": "Hello, FastAPI!"}


if __name__ == "__main__":
    client = TestClient(app)
    r = client.get("/")
    print(r.status_code, r.json())
```

运行结果：

```text
200 {'message': 'Hello, FastAPI!'}
```

:::tip
`TestClient` 让你不用起服务器也能直接测试接口，本教程所有示例都会附带它来验证输出。想启动真正能用浏览器访问的服务，看 1.3。
:::

## 小结

- FastAPI 是基于 Starlette + Pydantic 的现代 Python API 框架。
- 利用 Python 类型注解自动完成参数校验和接口文档生成。
- 适合写 RESTful API、微服务、AI 服务接口等后端场景。
- 本教程专注 FastAPI 本身；需要接数据库请配合 [SQLAlchemy 2.0 教程](../../sqlalchemy/)。
