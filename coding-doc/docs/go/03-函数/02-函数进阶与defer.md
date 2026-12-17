# 3.2 函数进阶与 defer

本节讲 Go 函数的 4 个高频进阶用法：**函数作为值、匿名函数、闭包、`defer` 延迟执行**（以及 `init` 与 `main` 的区别）。

## 1. 函数也是值（一等公民）

函数可以赋给变量、当参数传给别的函数、也可以作为返回值返回（不加括号 `add` 代表函数本身，加括号 `add(2, 3)` 才是调用）：

```go
package main

import "fmt"

func add(a, b int) int { return a + b }

func compute(a, b int, op func(int, int) int) int {
	return op(a, b)
}

func main() {
	fn := add
	fmt.Println(fn(2, 3))
	fmt.Println(compute(10, 20, add))

	// 匿名函数：常用于临时回调或并发启动（第 7 章）
	double := func(x int) int { return x * 2 }
	fmt.Println(double(6))
}
```

预期输出：

```text
5
30
12
```

## 2. 闭包：记住外层变量

匿名函数引用了外层函数的局部变量，并把它“记住”带走，就叫**闭包**。每次调用工厂函数都会得到一份**彼此独立**的状态：

```mermaid
flowchart LR
    M["调用 makeCounter()"] --> C["闭包 c1<br/>func() + 记住独立的 count"]
```

```go
package main

import "fmt"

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

	fmt.Println(c1(), c1()) // c1 有自己的 count
	fmt.Println(c2())       // c2 独立从 0 开始
}
```

预期输出：

```text
1 2
1
```

## 3. `defer`：函数返回前的收尾利器

`defer` 把一个调用登记起来，等到**当前函数即将返回前**自动执行。打开文件、加锁后紧跟一行 `defer f.Close()` / `defer mu.Unlock()`，无论从哪条分支 `return` 都不会漏掉清理。

记住**两条铁律**：

1. **后进先出（LIFO）**：像叠盘子，后登记的 `defer` 先执行；
2. **参数在登记那一刻立即定格**：不会等到返回时再取变量值；想读返回时的最新值，用匿名函数包起来。

```go
package main

import "fmt"

func main() {
	x := 1
	defer fmt.Println("第 1 个（直接传参）:", x) // 此刻 x=1 已定格
	defer func() {
		fmt.Println("第 2 个（闭包读取）:", x) // 返回前执行，读到最新 x=100
	}()

	x = 100
	fmt.Println("正文:", x)
}
```

预期输出：

```text
正文: 100
第 2 个（闭包读取）: 100
第 1 个（直接传参）: 1
```

> `os.Exit` 或 `log.Fatal` 会直接强杀进程，**不会执行**任何已登记的 `defer`。

## 4. `init` 与 `main`

- 两者都**不能有参数、不能有返回值、也不能手动调用**；
- `init()` 在 `main()` **之前**自动执行，用来做包级初始化（同一个包里可以写多个 `init`，按顺序执行；多包间的 `init` 顺序见 8.1）。

## 本节小结

- 函数是一等公民，支持匿名函数和闭包；
- 闭包 = 内层函数 + 它记住的外层变量，多次创建互不影响；
- `defer` 后进先出，参数在登记时立即求值，想读最新值包进匿名函数；
- `os.Exit` 不会触发 `defer`；`init()` 在 `main()` 之前自动执行。
