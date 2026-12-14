# 2.3 请求体与 Pydantic 模型

> 一句话：用 Pydantic `BaseModel` 接收并校验 JSON 请求体，支持嵌套模型、自定义校验和部分更新。

## 知识点 1：`BaseModel`、`Field` 与自定义校验

函数参数类型设为 Pydantic `BaseModel` 子类时，FastAPI 自动把 HTTP 请求体 JSON 解析并校验成该对象；校验失败返回 `422`。

- `Field(...)`：给字段加长度、范围、默认值等约束。
- `@field_validator`（Pydantic v2 需搭配 `@classmethod`）：写自定义校验逻辑。
- `model_dump()`：把模型转回 `dict`（v2 写法，替代旧版 `.dict()`）。

```python
from fastapi import FastAPI
from fastapi.testclient import TestClient
from pydantic import BaseModel, Field, field_validator


class UserCreate(BaseModel):
    name: str = Field(min_length=2, max_length=20)
    age: int = Field(ge=0, le=150)
    email: str | None = None

    @field_validator("name")
    @classmethod
    def no_blank(cls, v: str) -> str:
        if not v.strip():
            raise ValueError("姓名不能为空白")
        return v.strip()


app = FastAPI()


@app.post("/users")
def create_user(user: UserCreate):
    return {"received": user.model_dump()}


if __name__ == "__main__":
    c = TestClient(app)
    print("ok:", c.post("/users", json={"name": " 小红 ", "age": 22}).json())
    r_bad = c.post("/users", json={"name": "  ", "age": -1})
    print("bad:", r_bad.status_code, [(e["loc"], e["msg"]) for e in r_bad.json()["detail"]])
```

运行结果：

```text
ok: {'received': {'name': '小红', 'age': 22, 'email': None}}
bad: 422 [(['body', 'name'], 'Value error, 姓名不能为空白'), (['body', 'age'], 'Input should be greater than or equal to 0')]
```

## 知识点 2：嵌套模型与路径/查询参数混用

模型字段可以直接是另一个 `BaseModel`，FastAPI 会递归校验整棵 JSON 树；同时函数签名里可以照常混写路径参数和查询参数。

```python
from fastapi import FastAPI
from fastapi.testclient import TestClient
from pydantic import BaseModel, Field


class Address(BaseModel):
    city: str
    street: str


class OrderCreate(BaseModel):
    product: str
    count: int = Field(gt=0)
    address: Address


app = FastAPI()


@app.post("/orders")
def create_order(order: OrderCreate, urgent: bool = False):
    return {"urgent": urgent, "city": order.address.city, "count": order.count}


if __name__ == "__main__":
    c = TestClient(app)
    payload = {
        "product": "书",
        "count": 2,
        "address": {"city": "北京", "street": "中关村"},
    }
    print(c.post("/orders?urgent=true", json=payload).json())
```

运行结果：

```text
{'urgent': True, 'city': '北京', 'count': 2}
```

## 知识点 3：部分更新 `exclude_unset=True`

`PATCH` 接口通常只传要改的字段。用 `model_dump(exclude_unset=True)` 只提取客户端**真正传了**的字段，避免把没传的字段覆盖成 `None`。

```python
from fastapi import FastAPI
from fastapi.testclient import TestClient
from pydantic import BaseModel


class UserPatch(BaseModel):
    name: str | None = None
    age: int | None = None
    email: str | None = None


app = FastAPI()
users_db = {1: {"id": 1, "name": "小明", "age": 20, "email": "a@b.com"}}


@app.patch("/users/{user_id}")
def patch_user(user_id: int, patch: UserPatch):
    data = patch.model_dump(exclude_unset=True)
    users_db[user_id].update(data)
    return {"updated_fields": list(data.keys()), "user": users_db[user_id]}


if __name__ == "__main__":
    c = TestClient(app)
    print(c.patch("/users/1", json={"age": 25}).json())
```

运行结果：

```text
{'updated_fields': ['age'], 'user': {'id': 1, 'name': '小明', 'age': 25, 'email': 'a@b.com'}}
```

## 常见错误

### 1. 用 `GET` 请求传请求体

`GET` 通常没有请求体，新建/修改数据请用 `POST`、`PUT` 或 `PATCH`。

### 2. 部分更新直接 `patch.model_dump()`

❌ 不加 `exclude_unset=True` 时，没传的 `name` 和 `email` 会变成 `None`，把原数据冲掉。

✅ 局部更新一律用 `patch.model_dump(exclude_unset=True)`。

### 3. 仍用 Pydantic v1 的旧写法

Pydantic v2 用 `model_dump()` / `model_validate()` / `@field_validator`，不要再写 `.dict()` 或 `@validator`。

## 小结

- 继承 `BaseModel` 定义 JSON 请求体结构，自动解析、校验并返回 `422`。
- `Field` 控制范围/长度/默认值，`@field_validator` 做自定义校验。
- 支持嵌套模型，也能与路径参数、查询参数写在同一个接口函数里。
- `PATCH` 接口配合 `model_dump(exclude_unset=True)` 安全更新部分字段。

## 练习

1. 定义 `BookCreate` 模型（`title: str` 长度 1~50、`price: float` 大于 0），写 `POST /books` 返回 `{"title": ..., "price": ...}`，并用 `TestClient` 测正常与负数价格。

<details>
<summary>参考答案</summary>

```python
from fastapi import FastAPI
from fastapi.testclient import TestClient
from pydantic import BaseModel, Field


class BookCreate(BaseModel):
    title: str = Field(min_length=1, max_length=50)
    price: float = Field(gt=0)


app = FastAPI()


@app.post("/books")
def create_book(book: BookCreate):
    return {"title": book.title, "price": book.price}


c = TestClient(app)
print(c.post("/books", json={"title": "Python 入门", "price": 59.0}).status_code)
print(c.post("/books", json={"title": "坏书", "price": -5}).status_code)
```

输出：

```text
200
422
```

</details>
