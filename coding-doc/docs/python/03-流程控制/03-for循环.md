# 3.3 for 循环

`for` 循环依次取出序列中的每个元素并处理。

## 基本结构

结构示意（占位词须换成真实变量名与序列才能运行）：

```text
for 变量 in 一堆东西:
    对变量做点什么
```

遍历字符串（每个字符依次赋给 `ch`）：

```python live_py slim
for ch in "Python":
    print(ch)
```

输出：

```
P
y
t
h
o
n
```

每一轮 `ch` 自动变成下一个字符，无需手动 `+= 1`。

## range()：生成一串数字

循环固定次数时配合 `range()` 使用：

```python live_py slim
# range(5) 生成 0, 1, 2, 3, 4（从 0 开始，不含 5）
for i in range(5):
    print(f"第 {i} 次")
```

`range()` 的三种参数组合：

```python
range(5)          # 0, 1, 2, 3, 4          （只给结束值）
range(1, 6)       # 1, 2, 3, 4, 5          （开始值, 结束值）含头不含尾
range(1, 10, 2)   # 1, 3, 5, 7, 9          （开始, 结束, 步长）
range(10, 0, -1)  # 10, 9, 8, ..., 1       （步长为负数就是倒着数）
```

`range(开始, 结束)` 含头不含尾，与字符串切片规则一致。想从 1 循环到 n（含 n），必须写 `range(1, n + 1)`；写成 `range(1, n)` 会少循环一次且不报错。累加 1 到 100 使用的 `range(1, 101)` 即此写法。

## 经典例子

**累加 1 到 100**：

```python live_py title=累加1到100
total = 0
for i in range(1, 101):
    total += i
print(total)    # 5050
```

**打印乘法表的一行**：

```python live_py slim
for i in range(1, 10):
    print(f"{i} × 5 = {i * 5}")
```

输出（只展示前 5 行；完整共 9 行，最后一行是 `9 × 5 = 45`）：

```
1 × 5 = 5
2 × 5 = 10
3 × 5 = 15
4 × 5 = 20
5 × 5 = 25
```

**九九乘法表**（嵌套循环，外层每转一圈，内层转完一整轮）：

```python live_py title=九九乘法表
for i in range(1, 10):
    for j in range(1, i + 1):
        print(f"{j}×{i}={i*j}", end="\t")   # \t 是制表符，用于对齐
    print()                                  # 空 print 换行
```

输出（前 3 行，`\t` 让每列对齐）：

```
1×1=1
1×2=2  2×2=4
1×3=3  2×3=6  3×3=9
```

## break 和 continue 同样适用

```python live_py title=break演示
for i in range(1, 10):
    if i == 5:
        break        # 遇到 5 就停，输出 1 2 3 4
    print(i)
```

`continue` 跳过本轮剩余代码，直接进入下一轮：

```python live_py title=continue演示
for i in range(1, 11):
    if i % 3 == 0:
        continue     # 3 的倍数不打印，直接进入下一轮
    print(i)
```

输出：1、2、4、5、7、8、10，每个一行（3、6、9 被 continue 跳过）。

## for 和 while 怎么选

| 场景 | 选择 |
|------|------|
| 已知循环次数 / 遍历一堆东西 | **for**（大多数情况） |
| 不知道循环几次，靠条件或事件决定何时停 | **while** |

例如遍历列表中每个商品用 for，用户输错密码一直重试用 while。

## 本章小结

- `for x in ...:` 挨个取出元素处理，是最常用的循环；
- `range(开始, 结束, 步长)` 生成数字序列，含头不含尾；
- 已知次数用 for，未知次数用 while。
