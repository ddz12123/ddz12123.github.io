# 3.2 while 循环

只要条件为 `True`，`while` 就会不断重复执行缩进的代码块；条件变成 `False` 时停止。

## 基本结构与三要素

```python live_py title=while基本结构
count = 1                  # 要素 1：初始值

while count <= 5:          # 要素 2：循环条件
    print(f"第 {count} 次问好")
    count += 1             # 要素 3：让条件趋向结束的变化

print("循环结束")
```

预期输出：

```text
第 1 次问好
第 2 次问好
第 3 次问好
第 4 次问好
第 5 次问好
循环结束
```

执行流程：判断 `count <= 5` → 成立就执行循环体 → 回到 `while` 再次判断 → 直到 `count` 变成 `6`，条件不成立，退出循环。

## 死循环与终止方法

忘了写第 3 要素，条件永远为真，程序就会无限运行。不要在网页里跑下面这段：

```python
count = 1
while count <= 5:
    print("停不下来啦！")
    # 忘了写 count += 1，count 永远是 1
```

在终端里遇到死循环，按 **`Ctrl + C`** 强制停止。

## break：立刻退出整个循环

```python live_py title=break退出循环
n = 1
while n <= 10:
    if n == 5:
        print("找到 5，提前结束")
        break
    print(n)
    n += 1
```

预期输出：

```text
1
2
3
4
找到 5，提前结束
```

常见本地用法：`while True` + `break`，适合“不知道循环几次，等用户输入 `q` 再停”的场景：

```python
while True:
    word = input("输入内容（输入 q 退出）：")
    if word == "q":
        print("再见！")
        break
    print(f"你输入了：{word}")
```

终端运行效果：

```text
输入内容（输入 q 退出）：hello
你输入了：hello
输入内容（输入 q 退出）：q
再见！
```

## continue：跳过本轮，进入下一轮

```python live_py title=continue跳过本轮
num = 0
while num < 6:
    num += 1              # 必须写在 continue 前面！
    if num % 2 == 1:
        continue          # 跳过下面的 print，直接开始下一轮
    print(num)
```

预期输出：

```text
2
4
6
```

**常见坑**：把 `num += 1` 写在 `continue` 后面，一旦触发 `continue`，`num` 就永远不变，变成死循环。

## 综合示例：1 加到 100

```python live_py title=累加1到100
total = 0
num = 1

while num <= 100:
    total += num
    num += 1

print(f"1 加到 100 = {total}")
```

预期输出：

```text
1 加到 100 = 5050
```

## 本节小结

- 写 `while` 前先确认三要素：初始值、循环条件、变化语句
- 死循环在终端按 `Ctrl + C` 终止
- `break` 结束整个循环；`continue` 跳过本轮剩余代码，直接进入下一轮
- 用 `continue` 时，计数器更新一定要放在 `continue` 前面
