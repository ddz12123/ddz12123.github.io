# 2.3 请求体与 Pydantic 模型

请求体是 POST/PUT 等请求携带的 JSON 数据。FastAPI 用 Pydantic 模型声明其结构：定义模型类并将其作为函数参数类型，即可自动解析与校验请求体。

```text
POST /users
Content-Type: application/json

{
  "username": "xiaoming",
  "email": "xiaoming@example.com",
  "age": 18
}
```

结构化数据（尤其创建/修改操作）用请求体；少量简单过滤参数用查询参数（见 2.2）。

## 1. 用 Pydantic 模型声明请求体

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()


# 定义数据模型：继承 BaseModel，用类属性声明字段
class UserCreate(BaseModel):
    username: str
    email: str
    age: int
    bio: str | None = None   # 可选字段，默认 None


@app.post("/users")
def create_user(user: UserCreate):
    # 到这里，user 已经是校验通过的 Python 对象了
    # 用点号访问字段
    return {
        "message": f"用户 {user.username} 创建成功",
        "email": user.email,
        "age": user.age,
    }
```

在 `/docs` 中点开 `POST /users` → `Try it out` 可见已填好示例结构的 JSON 编辑框。FastAPI 自动完成：读取请求体 JSON、按模型校验字段、转成 `UserCreate` 对象传入函数、生成请求体结构文档。

校验失败返回 422。如在请求体中删掉 `email`：

```json
{
  "username": "xiaoming",
  "age": 18
}
```

收到：

```json
{
  "detail": [
    {
      "type": "missing",
      "loc": ["body", "email"],
      "msg": "Field required",
      "input": {"username": "xiaoming", "age": 18}
    }
  ]
}
```

排查方法：`loc: ["body", "email"]` 表示请求体中的 `email` 字段出错，`msg` 说明原因，`input` 回显实际发送的内容。把 `age` 改为 `"abc"` 时对应 `loc: ["body", "age"]`、`type: "int_parsing"`。

## 2. 字段校验：Field

细粒度规则用 `Field`：

```python
from pydantic import BaseModel, Field


class UserCreate(BaseModel):
    username: str = Field(min_length=3, max_length=20, description="用户名，3-20个字符")
    email: str = Field(pattern=r"^[\w.-]+@[\w.-]+\.\w+$", description="邮箱")
    age: int = Field(ge=0, le=150, description="年龄")
    bio: str | None = Field(default=None, max_length=200, description="个人简介")
```

邮箱也可使用 Pydantic 内置类型：先安装 `pip install "pydantic[email]"`，再声明 `email: EmailStr`。

## 3. 模型嵌套

```python
class Address(BaseModel):
    city: str
    street: str


class UserCreate(BaseModel):
    username: str
    address: Address              # 嵌套单个对象
    hobbies: list[str] = []       # 字符串列表
```

对应 JSON：

```json
{
  "username": "xiaoming",
  "address": {"city": "北京", "street": "中关村大街1号"},
  "hobbies": ["篮球", "编程"]
}
```

嵌套字段以 `user.address.city`、`user.hobbies[0]` 访问。

## 4. 路径参数 + 查询参数 + 请求体混用

```python
@app.put("/users/{user_id}")
def update_user(
    user_id: int,          # 在路径模板里 → 路径参数
    user: UserCreate,      # Pydantic 模型 → 请求体
    notify: bool = False,  # 普通类型有默认值 → 查询参数
):
    return {"user_id": user_id, "notify": notify, "data": user}
```

| 参数特征 | 识别为 |
|----------|--------|
| 名字出现在路径 `{}` 里 | 路径参数 |
| Pydantic 模型类型 | 请求体 |
| 其他简单类型（int/str/bool...） | 查询参数 |

## 5. 模型的常用方法

```python
user = UserCreate(username="xiaoming", email="a@b.com", age=18)

user.model_dump()          # 转成 Python 字典
user.model_dump_json()     # 转成 JSON 字符串
user.model_dump(exclude_unset=True)   # 只包含调用方实际传了的字段（做部分更新时很有用）
UserCreate.model_validate({"username": "x", "email": "a@b.com", "age": 1})  # 从字典创建并校验
```

运行结果对照（第 1 节的四字段模型，创建时未传 `bio`）：

```python
user = UserCreate(username="xiaoming", email="a@b.com", age=18)

user.model_dump()
# {'username': 'xiaoming', 'email': 'a@b.com', 'age': 18, 'bio': None}

user.model_dump(exclude_unset=True)
# {'username': 'xiaoming', 'email': 'a@b.com', 'age': 18}
# bio 未传时：model_dump() 补默认值 None 全量导出，exclude_unset 直接略过

user.model_dump_json()
# '{"username":"xiaoming","email":"a@b.com","age":18,"bio":null}'

UserCreate.model_validate({"username": "x", "email": "a@b.com", "age": 1})
# UserCreate(username='x', email='a@b.com', age=1, bio=None)
```

以上为 Pydantic v2 方法名。旧教程中的 `.dict()`、`.json()`、`parse_obj()` 是 v1 写法，含义相同。

## 6. 创建模型与返回模型分离

注册接口的输入与输出字段不同：前端提交用户名、邮箱、密码；接口返回 id、用户名、邮箱、注册时间，不能返回密码。因此同一概念定义多个模型（Schema 分离），`UserOut` 在 2.4 用 `response_model` 使用：

```python
class UserCreate(BaseModel):
    """创建时接收的数据"""
    username: str
    email: str
    password: str


class UserOut(BaseModel):
    """返回给前端的数据（没有 password）"""
    id: int
    username: str
    email: str
```

## 本章小结

- 请求体 = POST/PUT 携带的 JSON 数据。
- 定义 `BaseModel` 子类并作为函数参数类型，即自动解析、校验请求体。
- `Field()` 提供细粒度校验；模型可嵌套。
- 路径/查询/请求体参数可混用，FastAPI 按特征自动识别。
- 输入模型与输出模型分开定义（如 `UserCreate` / `UserOut`）。
