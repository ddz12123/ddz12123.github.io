# 3.3 for 循环

`for` 循环用来按顺序取出序列（字符串、`range()`、列表等）里的每一个元素，逐个处理。

## 基本结构：遍历字符串

写法：`for 变量 in 序列:`。每轮自动取下一个元素赋给变量，不用自己 `+= 1`。

```python live_py slim
for ch in "Python":
    print(ch)
```

预期输出：

```text
P
y
t
h
o
n
```

## range()：生成数字序列

想循环固定次数，最常用 `range()`。它和切片一样，规则是**含头不含尾**：

- `range(结束)`：从 `0` 开始
- `range(开始, 结束)`：不包含“结束”
- `range(开始, 结束, 步长)`：步长为负数时倒着数

```python live_py title=range三种用法
print(list(range(5)))           # 0 到 4
print(list(range(1, 6)))        # 1 到 5
print(list(range(1, 10, 2)))    # 1、3、5、7、9
print(list(range(5, 0, -1)))    # 5、4、3、2、1

for i in range(3):
    print(f"第 {i + 1} 次")
```

预期输出：

```text
[0, 1, 2, 3, 4]
[1, 2, 3, 4, 5]
[1, 3, 5, 7, 9]
[5, 4, 3, 2, 1]
第 1 次
第 2 次
第 3 次
```

> 易踩坑：想循环到 `n`（含 `n`），要写 `range(1, n + 1)`；写成 `range(1, n)` 会少最后一轮且不报错。

## 常见例子

**1. 累加 1 到 100**：

```python live_py slim
total = 0
for i in range(1, 101):
    total += i
print(total)
```

预期输出：

```text
5050
```

**2. 嵌套循环打印九九乘法表**（外层每走 1 圈，内层走完一整圈）：

```python live_py title=九九乘法表
for i in range(1, 10):
    for j in range(1, i + 1):
        print(f"{j}×{i}={i * j}", end="\t")
    print()  # 内层结束换一行
```

预期输出：

```text
1×1=1	
1×2=2	2×2=4	
1×3=3	2×3=6	3×3=9	
1×4=4	2×4=8	3×4=12	4×4=16	
1×5=5	2×5=10	3×5=15	4×5=20	5×5=25	
1×6=6	2×6=12	3×6=18	4×6=24	5×6=30	6×6=36	
1×7=7	2×7=14	3×7=21	4×7=28	5×7=35	6×7=42	7×7=49	
1×8=8	2×8=16	3×8=24	4×8=32	5×8=40	6×8=48	7×8=56	8×8=64	
1×9=9	2×9=18	3×9=27	4×9=36	5×9=45	6×9=54	7×9=63	8×9=72	9×9=81	
```

## break 和 continue

用法与 `while` 完全相同：

```python live_py title=break与continue
print("--- break ---")
for i in range(1, 6):
    if i == 3:
        break        # 遇到 3 直接结束循环
    print(i)

print("--- continue ---")
for i in range(1, 6):
    if i == 3:
        continue     # 跳过 3，继续下一轮
    print(i)
```

预期输出：

```text
--- break ---
1
2
--- continue ---
1
2
4
5
```

## for 和 while 怎么选

| 场景 | 用哪个 | 例子 |
| --- | --- | --- |
| 已知循环次数 / 遍历序列 | `for`（更常用） | 遍历商品列表、跑 10 次 |
| 次数未知，靠条件或事件停止 | `while` | 密码输错就一直重试直到成功 |

## 本节小结

- `for x in 序列:` 依次取出每个元素，不用手动维护下标或计数器
- `range(开始, 结束, 步长)` 含头不含尾；要包含 `n` 写 `range(1, n + 1)`
- `break` 停掉整个循环，`continue` 跳过本轮
- 已知次数/遍历用 `for`，未知次数用 `while`
