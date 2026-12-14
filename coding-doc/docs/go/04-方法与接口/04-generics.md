# 4.4 泛型入门

> 一句话：学会用类型参数写出可复用的泛型函数和泛型结构体，并知道什么时候不该用泛型。

## 知识点 1：泛型解决什么问题

没有泛型（Go 1.18+ 引入）时，同一段逻辑换个类型就要抄一遍；改用 `any` 也会丢失类型信息，无法直接用 `>` 比较：

```go
func maxInt(a, b int) int {
	if a > b {
		return a
	}
	return b
}

func maxFloat64(a, b float64) float64 {
	if a > b {
		return a
	}
	return b
}
```

用泛型把“类型”变成参数，逻辑只写一份（`cmp.Ordered` 为 Go 1.21+ 标准库约束）：

```go
package main

import (
	"cmp"
	"fmt"
)

func Max[T cmp.Ordered](a, b T) T {
	if a > b {
		return a
	}
	return b
}

func main() {
	fmt.Println(Max(3, 5))
	fmt.Println(Max(2.5, 1.8))
	fmt.Println(Max("apple", "banana"))
}
```

运行结果：

```text
5
2.5
banana
```

## 知识点 2：类型参数语法 `[T any]` 与类型推断

- 函数名后的 `[T any]` 声明了类型参数 `T` 及其约束 `any`（等价于 `interface{}`）；多个类型参数用逗号分隔，如 `[T any, U any]`。
- 调用泛型函数时，编译器通常能从实参**自动推断** `T` 的类型；也可以显式写 `First[int](...)`。
- 函数体内需要 `T` 的零值时，用 `var zero T` 声明即可。

```go
package main

import "fmt"

func First[T any](s []T) (T, bool) {
	if len(s) == 0 {
		var zero T
		return zero, false
	}
	return s[0], true
}

func main() {
	// 编译器自动推断 T 为 string
	s, ok := First([]string{"go", "rust"})
	fmt.Println(s, ok)

	// 也可以显式写出类型参数
	n, ok := First[int]([]int{})
	fmt.Println(n, ok)
}
```

运行结果：

```text
go true
0 false
```

## 知识点 3：常见约束：`any`、`comparable`、`cmp.Ordered`

约束规定了 `T` 允许哪些类型，决定函数体里能对 `T` 做什么操作：

- `any`：任意类型，只能存取和传递，不能用 `==` 或 `>`。
- `comparable`：内置约束，支持 `==` 和 `!=` 的类型（数值、字符串、布尔、指针等；切片、map、函数不行）。
- `cmp.Ordered`（Go 1.21+，`cmp` 包）：支持 `<`、`<=`、`>`、`>=` 的有序类型（所有整数、浮点数、字符串）。

```go
package main

import (
	"cmp"
	"fmt"
)

// any：只能存取或传递，不能用 == 或 >
func PrintValue[T any](v T) {
	fmt.Println("值:", v)
}

// comparable：可以用 == 和 !=
func Contains[T comparable](s []T, target T) bool {
	for _, v := range s {
		if v == target {
			return true
		}
	}
	return false
}

// cmp.Ordered（Go 1.21+）：可以用 < <= > >=
func MinOf[T cmp.Ordered](a, b T) T {
	if a < b {
		return a
	}
	return b
}

func main() {
	PrintValue([]int{1, 2})
	fmt.Println("Contains:", Contains([]string{"a", "b"}, "b"))
	fmt.Println("MinOf:", MinOf(10, 3), MinOf("b", "a"))
}
```

运行结果：

```text
值: [1 2]
Contains: true
MinOf: 3 a
```

## 知识点 4：自定义类型约束与 `~` 底层类型

当内置约束不够用（如需要 `+` 或 `*` 运算）时，可以定义接口用 `|` 列出允许的类型；在类型前加 `~`（如 `~int`）表示匹配该类型以及**底层类型是它**的所有自定义类型。

