# 3.1 数组与切片

> 一句话：学会用数组和切片存放一组同类型的数据，日常开发几乎只用切片。

## 知识点 1：数组——长度固定的值类型

- 写法 `[长度]元素类型`，长度是类型的一部分：`[3]int` 和 `[4]int` 是两种不同的类型
- 没赋值的元素是零值；`[...]` 让编译器自己数长度
- 数组是**值类型**：赋值、传参都会复制整个数组

```go
package main

import "fmt"

func main() {
	var a [3]int               // 三个 0
	b := [3]int{1, 2, 3}       // 字面量
	c := [...]string{"x", "y"} // 长度由编译器数出来：2
	a[0] = 10

	d := b // 复制了一份
	d[0] = 100

	fmt.Println(a, len(a))
	fmt.Println(b, d)
	fmt.Printf("%v %T\n", c, c)
}
```

运行结果：

```text
[10 0 0] 3
[1 2 3] [100 2 3]
[x y] [2]string
```

## 知识点 2：创建切片

切片是长度可变的序列，`[]` 里不写长度。三种常用创建方式：

- 字面量：`[]int{1, 2, 3}`
- `make([]T, 长度)`：元素全是零值
- `make([]T, 长度, 容量)`：预留空间，后面追加更省事

```go
package main

import "fmt"

func main() {
	a := []int{1, 2, 3}
	b := make([]int, 3)     // [0 0 0]
	c := make([]int, 0, 10) // 空，但预留了 10 个位置

	fmt.Println(a, len(a), cap(a))
	fmt.Println(b, len(b), cap(b))
	fmt.Println(c, len(c), cap(c))
}
```

运行结果：

```text
[1 2 3] 3 3
[0 0 0] 3 3
[] 0 10
```

`len` 是现有元素个数，`cap`（容量）是不重新分配内存最多能装多少个。

## 知识点 3：读写与遍历

- 下标从 0 开始：`s[i]` 读，`s[i] = v` 写
- `for i, v := range s`：`i` 是下标，`v` 是元素的副本；不需要的用 `_` 忽略
- 切片的元素也可以是切片，得到二维结构

```go
package main

import "fmt"

func main() {
	s := []string{"Go", "Python", "Java"}
	s[1] = "Rust"

	for i, v := range s {
		fmt.Println(i, v)
	}
	for _, v := range s { // 只要元素
		fmt.Print(v, " ")
	}
	fmt.Println()

	grid := [][]int{
		{1, 2, 3},
		{4, 5, 6},
	}
	fmt.Println(grid[1][2], len(grid), len(grid[0]))
}
```

运行结果：

```text
0 Go
1 Rust
2 Java
Go Rust Java 
6 2 3
```

## 知识点 4：append 追加与扩容

- `s = append(s, x)`：追加一个或多个元素；追加另一个切片要加 `...`
- 容量不够时，Go 会换一块更大的新数组（容量大致翻倍），并把旧数据搬过去
- `append` 返回新切片，**必须赋回去**

```go
package main

import "fmt"

func main() {
	var s []int // nil 切片也能直接 append
	s = append(s, 1)
	s = append(s, 2, 3)
	s = append(s, []int{4, 5}...)
	fmt.Println(s)

	// 观察扩容：容量不够时翻倍（具体倍数随 Go 版本可能略有不同）
	var t []int
	last := -1
	for i := 0; i < 20; i++ {
		t = append(t, i)
		if cap(t) != last {
			last = cap(t)
			fmt.Println("len", len(t), "cap", cap(t))
		}
	}
}
```

运行结果：

```text
[1 2 3 4 5]
len 1 cap 4
len 5 cap 8
len 9 cap 16
len 17 cap 32
```

## 知识点 5：切片表达式 s[a:b]

- 左闭右开：包含下标 `a`，不含 `b`；结果长度是 `b-a`
- 省略 `a` 表示从头，省略 `b` 表示到尾
- 切出来的新切片和原切片**共用同一块底层数组**

```go
package main

import "fmt"

func main() {
	s := []int{0, 1, 2, 3, 4, 5}

	fmt.Println(s[1:4]) // 下标 1、2、3
	fmt.Println(s[:2])  // 从头到下标 1
	fmt.Println(s[3:])  // 从下标 3 到尾
	fmt.Println(s[:])   // 全部

	sub := s[2:4]
	fmt.Println(len(sub), cap(sub)) // 容量一直算到底层数组末尾：6-2=4
}
```

运行结果：

```text
[1 2 3]
[0 1]
[3 4 5]
[0 1 2 3 4 5]
2 4
```

## 知识点 6：共享底层数组的坑与 copy

切片本身只是“指针 + len + cap”三个字段。赋值、传参、切一段，复制的都只是这三个字段，数据仍是同一份：

```go
package main

import "fmt"

func main() {
	a := []int{1, 2, 3}
	b := a // 共享同一份数据
	b[0] = 100
	fmt.Println(a) // a 也变了

	s := []int{1, 2, 3, 4, 5}
	sub := s[:2]
	sub = append(sub, 99) // sub 还有容量，直接写进共享的数组，覆盖了 s[2]
	fmt.Println(s, sub)
}
```

运行结果：

```text
[100 2 3]
[1 2 99 4 5] [1 2 99]
```

要独立副本，用 `copy(目标, 来源)`（目标要先开好空间），或 `slices.Clone`（Go 1.21+）：

```go
package main

import (
	"fmt"
	"slices"
)

func main() {
	a := []int{1, 2, 3}

	b := make([]int, len(a))
	copy(b, a)
	c := slices.Clone(a)

	b[0], c[1] = 100, 200
	fmt.Println(a, b, c) // a 不受影响
}
```

运行结果：

```text
[1 2 3] [100 2 3] [1 200 3]
```

