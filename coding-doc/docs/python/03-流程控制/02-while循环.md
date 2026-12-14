# 3.2 while 循环

`while` 在条件成立时重复执行缩进的代码块，条件不成立时退出循环。

## while 的基本结构

```python live_py title=while基本结构
count = 1

while count <= 5:
    print(f"第 {count} 次问好")
    count += 1        # 每次循环让 count 加 1

print("循环结束")
```

输出：

```
第 1 次问好
第 2 次问好
第 3 次问好
第 4 次问好
第 5 次问好
循环结束
```

执行过程：检查条件，成立则执行循环体；循环体执行完回到开头再次检查；`count` 变为 6 时条件不成立，退出循环。

循环三要素：

1. 初始状态：`count = 1`；
2. 循环条件：`count <= 5`；
3. 使条件趋向不成立的变化：`count += 1`。

## 死循环

缺少第三要素时条件永远成立，程序停不下来。不要直接运行以下代码（会无限打印）：

```python
count = 1
while count <= 5:
    print("停不下来啦！")
    # 忘了写 count += 1，count 永远是 1
```

程序停不下来时，在终端按 `Ctrl + C` 强制终止。

## break：立刻跳出循环

`break` 执行后整个循环马上结束：

```python
while True:                      # 条件永远为真，故意的死循环
    word = input("输入内容（输入 q 退出）：")
    if word == "q":
        print("再见！")
        break                    # 跳出循环
    print(f"你输入了：{word}")
```

`while True` + `break` 适合循环次数未知、由某个事件决定退出的场景。

## continue：跳过本轮，进入下一轮

```python live_py title=continue演示
num = 0
while num < 10:
    num += 1
    if num % 2 == 1:      # 奇数
        continue          # 跳过下面的 print，直接回到循环开头
    print(num)            # 只打印偶数：2 4 6 8 10
```

- `break`：结束整个循环；
- `continue`：跳过本轮剩余代码，直接进入下一轮。

## 综合例子：累加 1 到 100

```python live_py title=累加1到100
total = 0
num = 1

while num <= 100:
    total += num
    num += 1

print(f"1 加到 100 等于 {total}")    # 5050
```

## 本章小结

- `while 条件:` 条件成立就重复执行循环体；
- 写循环先想三要素：初始状态、循环条件、使条件趋向不成立的变化；
- 死循环用 `Ctrl + C` 终止；
- `break` 跳出整个循环，`continue` 跳过本轮。