:::note
包含类型联合（如 `~int | ~float64`）的接口只能写在类型约束位置，不能用来声明普通变量（`var x Number` 会报 `cannot use type Number outside a type constraint: interface contains type constraints`）。
:::

```go
package main

import "fmt"

// ~int 表示 int 本身，以及底层类型是 int 的自定义类型
type Number interface {
	~int | ~int64 | ~float64
}

type Score int

func Double[T Number](x T) T {
	return x * 2
}

func main() {
	fmt.Println(Double(5))
	fmt.Println(Double(2.5))
	fmt.Println(Double(Score(45)))
}
```

运行结果：

```text
10
5
90
```

## 知识点 5：常用泛型函数：`Sum`、`Filter`、`Map`

日常写 Go 时，标准库 `slices`、`maps`、`cmp` 已用泛型实现好了常用工具（例如 `slices.Contains[S ~[]E, E comparable]`）；下面是三个常见的自定义泛型函数写法：

```go
package main

import (
	"fmt"
	"strconv"
)

type Number interface {
	~int | ~int64 | ~float64
}

func Sum[T Number](nums []T) T {
	var total T
	for _, n := range nums {
		total += n
	}
	return total
}

func Filter[T any](s []T, keep func(T) bool) []T {
	var out []T
	for _, v := range s {
		if keep(v) {
			out = append(out, v)
		}
	}
	return out
}

func Map[T any, U any](s []T, fn func(T) U) []U {
	out := make([]U, len(s))
	for i, v := range s {
		out[i] = fn(v)
	}
	return out
}

func main() {
	nums := []int{1, 2, 3, 4, 5}
	fmt.Println("Sum:", Sum(nums))
	evens := Filter(nums, func(n int) bool { return n%2 == 0 })
	fmt.Println("Filter:", evens)
	strs := Map(evens, func(n int) string { return strconv.Itoa(n) + "号" })
	fmt.Println("Map:", strs)
}
```

运行结果：

```text
Sum: 15
Filter: [2 4]
Map: [2号 4号]
```

## 知识点 6：泛型结构体：`Stack[T]`

结构体也可以带类型参数（常用于栈、队列、结果包装等容器）；定义方法时接收者也要带上 `[T]`。注意：**声明泛型类型变量时必须显式写明具体类型**（如 `var s Stack[string]`），不能靠推断省略。

```go
package main

import "fmt"

type Stack[T any] struct {
	items []T
}

func (s *Stack[T]) Push(item T) {
	s.items = append(s.items, item)
}

func (s *Stack[T]) Pop() (T, bool) {
	if len(s.items) == 0 {
		var zero T
		return zero, false
	}
	last := s.items[len(s.items)-1]
	s.items = s.items[:len(s.items)-1]
	return last, true
}

func main() {
	// 声明泛型类型变量时必须写明具体类型
	var s Stack[string]
	s.Push("a")
	s.Push("b")
	v, ok := s.Pop()
	fmt.Printf("%q %v\n", v, ok)
	v, ok = s.Pop()
	fmt.Printf("%q %v\n", v, ok)
	v, ok = s.Pop()
	fmt.Printf("%q %v\n", v, ok)
}
```

运行结果：

```text
"b" true
"a" true
"" false
```

## 知识点 7：什么时候不该用泛型

1. **具体类型就够用时**：如果业务里只有 `int`，直接写 `func Sum(nums []int) int`；等同一段逻辑复制给第二种类型时再抽成泛型。
2. **标准库已有现成函数时**：优先用 `slices`、`maps`、`cmp`，不要自己重复造轮子。
3. **行为能用普通接口表达时**：只需要调用方法（如 `io.Reader`、`fmt.Stringer`）直接收接口，代码更简单直白。

## 常见错误

**1. 约束写成 `any` 却使用 `>` 比较**

```go
// ❌ 错误：any 不保证支持 >
func Max[T any](a, b T) T {
	if a > b {
		return a
	}
	return b
}
```

编译报错：

```text
invalid operation: a > b (type parameter T cannot use operator >)
```

