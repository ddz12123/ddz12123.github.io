# 2.2 请求体与 Pydantic 模型

当接口参数类型继承自 Pydantic 的 **`BaseModel`** 时，FastAPI 会自动把 HTTP 请求体的 JSON 解析并校验成该对象；任何字段缺失、类型不对或不符合规则都会自动返回 `422`。

## 1. 基础模型、`Field` 与嵌套模型

- **必填字段**：不写默认值（`title: str`）；
- **可选字段**：写 `| None = None` 或默认值；
- **`Field(...)`**：加范围、长度、示例等约束（`min_length`、`max_length`、`ge`、`gt`、`le`、`lt`）；
- **枚举限制**：用 `Literal["alipay", "wechat", "card"]` 比单独写 `Enum` 类更轻量；
- **嵌套模型**：字段类型直接写另一个 `BaseModel`，FastAPI 会递归校验整棵 JSON 树。

```python
from typing import Literal

from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI()


class Address(BaseModel):
    city: str = Field(min_length=1)
    zip_code: str = Field(pattern=r"^\d{6}$")


class OrderCreate(BaseModel):
    title: str = Field(min_length=2, max_length=50)
    price: float = Field(gt=0)
    pay_type: Literal["alipay", "wechat", "card"]
    note: str | None = None
    tags: list[str] = Field(default_factory=list, max_length=5)
    address: Address


# 路径/查询/请求体可以同时写在一个接口函数里
@app.post("/orders", status_code=201)
def create_order(order: OrderCreate, urgent: bool = False):
    return {"urgent": urgent, "order": order.model_dump()}
```

## 2. 自定义校验：`@field_validator` 与 `@model_validator`

- **单字段校验**（如去空白、禁止纯空格）：用 **`@field_validator`**（Pydantic v2 必须配 `@classmethod`）；
- **跨字段校验**（如“确认密码必须等于密码”）：用 **`@model_validator(mode="after")`**。

```python
from pydantic import BaseModel, Field, field_validator, model_validator


class RegisterIn(BaseModel):
    username: str = Field(min_length=2, max_length=20)
    password: str = Field(min_length=6)
    confirm_password: str

    @field_validator("username")
    @classmethod
    def strip_username(cls, v: str) -> str:
        v = v.strip()
        if not v:
            raise ValueError("用户名不能为空白")
        return v

    @model_validator(mode="after")
    def check_passwords_match(self):
        if self.password != self.confirm_password:
            raise ValueError("两次输入的密码不一致")
        return self
```

## 3. 局部更新 `PATCH` 必用：`exclude_unset=True`

更新接口通常允许客户端**只传想改的那一个字段**。直接调 `model_dump()` 会把没传的字段也带成 `None`，把数据库里的原值冲掉！

```python
class UserPatch(BaseModel):
    name: str | None = None
    age: int | None = Field(default=None, ge=0, le=150)


# 客户端传 {"age": 25} 时：
# patch.model_dump()                   -> {"name": None, "age": 25}  ❌ 会覆盖 name
# patch.model_dump(exclude_unset=True) -> {"age": 25}                ✅ 只改传了的字段
```

> **Pydantic v2 vs v1**：统一使用 `model_dump()`、`model_dump_json()`、`model_validate()`、`@field_validator`、`@model_validator`，不要再抄老教程里的 `.dict()`、`@validator`、`@root_validator`。

## 4. `curl` 验证

```bash
curl -X POST "http://127.0.0.1:8000/orders?urgent=true" \
  -H "Content-Type: application/json" \
  -d '{"title":"机械键盘","price":399,"pay_type":"alipay","tags":["数码"],"address":{"city":"上海","zip_code":"200000"}}'
```

预期返回 `201`：

```json
{"urgent":true,"order":{"title":"机械键盘","price":399.0,"pay_type":"alipay","note":null,"tags":["数码"],"address":{"city":"上海","zip_code":"200000"}}}
```

## 常见坑

| 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `PATCH` 改了一个字段，别的字段全变 `null` | 忘了加 `exclude_unset=True` | 改成 `body.model_dump(exclude_unset=True)` |
| `tags: list[str] = []` 规范告警 / 怕共享 | 习惯问题 | 在 Pydantic 里推荐写 `Field(default_factory=list)` |
| 抄网上代码报 `@validator` / `.dict()` 废弃或报错 | 用了 Pydantic v1 语法 | 改用 v2 的 `@field_validator` / `model_dump()` |
| `@field_validator` 报缺 `@classmethod` | Pydantic v2 要求 | 在装饰器下方紧跟 `@classmethod` |

## 本节小结

- 继承 `BaseModel` 定义 JSON 请求体，`Field` 加约束，`Literal` 限制枚举；
- 单字段自定义校验用 `@field_validator`，跨字段校验用 `@model_validator(mode="after")`；
- 局部更新 `PATCH` 必用 `model_dump(exclude_unset=True)`；全程使用 Pydantic v2 写法。
