# 12.3 单元测试 pytest

> 本节涉及第三方测试框架 `pytest`，请复制到本地项目运行。

每次改完代码都要手动运行一遍、肉眼盯着 `print` 输出对不对？代码量超过几百行后，改 A 坏 B 是家常便饭。**单元测试**让你用一条命令自动验证所有核心函数，改代码再也不用提心吊胆。

Python 生态里最流行的测试框架是 **`pytest`**：不用继承 `unittest.TestCase`，直接用最朴素的 **`assert`** 断言就能写完测试。

## 安装与发现规则

```bash
python -m pip install pytest
# 如果用 uv 管理项目（见 6.6）：
uv add --dev pytest
```

`pytest` 会自动发现并运行符合命名规则的文件和函数：

- 测试文件名：`test_*.py` 或 `*_test.py`；
- 测试函数名：`def test_*():`；
- 断言失败时，`pytest` 会自动展开左右两边的值，报错信息非常直白。

## 推荐项目目录结构

```text
my_app/
├── src/
│   └── calc.py
└── tests/
    └── test_calc.py
```

## 第一个测试与三大高频特性

假设被测模块 `src/calc.py` 内容如下：

```python
from pathlib import Path

def divide(a: float, b: float) -> float:
    if b == 0:
        raise ValueError("除数不能为 0")
    return a / b

def save_greeting(path: Path, name: str) -> None:
    path.write_text(f"你好，{name}！", encoding="utf-8")
```

对应的测试文件 `tests/test_calc.py` 一次演示 **`assert`、异常断言 `pytest.raises`、参数化 `@pytest.mark.parametrize` 和 `fixture`（含 `tmp_path` 与 `yield` 清理）**：

```python
import pytest
from calc import divide, save_greeting

# 1. 最基础的 assert 断言
def test_divide_basic():
    assert divide(10, 2) == 5.0

# 2. 断言必须抛出指定异常（match 用正则校验错误提示）
def test_divide_by_zero():
    with pytest.raises(ValueError, match="不能为 0"):
        divide(10, 0)

# 3. 参数化：用一份测试函数覆盖多组输入与期望结果
@pytest.mark.parametrize(
    ("a", "b", "expected"),
    [
        (6, 3, 2.0),
        (-9, 3, -3.0),
        (0, 5, 0.0),
    ],
)
def test_divide_cases(a, b, expected):
    assert divide(a, b) == expected

# 4. 自定义 fixture：提供测试数据，yield 后自动执行清理
@pytest.fixture
def sample_user():
    user = {"name": "小明", "active": True}
    yield user
    user.clear()

# tmp_path 是 pytest 内置 fixture，自动创建并在测完后清理临时目录
def test_save_greeting(tmp_path, sample_user):
    target = tmp_path / "hi.txt"
    save_greeting(target, sample_user["name"])
    assert target.read_text(encoding="utf-8") == "你好，小明！"
```

在项目根目录运行（若用 `src/` 布局，需确保包已安装或设 `PYTHONPATH=src`）：

```bash
PYTHONPATH=src pytest -v
```

Windows PowerShell 写法：

```powershell
$env:PYTHONPATH="src"; pytest -v
```

预期输出：

```text
tests/test_calc.py::test_divide_basic PASSED
tests/test_calc.py::test_divide_by_zero PASSED
tests/test_calc.py::test_divide_cases[6-3-2.0] PASSED
tests/test_calc.py::test_divide_cases[-9-3--3.0] PASSED
tests/test_calc.py::test_divide_cases[0-5-0.0] PASSED
tests/test_calc.py::test_save_greeting PASSED
============================== 6 passed in 0.03s ==============================
```

## 实用技巧：隔离外部依赖 & 测异步函数

### 1. 用内置 `monkeypatch` 临时改环境变量或替换函数

测试时不想真的发 HTTP 请求或污染全局环境变量，直接用内置 `monkeypatch`（测完自动还原）：

```python
import os

def test_env(monkeypatch):
    monkeypatch.setenv("APP_MODE", "test")
    assert os.getenv("APP_MODE") == "test"
```

### 2. 测试 `async def` 协程函数（衔接第 11 章）

安装 `pytest-asyncio` 后，给异步测试加上 `@pytest.mark.asyncio` 即可直接 `await`：

```bash
python -m pip install pytest-asyncio
```

```python
import asyncio
import pytest

async def async_add(a: int, b: int) -> int:
    await asyncio.sleep(0.01)
    return a + b

@pytest.mark.asyncio
async def test_async_add():
    assert await async_add(2, 3) == 5
```

## 常用命令行参数速查

| 命令 | 作用 |
| --- | --- |
| `pytest` | 运行所有发现的测试 |
| `pytest -v` | 显示每条测试的详细名称与结果 |
| `pytest -k divide` | 只运行名字里包含 `divide` 的测试 |
| `pytest -x` | 遇到第一个失败立刻停止 |
| `pytest -s` | 不捕获输出，允许显示测试里的 `print()` |
| `pytest --tb=short` | 缩短失败堆栈，一屏看清原因 |

## 本节小结

- `pytest` 用 `test_*.py` / `def test_*` 自动发现测试，直接写 `assert`；
- 测异常用 `with pytest.raises(异常类, match=...):`；
- 多组输入输出用 `@pytest.mark.parametrize`；
- 准备与清理测试资源用 `@pytest.fixture` + `yield`，读写临时文件用内置 `tmp_path`；
- 测异步协程加装 `pytest-asyncio` 并标记 `@pytest.mark.asyncio`。

## 第 12 章知识地图

| 小节 | 只记住一句话 |
| --- | --- |
| [12.1 现代标准库：pathlib 与正则表达式](01-现代标准库pathlib与正则.md) | 路径用 `Path` 和 `/` 拼接，正则加 `r"..."` 并分清 `search`/`findall`/`sub` |
| [12.2 日志模块 logging](02-日志模块logging.md) | 用 `getLogger(__name__)` 替代 `print`，配轮转文件处理器与 `logger.exception` |
| [12.3 单元测试 pytest](03-单元测试pytest.md) | `assert` + `raises` + `parametrize` + `fixture`/`tmp_path`，改代码更有底气 |

至此整套 Python 教程已从零基础一路覆盖到进阶特性、异步并发与工程化测试。接下来可以继续前往 [FastAPI 教程](../../fastapi/README.md) 或 [SQLAlchemy 教程](../../sqlalchemy/README.md) 把这些知识真正用到 Web 后端项目中。
