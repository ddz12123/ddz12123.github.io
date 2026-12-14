# 2.5 函数

> 把一段逻辑封装成可复用的函数，掌握多返回值、可变参数、闭包、`defer` 以及 `init`/`main` 的执行时机。

## 函数定义与简写

格式为 `func 函数名(参数 类型) 返回值类型`。连续多个参数类型相同时可以合并简写（如 `a, b int`）；无参数时括号留空，无返回值时省略返回值类型。

```go
package main

import "fmt"

// 参数类型相同时可以合并简写：a, b int
func add(a, b int) int {
	return a + b
}

// 无返回值时省略返回值类型
func sayHello(name string) {
	fmt.Println("你好，", name)
}

// 无参数时括号留空
func sayHi() {
	fmt.Println("嗨")
}

func main() {
	fmt.Println(add(3, 5))
	sayHello("小明")
	sayHi()
}
```

运行结果：

```text
8
你好， 小明
嗨
```

## 多返回值与错误处理预告

函数可以返回多个值，返回值类型列表要用括号包起来。调用时必须全部接收，不需要的值用 `_`（空白标识符）忽略。

按 Go 惯例，可能失败的函数把 `error` 放在最后一个返回值：失败时返回“结果零值 + 错误”，成功时返回“结果 + `nil`”；调用方用 `if err != nil` 提前处理（详见 [4.3 错误处理](../04-方法与接口/03-error-handling.md)）。

```go
package main

import "fmt"

// 同时返回商和余数
func divide(a, b int) (int, int) {
	return a / b, a % b
}

// 可能失败的函数，按惯例把 error 放在最后一个返回值
func safeDivide(a, b float64) (float64, error) {
	if b == 0 {
		return 0, fmt.Errorf("除数不能为零")
	}
	return a / b, nil
}

func main() {
	q, r := divide(17, 5)
	fmt.Println("商:", q, "余数:", r)

	// 用 _ 忽略不需要的返回值
	onlyQ, _ := divide(17, 5)
	fmt.Println("只要商:", onlyQ)

	// 常见模板：value, err 与 if err != nil
	res, err := safeDivide(10, 0)
	if err != nil {
		fmt.Println("出错了:", err)
		return
	}
	fmt.Println("结果:", res)
}
```

运行结果：

```text
商: 3 余数: 2
只要商: 3
出错了: 除数不能为零
```

## 命名返回值与裸 `return`

返回值也可以起名，函数里直接给它们赋值，结尾只写一个 `return`（称为裸 `return`）就会自动返回这些变量的当前值。

```go
package main

import "fmt"

// 命名返回值 q、r，函数内可直接赋值
func divide(a, b int) (q, r int) {
	q = a / b
	r = a % b
	return // 裸 return，自动返回 q 和 r
}

func main() {
	q, r := divide(17, 5)
	fmt.Println(q, r)
}
```

运行结果：

```text
3 2
```

:::tip
裸 `return` 只适合极短的函数。函数较长或内层块用 `:=` 不小心声明了同名变量（遮蔽）时，很难一眼看出到底返回了什么，日常推荐显式写 `return q, r`。
:::

## 可变参数与切片展开

在最后一个参数的类型前加 `...`，函数就能接收任意个该类型的参数，在函数内它就是一个切片。想把已有切片传进去时，在切片名后加 `...` 展开。

```go
package main

import "fmt"

// nums 在函数内就是一个 []int 切片
func sum(nums ...int) int {
	total := 0
	for _, n := range nums {
		total += n
	}
	return total
}

func main() {
	fmt.Println(sum())           // 0 个参数也可以
	fmt.Println(sum(1, 2, 3, 4)) // 直接传多个参数

	s := []int{10, 20, 30}
	fmt.Println(sum(s...)) // 用 ... 展开已有切片传入
}
```

运行结果：

```text
0
10
60
```

## 函数作为一等公民

在 Go 里函数也是普通的值：可以赋给变量、当作参数传给其他函数，也可以作为返回值返回。

