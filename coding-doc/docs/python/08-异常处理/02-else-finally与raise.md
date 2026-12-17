# 8.2 else、finally 与 raise

上一节学了怎么**接住**异常。这一节补全两块拼图：

- `else` 和 `finally`：把“成功后的代码”和“收尾清理的代码”分开放；
- `raise`：反过来，由你自己**主动抛出**异常。

## 执行顺序：`try / except / else / finally`

一张图看清四块各自什么时候运行：

```mermaid
flowchart TD
    T["执行 try"] --> Q{"出错了吗？"}
    Q -->|没出错| E1["执行 else（可选）"]
    Q -->|出错了| E2["执行匹配的 except"]
    E1 --> F["执行 finally（可选，一定会跑）"]
    E2 --> F
```

- `else`：**只有 `try` 没出错**时才执行——好处是把 `try` 保持尽量短，只包住真正可能出错的那一两行；
- `finally`：**不管出没出错**都会执行（常用于关闭连接、释放临时资源）。

```python live_py title=else与finally示例
def parse_num(text):
    try:
        num = int(text)         # 只把可能出错的转换放进 try
    except ValueError:
        print("转换失败")
    else:
        print(f"转换成功: {num}")
    finally:
        print("本次处理结束")

parse_num("42")
print("---")
parse_num("abc")
```

预期输出：

```text
转换成功: 42
本次处理结束
---
转换失败
本次处理结束
```

## `raise`：主动抛出异常

`try...except` 是“**接住别人抛的错**”；`raise` 正好相反，是“**自己主动报错**”。

当函数收到明显不合法的参数时，与其带着错数据往下算，不如立刻用 `raise 异常类型("原因")` 停下，交给调用方决定怎么处理：

```python live_py title=raise主动抛出异常
def set_age(age):
    if age < 0 or age > 150:
        raise ValueError(f"年龄不合法：{age}")
    print(f"年龄设置为 {age}")

try:
    set_age(20)
    set_age(-5)
except ValueError as e:
    print("拦截到异常:", e)
```

预期输出：

```text
年龄设置为 20
拦截到异常: 年龄不合法：-5
```

> 下一章学面向对象后，你会经常在类的方法和 `@property` 校验里用到 `raise ValueError(...)`。

## 常见困惑：该用 `if` 判断，还是 `try...except`？

不要把所有逻辑都包进 `try...except`，按下面规则选最清爽：

| 情况 | 推荐写法 | 例子 |
| --- | --- | --- |
| 条件简单、一眼能提前判断 | `if` 判断 | `if b == 0:` 避免除零 |
| 只能“先试一下”才知道成不成 | `try...except` | `int(text)` 转换用户输入、打开文件 |
| 函数参数不合法，想让调用方知道 | `raise` | `if age < 0: raise ValueError(...)` |

## 高频实战套路：输错就重试

`while True` + `try...except` + `break` 是命令行读取合法数字的标准写法（含 `input()`，请在本地运行）：

```python
while True:
    try:
        age = int(input("请输入年龄："))
        break                   # 只有转换成功才会走到这一行，跳出循环
    except ValueError:
        print("输入无效，请输入整数！")

print(f"你的年龄是 {age}")
```

终端运行效果：

```text
请输入年龄：abc
输入无效，请输入整数！
请输入年龄：18
你的年龄是 18
```

## 本节小结

- `else` 在 `try` **没出错**时运行，用来让 `try` 代码块尽量短小；
- `finally` **无论出没出错**都会运行，适合做收尾清理；
- `raise 异常类型("说明")` 用于主动报错，提醒调用方传入了非法数据；
- 能简单预判的用 `if`，必须试着做的用 `try...except`；
- 命令行输入校验套路：`while True` + `try...except` + `break`。
