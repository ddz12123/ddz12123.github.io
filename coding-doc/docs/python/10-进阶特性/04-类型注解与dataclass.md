# 10.4 类型注解、dataclass 与枚举

现代 Python 项目（尤其是 FastAPI、Pydantic、SQLAlchemy 2.0）几乎处处都带着**类型注解（Type Hints）**。掌握本节内容，既能让 IDE 补全和查错更准，也是顺畅读懂后端框架代码的关键一步。

> 核心前提：**Python 类型注解在运行时默认不强制校验**！写成 `def add(a: int, b: int) -> int:` 只是给开发者、IDE 和静态检查工具（如 `mypy` / `pyright`）看的“契约”，真传了 `"1"` 和 `"2"` 也不会自动抛 `TypeError`（除非像 Pydantic / FastAPI 那样主动读取注解并做运行时校验）。

## 现代类型注解语法（Python 3.10+）

以前要从 `typing` 导入 `List`、`Dict`、`Optional`、`Union`；在 **Python 3.10+** 里直接用内置类型和 `|` 即可，清爽得多：

```python live_py title=现代类型注解语法
from collections.abc import Callable
from typing import Any, Literal, TypedDict

# 基础类型、联合类型 |、可选类型 | None
def format_user(name: str, age: int | None = None) -> str:
    return f"{name}（{age}岁）" if age is not None else name

# 容器类型直接用内置 list / dict / tuple / set
def summarize(scores: list[int]) -> dict[str, Any]:
    return {"count": len(scores), "max": max(scores)}

# Callable[[参数类型...], 返回类型]
def apply(value: int, fn: Callable[[int], int]) -> int:
    return fn(value)

# Literal 限定固定字面量取值；TypedDict 描述字典结构
Mode = Literal["fast", "safe"]

class UserDict(TypedDict):
    name: str
    role: Mode

user: UserDict = {"name": "小明", "role": "fast"}
print(format_user("小明"), format_user("小红", 20))
print(summarize([80, 95, 70]))
print(apply(5, lambda x: x * x))
print(user)
```

预期输出：

```text
小明 小红（20岁）
{'count': 3, 'max': 95}
25
{'name': '小明', 'role': 'fast'}
```

## 泛型与 `Protocol`（静态鸭子类型）

- **泛型（Generic）**：让容器或函数保持输入与输出类型一致。`TypeVar` 兼容 3.10+（Python 3.12+ 还可简写为 `def first[T](items: list[T]) -> T:` 和 `class Box[T]:`）。
- **`Protocol`**：定义“只要有这些方法就算合规”，无需显式继承（结构化子类型）。

```python live_py title=泛型与Protocol示例
from typing import Generic, Protocol, TypeVar

T = TypeVar("T")

class Box(Generic[T]):
    def __init__(self, item: T) -> None:
        self.item = item

    def get(self) -> T:
        return self.item

class Speaker(Protocol):
    def speak(self) -> str: ...

class Robot:                        # 没有继承 Speaker，但有同名方法
    def speak(self) -> str:
        return "哔啵~"

def greet(obj: Speaker) -> str:
    return obj.speak()

num_box = Box(42)
print("Box:", num_box.get())
print("Protocol:", greet(Robot()))
```

预期输出：

```text
Box: 42
Protocol: 哔啵~
```

## `@dataclass`：告别手写数据类样板

平时写一个只装数据的类，总要重复写 `__init__`、`__repr__`、`__eq__`。加一个 **`@dataclass`** 装饰器，Python 会根据类型注解自动帮你生成：

```python live_py title=dataclass核心用法
from dataclasses import dataclass, field

@dataclass
class Order:
    order_id: str
    amount: float
    tags: list[str] = field(default_factory=list)   # 可变默认值必用 default_factory

    def __post_init__(self) -> None:
        if self.amount < 0:
            raise ValueError("订单金额不能为负数")

@dataclass(frozen=True, slots=True)                 # 不可变 + 省内存
class Point:
    x: int
    y: int

o1 = Order("A001", 99.5)
o2 = Order("A002", 50.0)
o1.tags.append("加急")
print(o1)
print("o2.tags 不受影响:", o2.tags)

p = Point(3, 4)
print(p, "相等:", p == Point(3, 4))
```

