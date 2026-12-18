# 10.2 上下文管理器与 with

第 7 章读写文件时，我们一直写 `with open(...) as f:`。除了文件，数据库连接、网络锁、临时目录、计时器等资源都有同一个共性：**用之前要获取，用完后无论是否出错都必须释放。**

如果每次都靠手写 `try...finally`，不仅啰嗦，还很容易漏掉清理逻辑。**上下文管理器（context manager）**配合 **`with`** 语句，能把“准备 → 使用 → 清理”变成可靠的一体结构。

## `with` 到底做了什么？

只要一个对象实现了**上下文管理协议**——`__enter__` 和 `__exit__` 两个魔法方法，就能交给 `with` 管理：

```mermaid
flowchart TD
    A["进入 with 语句<br/>调用 mgr.__enter__()"] --> B["将返回值赋给 as 变量<br/>执行 with 代码块"]
    B --> C{"代码块是否抛出异常？"}
    C -->|否| D["调用 mgr.__exit__(None, None, None)"]
    C -->|是| E["调用 mgr.__exit__(exc_type, exc_val, exc_tb)"]
    E --> F{"__exit__ 返回 True？"}
    F -->|是| G["吞掉异常，继续执行 with 后续代码"]
    F -->|否 / None| H["异常继续向外传播"]
    D --> I["继续执行 with 后续代码"]
```

## 写法一：用类实现 `__enter__` 与 `__exit__`

下面是一个自定义计时器，即使代码块里出错，也能确保在退出时打印耗时：

```python live_py title=自定义计时器上下文管理器
import time

class Timer:
    def __init__(self, label):
        self.label = label

    def __enter__(self):
        self.start = time.perf_counter()
        print(f"[{self.label}] 开始")
        return self                  # 绑定到 as 后面的变量

    def __exit__(self, exc_type, exc_val, exc_tb):
        elapsed = (time.perf_counter() - self.start) * 1000
        status = "异常退出" if exc_type else "正常完成"
        print(f"[{self.label}] {status}，耗时 {elapsed:.2f} ms")
        return False                 # False / None：不吞掉异常

with Timer("求和") as t:
    total = sum(range(10000))
    print("结果:", total)
```

预期输出（耗时随设备变化）：

```text
[求和] 开始
结果: 49995000
[求和] 正常完成，耗时 0.35 ms
```

关于 `__exit__` 返回值的铁律：

- 返回 `False` 或不写 `return`（默认 `None`）：异常正常向外抛出，**这是绝大多数情况应该做的**；
- 返回 `True`：**吞掉异常**，让程序假装没事继续跑——除非你明确就是要抑制某种预期异常，否则不要返回 `True`，否则会把真正的 bug 藏起来。

## 写法二：`@contextlib.contextmanager`（推荐）

绝大多数场景没必要专门定义一个类。用标准库 `contextlib` 的 **`@contextmanager`** 装饰一个生成器函数，`yield` 之前是 `__enter__`，`yield` 之后是 `__exit__`：

```python live_py title=contextmanager简化写法
from contextlib import contextmanager

@contextmanager
def open_mock_conn(name):
    print(f"打开连接: {name}")
    conn = {"name": name, "alive": True}
    try:
        yield conn                   # yield 出来的值绑定到 as 变量
    finally:
        conn["alive"] = False        # 无论是否报错都会执行清理
        print(f"关闭连接: {name}")

with open_mock_conn("orders_db") as conn:
    print("查询中，连接可用:", conn["alive"])

print("退出 with 后，连接可用:", conn["alive"])
```

预期输出：

```text
打开连接: orders_db
查询中，连接可用: True
关闭连接: orders_db
退出 with 后，连接可用: False
```

**头号大坑：一定要把 `yield` 放进 `try...finally`！**
如果 `with` 代码块内部抛出异常，异常会被重新注入 `yield` 所在位置。不写 `try...finally` 的话，`yield` 后面的清理代码会直接跳过，导致资源泄漏。

## 高级组合：多资源、`suppress` 与 `ExitStack`

### 1. 同时管理多个上下文

Python 3.10+ 支持直接给多个 `with` 项加圆括号换行：