```go
// ✅ 正确：收紧约束为 cmp.Ordered（Go 1.21+）
func Max[T cmp.Ordered](a, b T) T {
	if a > b {
		return a
	}
	return b
}
```

**2. 传入类型不同的已声明变量**

```go
// ❌ 错误：变量不会被隐式转换
a := 3
b := 2.5
fmt.Println(Max(a, b))
```

编译报错：

```text
in call to Max, type float64 of b does not match inferred type int for T
```

提示：无类型常量 `Max(3, 2.5)` 能编译，因为 `3` 会被适配成 `float64`（输出 `float64 3`）。

```go
// ✅ 正确：显式统一类型
fmt.Println(Max(float64(a), b))
```

**3. 声明泛型结构体变量时漏写类型参数**

```go
// ❌ 错误
var s Stack
```

编译报错：

```text
cannot use generic type Stack[T any] without instantiation
```

```go
// ✅ 正确：写明具体类型
var s Stack[int]
```

**4. 把不可比较类型传给 `comparable` 约束**

```go
// ❌ 错误：切片不支持 ==
_ = Contains([][]int{{1}}, []int{1})
```

编译报错：

```text
[]int does not satisfy comparable
```

```go
// ✅ 正确：改用可比较类型，或传自定义相等判断函数
_ = Contains([]int{1, 2, 3}, 2)
```

## 小结

- 泛型把类型变成参数，用一份逻辑处理多种类型，避免重复抄函数。
- 语法为 `[T 约束]`；函数调用通常自动推断类型，变量声明 `Stack[string]` 必须显式指定。
- 常见约束：`any`、`comparable`、`cmp.Ordered`（Go 1.21+）；需要自定义集合时用接口联合（`~int | ~float64`）。
- 常用容器用泛型结构体表示，方法接收者要重复 `[T]`；日常优先直接用标准库 `slices`、`maps`、`cmp`。
- 不要为了泛型而泛型：具体类型够用、标准库已有、或普通接口能解决时，都不用自己写泛型。

## 练习

1. 写泛型函数 `IndexOf[T comparable](s []T, target T) int`，找到返回下标，找不到返回 `-1`。

<details>
<summary>参考答案</summary>

```go
package main

import "fmt"

func IndexOf[T comparable](s []T, target T) int {
	for i, v := range s {
		if v == target {
			return i
		}
	}
	return -1
}

func main() {
	fmt.Println(IndexOf([]string{"a", "b", "c"}, "b"))
	fmt.Println(IndexOf([]int{10, 20, 30}, 99))
}
```

输出：

```text
1
-1
```

</details>

2. 写泛型函数 `Keys[K comparable, V any](m map[K]V) []K`，返回 map 的所有键，并在 `main` 中排序后打印。

<details>
<summary>参考答案</summary>

```go
package main

import (
	"fmt"
	"slices"
)

func Keys[K comparable, V any](m map[K]V) []K {
	keys := make([]K, 0, len(m))
	for k := range m {
		keys = append(keys, k)
	}
	return keys
}

func main() {
	scores := map[string]int{"bob": 80, "alice": 95}
	ks := Keys(scores)
	slices.Sort(ks)
	fmt.Println(ks)
}
```

输出：`[alice bob]`

</details>

3. 定义泛型结构体 `Result[T any]`（含 `Value T` 和 `Err error` 字段），添加方法 `UnwrapOr(fallback T) T`：出错时返回默认值，否则返回 `Value`。

<details>
<summary>参考答案</summary>

```go
package main

import (
	"errors"
	"fmt"
)

type Result[T any] struct {
	Value T
	Err   error
}

func (r Result[T]) UnwrapOr(fallback T) T {
	if r.Err != nil {
		return fallback
	}
	return r.Value
}

func main() {
	ok := Result[int]{Value: 42}
	fail := Result[int]{Err: errors.New("not found")}
	fmt.Println(ok.UnwrapOr(0), fail.UnwrapOr(-1))
}
```

输出：`42 -1`

</details>