预期输出：

```text
Order(order_id='A001', amount=99.5, tags=['加急'])
o2.tags 不受影响: []
Point(x=3, y=4) 相等: True
```

记住三个高频参数与陷阱：

- **禁止直接写 `tags: list[str] = []`**：`@dataclass` 会直接抛 `ValueError: mutable default <class 'list'> for field tags is not allowed`，必须改用 `field(default_factory=list)`；
- **`frozen=True`**：创建后禁止修改属性（尝试修改报 `FrozenInstanceError`），同时自动变为可哈希（字段值也都可哈希时），能当字典键或放进集合；
- **`slots=True`**（Python 3.10+）：省内存、防拼错属性名。

## 枚举 `Enum` 与 `match...case` 模式匹配

用魔法字符串（比如 `"paid"`、`"paied"`）极易拼错。用 **`Enum`** / **`StrEnum`**（3.11+）集中管理状态，再配合 Python 3.10+ 的 **`match...case`** 做分支和结构解包，读起来像伪代码一样清晰：

```python live_py title=Enum与match_case模式匹配
from enum import Enum

class OrderStatus(Enum):
    PENDING = "pending"
    PAID = "paid"
    CANCELLED = "cancelled"

def describe_status(status: OrderStatus) -> str:
    match status:
        case OrderStatus.PENDING:
            return "待支付"
        case OrderStatus.PAID:
            return "已支付，准备发货"
        case OrderStatus.CANCELLED:
            return "已取消"

def handle_event(event: dict[str, object]) -> str:
    match event:
        case {"type": "click", "pos": [x, y]} if x >= 0 and y >= 0:
            return f"点击坐标 ({x}, {y})"
        case {"type": "key", "code": code}:
            return f"按下按键 {code}"
        case _:
            return "未知事件"

print(describe_status(OrderStatus.PAID))
print(handle_event({"type": "click", "pos": [10, 20]}))
print(handle_event({"type": "key", "code": "Enter"}))
print(handle_event({"type": "other"}))
```

预期输出：

```text
已支付，准备发货
点击坐标 (10, 20)
按下按键 Enter
未知事件
```

> 提示：在 `match...case` 里写 `case _:` 作为兜底分支；带 `if` 条件的分支（如 `if x >= 0`）叫**守卫（guard）**，只有结构匹配且条件为真才命中。

## 静态类型检查工具（本地命令行）

注解写完后，想在**运行前**提前找出传参类型错误，可以装 `mypy` 或 `pyright` 做静态检查（需第三方工具，不在浏览器运行）：

```bash
python -m pip install mypy
mypy app.py
```

## 常见坑速查

| 现象 / 报错 | 原因 | 解法 |
| --- | --- | --- |
| 以为 `def f(x: int):` 会自动拦截字符串 | 类型注解运行时不强制校验 | 需运行时校验就手动判断，或用 Pydantic |
| `ValueError: mutable default ... is not allowed` | `@dataclass` 字段写了 `= []` / `= {}` | 改为 `field(default_factory=list)` |
| `FrozenInstanceError: cannot assign to field` | 修改了 `frozen=True` 的数据类实例 | 使用 `dataclasses.replace(obj, x=10)` 生成新实例 |
| `TypeError: unsupported operand type(s) for \|` | Python 版本低于 3.10 不支持 `int \| str` | 升级到 3.10+，或在文件首行加 `from __future__ import annotations` |
| `case STATUS:` 意外匹配了所有值 | 在 `match` 中裸名字会被当成“捕获变量”赋值 | 匹配常量必须带点号（如 `OrderStatus.PAID`） |

## 本节小结

- Python 3.10+ 用 `int | None`、`list[str]` 等内置语法写类型注解，运行时默认不强制校验；
- 泛型（`TypeVar`/`Generic` 或 3.12 的 `class Box[T]:`）与 `Protocol` 让接口契约更清晰；
- `@dataclass` 自动生成 `__init__`/`__repr__`/`__eq__`，可变默认值务必用 `field(default_factory=...)`；
- `Enum` 消除魔法字符串，配合 `match...case` 实现结构解包与守卫判断。