```python
with (
    open("input.txt", "r", encoding="utf-8") as fin,
    open("output.txt", "w", encoding="utf-8") as fout,
):
    fout.write(fin.read())
```

### 2. `contextlib.suppress`：优雅忽略指定异常

比写空荡荡的 `try: ... except KeyError: pass` 意图更清晰：

```python live_py title=suppress忽略指定异常
from contextlib import suppress

data = {"name": "小明"}
with suppress(KeyError):
    del data["not_exists"]

print("程序正常继续:", data)
```

预期输出：

```text
程序正常继续: {'name': '小明'}
```

### 3. `contextlib.ExitStack`：动态管理不定数量资源

当你需要同时打开的上下文数量在**运行期才知道**（比如一个文件列表）时，用 `ExitStack`：

```python live_py title=ExitStack动态管理上下文
from contextlib import ExitStack, contextmanager

@contextmanager
def resource(name):
    print(f"+ 获取 {name}")
    try:
        yield name
    finally:
        print(f"- 释放 {name}")

names = ["A", "B", "C"]
with ExitStack() as stack:
    acquired = [stack.enter_context(resource(n)) for n in names]
    print("使用资源:", acquired)
```

预期输出（注意按**后进先出 LIFO** 顺序释放）：

```text
+ 获取 A
+ 获取 B
+ 获取 C
使用资源: ['A', 'B', 'C']
- 释放 C
- 释放 B
- 释放 A
```

## 实战：内存版事务回滚管理器

模拟数据库事务的核心语义：**代码块全部成功则保留修改；中途抛异常则自动恢复到进入前的快照**。

```python live_py title=事务回滚上下文管理器
from contextlib import contextmanager

@contextmanager
def transaction(store):
    backup = store.copy()            # 进入前保存快照
    try:
        yield store
    except Exception:
        store.clear()
        store.update(backup)         # 出错则回滚到旧状态
        print("检测到异常，已回滚")
        raise                        # 回滚完继续把异常抛给调用方

account = {"小明": 100, "小红": 50}

try:
    with transaction(account) as db:
        db["小明"] -= 80
        raise ValueError("网络中断，转账未完成")
except ValueError as e:
    print("外层捕获:", e)

print("回滚后的余额:", account)
```

预期输出：

```text
检测到异常，已回滚
外层捕获: 网络中断，转账未完成
回滚后的余额: {'小明': 100, '小红': 50}
```

## 异步预告：`async with`

如果在 `asyncio` 异步代码中管理数据库连接或 HTTP 会话，需要用到异步版上下文管理器 **`async with`**（对应 `__aenter__` / `__aexit__` 和 `@contextlib.asynccontextmanager`）。完整用法见 [11.4 asyncio 进阶与异步生态](../11-并发与异步编程/04-asyncio进阶与异步生态.md)。

## 常见坑速查

| 现象 / 报错 | 原因 | 解法 |
| --- | --- | --- |
| `@contextmanager` 抛异常后没执行清理 | `yield` 没包在 `try...finally` 里 | 清理语句一律写进 `finally:` |
| `RuntimeError: generator didn't yield` | `@contextmanager` 函数没走到 `yield` | 检查函数分支，确保正常路径会 `yield` 一次 |
| `RuntimeError: generator didn't stop` | `@contextmanager` 函数 `yield` 了不止一次 | 只能 `yield` 一次；需要多次产出请写普通生成器 |
| 报错被悄悄吞掉找不到原因 | `__exit__` 误返回了 `True` | 正常情况返回 `False` 或 `None` |
| `with` 里变量在外面还能访问 | `with` 不会创建新作用域（和 `if`/`for` 一样） | 避免在 `with` 外继续操作已关闭的资源对象 |

## 本节小结

- `with` 背后是 `__enter__` + `__exit__` 协议，保证退出时自动释放资源；
- `__exit__` 返回 `False`/`None` 让异常正常传播，返回 `True` 会吞掉异常；
- 日常优先用 `@contextlib.contextmanager`，**务必把 `yield` 放进 `try...finally`**；
- 动态数量资源用 `contextlib.ExitStack`，按后进先出顺序清理；
- 明确忽略预期异常时用 `contextlib.suppress(...)`。
