# 2.2 请求体与 Pydantic v2 模型

将路由参数类型声明为 Pydantic `BaseModel` 子类时，FastAPI 自动读取 HTTP JSON Body 并执行类型转换（Coercion）与规则校验，校验失败直接返回 HTTP `422`。

## 1. `Field`、`ConfigDict` 与嵌套模型

```python
from typing import Literal

from fastapi import FastAPI
from pydantic import BaseModel, ConfigDict, Field

app = FastAPI()


class Address(BaseModel):
    city: str = Field(min_length=1)
    zip_code: str = Field(pattern=r"^\d{6}$")


class OrderCreate(BaseModel):
    model_config = ConfigDict(
        str_strip_whitespace=True,  # 自动去除所有 str 字段首尾空白
        extra="forbid",             # 拒绝请求体中未声明的多余字段（防脏入参）
    )

    title: str = Field(min_length=2, max_length=50)
    price: float = Field(gt=0)
    pay_type: Literal["alipay", "wechat", "card"]
    note: str | None = None
    tags: list[str] = Field(default_factory=list, max_length=5)
    address: Address


# 请求体、路径参数、查询参数可混写于同一函数签名
@app.post("/orders", status_code=201)
def create_order(order: OrderCreate, urgent: bool = False):
    return {"urgent": urgent, "order": order.model_dump()}
```

### 常用 `ConfigDict` 选项

| 配置项 | 默认值 | 行为 |
| --- | --- | --- |
| `extra` | `"ignore"` | `"ignore"` 忽略未知字段；`"forbid"` 返回 `422`；`"allow"` 保留未知字段 |
| `strict` | `False` | `True` 关闭隐式类型转换（如禁止 `"123"` 自动转 `int(123)`） |
| `str_strip_whitespace` | `False` | 校验前自动执行 `.strip()` |
| `populate_by_name` | `False` | 使用 `alias` 时是否同时允许按原 Python 字段名传入 |
| `from_attributes` | `False` | 允许从 ORM 实例属性读取数据（`SQLAlchemy -> Pydantic` 输出模型必备） |
| `frozen` | `False` | 生成不可变模型（修改字段抛 `ValidationError`，可哈希） |

> 默认 lax 模式下，`"123"` 可转 `int(123)`、`399` 可转 `float(399.0)`；`Field(default_factory=list)` 为每个实例创建独立新列表。

## 2. 多态辨别联合（Discriminated Union）

当同一字段可能接收多种不同结构时，用 `Field(discriminator="...")` 替代普通 `Union`（可提升校验性能并输出精确错误）：

```python
from typing import Annotated, Literal

from pydantic import BaseModel, Field


class CardPay(BaseModel):
    method: Literal["card"]
    last4: str = Field(pattern=r"^\d{4}$")


class AlipayPay(BaseModel):
    method: Literal["alipay"]
    account: str


Payment = Annotated[CardPay | AlipayPay, Field(discriminator="method")]
```

### 多请求体与 `Body(embed=True)`

- 若签名包含单个 `BaseModel`，FastAPI 期望请求体直接为该模型 JSON：`{"title": "..."}`。
- 若签名包含两个及以上 `BaseModel`（如 `item: Item, user: User`），或显式使用 `Body(embed=True)`，则期望外层以参数名为键包裹：`{"item": {...}, "user": {...}}`。

## 3. 自定义校验器：`@field_validator` 与 `@model_validator`

校验器抛出 `ValueError` 或 `AssertionError` 时，FastAPI 自动转为 HTTP `422`。

| 装饰器 | 常用 `mode` | 执行时机 | 参数与返回值 |
| --- | --- | --- | --- |
| `@field_validator("col")` | `"after"`（默认） | Pydantic 类型转换完成后 | 需加 `@classmethod`；收 `(cls, v)`，**必须返回处理后的值** |
| `@field_validator("col")` | `"before"` | 类型转换之前（原始输入） | 适合预处理脏字符串、逗号分隔转列表 |
| `@model_validator(mode="after")` | `"after"` | 全部字段均校验通过后 | 普通实例方法，收 `(self)`，**必须 `return self`** |
| `@model_validator(mode="before")` | `"before"` | 解析前（原始 dict） | 需加 `@classmethod`；收 `(cls, data)`，返回 `dict` |

```python
from pydantic import BaseModel, Field, field_validator, model_validator


class RegisterIn(BaseModel):
    username: str = Field(min_length=2, max_length=20)
    password: str = Field(min_length=6)
    confirm_password: str

    @field_validator("username")
    @classmethod
    def check_username(cls, v: str) -> str:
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

## 4. 局部更新 `PATCH` 与 `exclude_unset=True`

```python
class UserPatch(BaseModel):
    name: str | None = None
    age: int | None = Field(default=None, ge=0, le=150)


patch = UserPatch(age=25)
print(patch.model_dump())                    # {'name': None, 'age': 25}
print(patch.model_dump(exclude_unset=True))  # {'age': 25}
```

- `exclude_unset=True`：仅导出请求 JSON 中**显式出现**的键（区分“未传 `name`”与“显式传 `name: null`”）。
- 其余 `model_dump()` 常用参数：`exclude_none=True`、`exclude_defaults=True`、`include={"id", "name"}`、`exclude={"password"}`、`mode="json"`（将 `datetime`/`Decimal`/`UUID` 转为 JSON 原生类型）。
- 反序列化快捷方法：`Model.model_validate(dict_obj)`、`Model.model_validate_json(raw_json_str)`（后者走 Rust `pydantic-core` 解析，性能更高）。

> **Pydantic v2 vs v1 常用 API 替换**：
> - `.dict()` → `model_dump()`
> - `.json()` → `model_dump_json()`
> - `.parse_obj()` / `.parse_raw()` → `model_validate()` / `model_validate_json()`
> - `@validator` → `@field_validator`（配 `@classmethod`）
> - `@root_validator` → `@model_validator`
> - `class Config: orm_mode = True` → `model_config = ConfigDict(from_attributes=True)`

## 5. `curl` 验证

```bash
curl -X POST "http://127.0.0.1:8000/orders?urgent=true" \
  -H "Content-Type: application/json" \
  -d '{"title":"机械键盘","price":399,"pay_type":"alipay","tags":["数码"],"address":{"city":"上海","zip_code":"200000"}}'
```

返回 `201`：

```json
{"urgent":true,"order":{"title":"机械键盘","price":399.0,"pay_type":"alipay","note":null,"tags":["数码"],"address":{"city":"上海","zip_code":"200000"}}}
```

## 常见坑

| 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `PATCH` 更新将未传字段覆写为 `null` | 未传 `exclude_unset=True` | 使用 `body.model_dump(exclude_unset=True)` |
| `@field_validator` 报缺 `@classmethod` | 沿用了 v1 `@validator` 写法 | 在装饰器下方添加 `@classmethod` |
| `@model_validator(mode="after")` 返回 `None` | 忘记 `return self` | 方法末尾必须 `return self` |
| `extra="forbid"` 下传了前端多余字段回 `422` | 模型启用了严格未知字段拦截 | 视接口契约决定是否保留 `"forbid"` 或改回 `"ignore"` |

## 本节小结

- 请求体通过继承 `BaseModel` 定义，配合 `Field`、`ConfigDict`、`Literal` 与嵌套模型完成声明式校验。
- 多态字段用 `Field(discriminator=...)`；单/跨字段自定义规则用 `@field_validator` 与 `@model_validator(mode="after")`。
- `PATCH` 必须使用 `model_dump(exclude_unset=True)`；全程采用 Pydantic v2 API。