```go
package main

import "fmt"

func add(a, b int) int { return a + b }
func mul(a, b int) int { return a * b }

// 函数作为参数
func compute(a, b int, op func(int, int) int) int {
	return op(a, b)
}

// 函数作为返回值
func chooseOp(kind string) func(int, int) int {
	if kind == "mul" {
		return mul
	}
	return add
}

func main() {
	// 函数赋给变量
	fn := add
	fmt.Println(fn(2, 3))

	fmt.Println(compute(2, 3, mul))
	fmt.Println(chooseOp("mul")(4, 5))
}
```

运行结果：

```text
5
6
20
```

## 匿名函数

没有名字的函数叫匿名函数，常用于赋给局部变量、作为回调传参，或者定义完立刻加 `()` 调用（第五章并发编程里会大量用到）。

```go
package main

import "fmt"

func main() {
	// 赋给变量
	double := func(x int) int {
		return x * 2
	}
	fmt.Println(double(6))

	// 定义后直接加 () 调用
	result := func(a, b int) int {
		return a + b
	}(10, 20)
	fmt.Println(result)
}
```

运行结果：

```text
12
30
```

## 闭包

匿名函数引用了外部函数的局部变量，并把这份变量“记住”带走，就形成了**闭包**（closure）。每次调用外层函数都会生成一份独立的变量状态。

```go
package main

import "fmt"

// 每次调用 makeCounter，都会创建一个独立的 count 变量
func makeCounter() func() int {
	count := 0
	return func() int {
		count++
		return count
	}
}

func main() {
	c1 := makeCounter()
	c2 := makeCounter()

	fmt.Println(c1(), c1()) // c1 记住自己的 count
	fmt.Println(c2())       // c2 有另一份独立的 count
}
```

运行结果：

```text
1 2
1
```

## `defer`：延迟执行与求值时机

`defer` 把后面的函数调用登记起来，等到**当前函数返回前**再执行。常用于打开资源后紧跟一行释放（如 `defer f.Close()`），无论中途从哪条路径 `return` 都不会漏掉收尾。

先看规则 1：**多个 `defer` 后进先出**（像叠盘子，后登记的先执行）。

```go
package main

import "fmt"

func main() {
	defer fmt.Println("第 1 个 defer（最后执行）")
	defer fmt.Println("第 2 个 defer")
	defer fmt.Println("第 3 个 defer（最先执行）")
	fmt.Println("正文执行")
}
```

运行结果：

```text
正文执行
第 3 个 defer（最先执行）
第 2 个 defer
第 1 个 defer（最后执行）
```

再看规则 2：**`defer` 语句的参数在登记那一刻就立即求值定格**，不会等到函数返回时再取。如果想读取返回前的最新值，可以用匿名函数包裹起来。

```go
package main

import "fmt"

func main() {
	x := 1
	// 参数 x 在 defer 语句执行时就已求值定格为 1
	defer fmt.Println("直接传参:", x)

	// 匿名函数在返回前才执行，读取到的是 x 的最新值
	defer func() {
		fmt.Println("闭包读取:", x)
	}()

	x = 100
	fmt.Println("修改后的 x:", x)
}
```

运行结果：

```text
修改后的 x: 100
闭包读取: 100
直接传参: 1
```

:::warning
`os.Exit` 或 `log.Fatal` 会直接终止进程，不会执行任何已登记的 `defer`。
:::

## `init` 与 `main` 函数

这两个函数由 Go 运行时自动调用，**都不能带参数、不能有返回值，也不能手动调用**：

- `main`：仅在 `main` 包中生效，是程序的入口。
- `init`：用于包级初始化，在 `main` 之前自动执行；同一个文件里可以写多个 `init`，按出现顺序依次执行。

```go
package main

import "fmt"

func init() {
	fmt.Println("init 1 执行")
}

func init() {
	fmt.Println("init 2 执行")
}

func main() {
	fmt.Println("main 执行")
}
```

运行结果：

```text
init 1 执行
init 2 执行
main 执行
```

## 常见错误

1. **有返回值的函数漏写某条路径的 `return`**