## 知识点 7：删除与插入元素

Go 没有内置的删除函数，用 `slices.Delete(s, 起, 止)` 删除 `s[起:止]`（Go 1.21+），结果要赋回去：

```go
package main

import (
	"fmt"
	"slices"
)

func main() {
	s := []int{10, 20, 30, 40, 50}

	s = slices.Delete(s, 1, 2) // 删除下标 1 的元素
	fmt.Println(s)

	s = slices.Insert(s, 1, 25) // 在下标 1 处插入 25
	fmt.Println(s)

	// 传统写法：把后半段接到前半段后面
	i := 2
	s = append(s[:i], s[i+1:]...) // 删除下标 2
	fmt.Println(s)
}
```

运行结果：

```text
[10 30 40 50]
[10 25 30 40 50]
[10 25 40 50]
```

:::note
删除、插入都是在原数组上就地搬动元素，旧的切片变量内容已经不可靠，所以一定写成 `s = ...`。
:::

## 知识点 8：nil 切片与空切片

- `var s []int` 是 nil 切片；`[]int{}` 和 `make([]int, 0)` 是空切片
- 两者 `len` 都是 0，打印都是 `[]`，都能 `append`、都能 `range`
- 判断“有没有元素”用 `len(s) == 0`，不要用 `s == nil`

```go
package main

import "fmt"

func main() {
	var a []int
	b := []int{}

	fmt.Println(a == nil, b == nil)
	fmt.Println(len(a), len(b), a, b)

	a = append(a, 1)
	fmt.Println(a)
}
```

运行结果：

```text
true false
0 0 [] []
[1]
```

## 知识点 9：slices 包常用函数

`slices` 包（Go 1.21+）自带排序、查找等常用操作，不用自己写循环：

| 函数 | 作用 |
|------|------|
| `slices.Sort(s)` | 从小到大排序（就地修改） |
| `slices.Contains(s, x)` | 是否包含 |
| `slices.Index(s, x)` | 第一次出现的下标，没有返回 -1 |
| `slices.Reverse(s)` | 就地反转 |
| `slices.Max(s)` / `slices.Min(s)` | 最大 / 最小值 |
| `slices.Equal(a, b)` | 两个切片内容是否相同 |
| `slices.BinarySearch(s, x)` | 在**已排序**的切片中二分查找 |

```go
package main

import (
	"fmt"
	"slices"
)

func main() {
	s := []int{30, 10, 50, 20, 40}

	slices.Sort(s)
	fmt.Println(s)
	fmt.Println(slices.Contains(s, 20), slices.Index(s, 40))
	fmt.Println(slices.Max(s), slices.Min(s))

	slices.Reverse(s)
	fmt.Println(s)
	fmt.Println(slices.Equal(s, []int{50, 40, 30, 20, 10}))

	s2 := []int{1, 3, 5, 7}
	pos, found := slices.BinarySearch(s2, 5)
	fmt.Println(pos, found)
}
```

运行结果：

```text
[10 20 30 40 50]
true 3
50 10
[50 40 30 20 10]
true
2 true
```

## 常见错误

**1. append 的结果没有接收**

```go
package main

func main() {
	s := []int{1, 2, 3}
	append(s, 4)
}
```

报错：

```text
# command-line-arguments
./main.go:5:2: append(s, 4) (value of type []int) is not used
```

✅ 写成 `s = append(s, 4)`。

**2. 下标越界：编译能过，运行时崩溃**

```go
package main

import "fmt"

func main() {
	s := []int{1, 2, 3}
	i := 5
	fmt.Println(s[i])
}
```

报错：

```text
panic: runtime error: index out of range [5] with length 3
```

✅ 访问前先判断 `i < len(s)`。

**3. 把不同长度的数组当成同一种类型**

```go
package main

import "fmt"

func main() {
	var a [3]int
	var b [4]int
	a = b
	fmt.Println(a)
}
```

报错：

```text
# command-line-arguments
./main.go:8:6: cannot use b (variable of type [4]int) as [3]int value in assignment
```

✅ 数组长度属于类型，要么保证长度一致，要么直接改用切片。

## 小结

- 数组定长、值类型（赋值会复制），长度是类型的一部分；实战中基本用切片
- 切片创建：字面量、`make([]T, len)`、`make([]T, len, cap)`；`len` 是元素数，`cap` 是容量
- `append` 的结果必须赋回；容量不够时会换新数组
- `s[a:b]` 左闭右开；切片赋值、传参、切段都共享底层数组，要独立副本用 `copy` / `slices.Clone`
- 删除用 `slices.Delete`，插入用 `slices.Insert`，结果都要赋回
- 判空用 `len(s) == 0`；排序、查找、最值交给 `slices` 包

## 练习

1. 创建切片 `[]int{5, 2, 8, 1}`，排序后追加 `9`，打印结果。
2. 写一个函数 `sum(nums []int) int`，返回所有元素之和。
3. 从 `[]int{1, 2, 3, 4, 5}` 中取出下标为偶数（0、2、4）的元素，得到新切片 `[1 3 5]`，原切片保持不变。

<details>
<summary>参考答案</summary>

```go
package main

import (
	"fmt"
	"slices"
)

func sum(nums []int) int {
	total := 0
	for _, n := range nums {
		total += n
	}
	return total
}

func main() {
	// 1
	s := []int{5, 2, 8, 1}
	slices.Sort(s)
	s = append(s, 9)
	fmt.Println(s)

	// 2
	fmt.Println(sum([]int{1, 2, 3, 4}))

	// 3
	orig := []int{1, 2, 3, 4, 5}
	odd := []int{}
	for i, v := range orig {
		if i%2 == 0 {
			odd = append(odd, v)
		}
	}
	fmt.Println(orig, odd)
}
```

</details>
