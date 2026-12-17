# 8.1 看懂报错与 try...except

写程序报错很正常，错误分两大类：

- **语法错（`SyntaxError`）**：括号没闭合、少了冒号等。代码还没跑起来就被拦下，必须改代码，`try...except` 接不住；
- **运行时异常**：代码语法没问题，但跑着跑着遇到意外（比如把 `"abc"` 转成整数、除以 `0`）。

本节只学两件事：**看懂报错信息**，以及用 **`try...except`** 接住异常让程序不崩溃。

## 先学会读报错信息（Traceback）

下面这段代码在输入 `"abc"` 时会崩：

```python
def get_age():
    text = input("请输入年龄：")
    return int(text)

age = get_age()
print(f"你 {age} 岁")
```

终端报错如下：

```text
Traceback (most recent call last):
  File "demo.py", line 5, in <module>
    age = get_age()
  File "demo.py", line 3, in get_age
    return int(text)
ValueError: invalid literal for int() with base 10: 'abc'
```

读报错只有一个口诀：**从最后一行往上看**。

1. **最后一行**：`ValueError` + 原因（`'abc'` 不能转成整数）→ **出了什么错**；
2. **往上找最近的代码行**：`demo.py` 第 3 行 `return int(text)` → **错在哪一行**；
3. **再往上**：第 5 行 `age = get_age()` → **是谁调用了它**。

## 常见异常类型速查

| 异常 | 常见原因 | 例子 |
| --- | --- | --- |
| `ValueError` | 类型对，但值不合法 | `int("abc")` |
| `TypeError` | 类型不支持该操作 | `"a" + 1` |
| `NameError` | 变量或函数名没定义（多半拼错） | `prnit("hi")` |
| `IndexError` | 列表/字符串下标越界 | `[1, 2][5]` |
| `KeyError` | 字典里没有这个键 | `{"a": 1}["b"]` |
| `ZeroDivisionError` | 除数是 `0` | `10 / 0` |
| `FileNotFoundError` | 打开不存在的文件 | `open("不存在.txt")` |

> `SyntaxError` 属于语法错，运行前就报错，**不能**用 `try...except` 捕获。

## `try...except` 基本写法

把可能出错的代码放进 `try`，把出错后的处理放进 `except`：

- **没出错**：跑完 `try`，直接跳过 `except`；
- **出错了**：在出错行立刻停住，跳进**类型匹配**的 `except`，处理完继续往下跑。

```python live_py title=try-except基本结构
text = "abc"  # 试试改成 "18" 再运行

try:
    age = int(text)
    print(f"明年你 {age + 1} 岁")
except ValueError:
    print("输入不是合法整数，请重新输入！")

print("程序没有崩溃，继续运行")
```

预期输出（`text = "abc"` 时）：

```text
输入不是合法整数，请重新输入！
程序没有崩溃，继续运行
```

注意：**`except` 后面的异常类型必须对得上**。如果里面报的是 `KeyError`，`except ValueError:` 接不住，程序还是会崩。

## 捕获多种异常

三种常用写法：

1. 写多个 `except` 分别处理不同错误；
2. 用元组 `except (ValueError, TypeError):` 合并处理；
3. 在**最后**写 `except Exception as e:` 兜底，并用 `e` 查看具体错误信息。

```python live_py title=捕获多种异常
def divide(a_text, b_text):
    try:
        a = int(a_text)
        b = int(b_text)
        print(f"结果: {a / b}")
    except ValueError:
        print("必须输入整数")
    except ZeroDivisionError:
        print("除数不能为 0")
    except Exception as e:
        print(f"其他意外错误: {e}")

divide("10", "2")
divide("abc", "2")
divide("10", "0")
```

预期输出：

```text
结果: 5.0
必须输入整数
除数不能为 0
```

写多个 `except` 时记住一条顺序原则：**具体的异常写前面，宽泛的 `Exception` 写最后**（否则前面的 `Exception` 会把所有异常先拦走）。

## 绝对别写的坏习惯

```python
try:
    do_something()
except:   # 错误：裸 except 会把拼写错误甚至 Ctrl+C 全吞掉
    pass
```

报错不是敌人，它是在帮你定位 bug。把所有异常悄悄吞掉，只会让问题更难排查。

## 本节小结

- 读 traceback：**最后一行看什么错，往上找哪一行**；
- `SyntaxError` 是语法错，`try...except` 接不住；
- `try` 放可能出错的代码，`except 具体异常` 接住并处理；
- 多个 `except` 按具体到宽泛排列，`except Exception as e` 仅作兜底；
- 永远不要写裸 `except: pass`。

下一节补齐 `else` / `finally` 和主动报错 `raise`。