```go
// ❌ 错误写法
func grade(score int) string {
	if score >= 60 {
		return "及格"
	}
}
```

编译报错：

```text
missing return
```

```go
// ✅ 正确写法：每条路径都有返回值
func grade(score int) string {
	if score >= 60 {
		return "及格"
	}
	return "不及格"
}
```

2. **多返回值只用一个变量接收**

```go
// ❌ 错误写法：divide 返回 2 个值
q := divide(17, 5)
```

编译报错：

```text
assignment mismatch: 1 variable but divide returns 2 values
```

```go
// ✅ 正确写法：全部接收，不要的用 _ 忽略
q, _ := divide(17, 5)
```

3. **同名函数想做重载**（Go 也不支持默认参数）

```go
// ❌ 错误写法
func add(a, b int) int { return a + b }
func add(a, b float64) float64 { return a + b }
```

编译报错：

```text
add redeclared in this block
	other declaration of add
```

```go
// ✅ 正确写法：换一个函数名
func addInt(a, b int) int { return a + b }
func addFloat(a, b float64) float64 { return a + b }
```

4. **内层块用 `:=` 意外遮蔽外层变量**（不报错，但外层值没变）

```go
// ❌ 错误写法
count := 0
if true {
	count := 10 // 新建了内层变量，遮蔽了外层 count
	count++
}
fmt.Println(count) // 输出 0，不是 11
```

```go
// ✅ 正确写法：修改外层变量用 =
count := 0
if true {
	count = 10
	count++
}
fmt.Println(count) // 输出 11
```

## 小结

- `func 名(参数 类型) 返回值类型`，同类型参数可简写，有返回值时每条路径都必须 `return`。
- 多返回值要全部接收，不需要的用 `_` 忽略；可能失败的函数按 `(value, error)` 返回并用 `if err != nil` 判断。
- 命名返回值配合裸 `return` 只适合极短函数；可变参数用 `...T` 放在最后，传切片时用 `s...` 展开。
- 函数是一等公民，支持匿名函数和闭包；Go 没有函数重载和默认参数。
- `defer` 在函数返回前按**后进先出**执行，且参数在 `defer` 语句处**立即求值**。
- `init` 在 `main` 之前自动执行，可写多个，二者都无参数无返回值。

## 练习

1. 编写函数 `minMax(nums ...int) (int, int, bool)`，返回可变参数中的最小值、最大值和是否有效（没传参数时返回 `0, 0, false`）。
2. 编写闭包工厂 `makeMultiplier(factor int) func(int) int`，分别生成“乘 2”和“乘 10”的函数并打印传入 `5` 的结果。
3. 先在脑中写出下面代码的输出，再运行验证：`n := 1; defer fmt.Println("A:", n); n = 2; defer fmt.Println("B:", n); fmt.Println("C:", n)`。

<details>
<summary>查看参考答案</summary>

练习 1：

```go
package main

import "fmt"

func minMax(nums ...int) (int, int, bool) {
	if len(nums) == 0 {
		return 0, 0, false
	}
	lo, hi := nums[0], nums[0]
	for _, n := range nums[1:] {
		if n < lo {
			lo = n
		}
		if n > hi {
			hi = n
		}
	}
	return lo, hi, true
}

func main() {
	fmt.Println(minMax(3, 9, -2, 7))
	fmt.Println(minMax())
}
```

输出：

```text
-2 9 true
0 0 false
```

练习 2：

```go
package main

import "fmt"

func makeMultiplier(factor int) func(int) int {
	return func(n int) int {
		return n * factor
	}
}

func main() {
	times2 := makeMultiplier(2)
	times10 := makeMultiplier(10)
	fmt.Println(times2(5), times10(5))
}
```

输出：`10 50`

练习 3：

```go
package main

import "fmt"

func main() {
	n := 1
	defer fmt.Println("A:", n)
	n = 2
	defer fmt.Println("B:", n)
	fmt.Println("C:", n)
}
```

输出：

```text
C: 2
B: 2
A: 1
```

</details>
