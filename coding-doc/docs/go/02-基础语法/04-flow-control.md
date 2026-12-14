# 2.4 流程控制

> 学会用 `if`、`for`、`switch` 控制程序的分支和循环，并避开新手常见语法坑。

## `if / else if / else`

按条件决定执行哪段代码。Go 的 `if` 有三条硬规矩：

- 条件直接写布尔表达式，**不加括号**
- **大括号不能省略**，哪怕只有一行
- **左花括号 `{` 不能换行**，`else` 必须紧跟在 `}` 后面（因为 Go 会在行尾自动补分号）

```go
package main

import "fmt"

func main() {
	score := 85

	if score >= 90 {
		fmt.Println("优秀")
	} else if score >= 60 {
		fmt.Println("及格")
	} else {
		fmt.Println("不及格")
	}
}
```

运行结果：

```text
及格
```

## `if` 带初始化语句

`if` 可以在条件前先执行一条语句，用分号隔开。语句里声明的变量只在当前 `if / else` 块内有效，用完即弃，不污染外层作用域。

```go
package main

import "fmt"

func main() {
	s := "你好 Go"
	if n := len(s); n > 5 {
		fmt.Println("字节数大于 5，实际为", n)
	} else {
		fmt.Println("字节数不大于 5，实际为", n)
	}
	// 这里不能再使用 n，它只在上面的 if / else 块内有效
}
```

运行结果：

```text
字节数大于 5，实际为 9
```

（中文在 UTF-8 下每个字符占 3 字节，加上空格和 `Go` 共 9 字节。）

:::tip
错误处理里最常见的写法是 `if err := doSomething(); err != nil`，把报错检查和临时变量收束在一起，详见 2.5 和 [4.3 错误处理](../04-方法与接口/03-error-handling.md)。
:::

## `for` 循环的三种形式

Go 没有 `while` 和 `do-while`，所有循环都用 `for` 写出：经典三段式、只写条件（类似 `while`）、什么都不写（无限循环，配合 `break` 退出）。条件同样不加括号，且必须有大括号。

```go
package main

import "fmt"

func main() {
	// 1. 经典三段式
	for i := 0; i < 3; i++ {
		fmt.Println("i =", i)
	}

	// 2. 只写条件（类似其他语言的 while）
	n := 1
	for n < 10 {
		n *= 2
	}
	fmt.Println("n =", n)

	// 3. 无限循环，配合 break 退出
	count := 0
	for {
		count++
		if count == 3 {
			break
		}
	}
	fmt.Println("count =", count)
}
```

运行结果：

```text
i = 0
i = 1
i = 2
n = 16
count = 3
```

## `for range` 遍历

`for range` 用来按顺序遍历集合（切片见 [3.1 数组与切片](../03-复合数据类型/01-arrays-slices.md)，map 见 [3.2 map 映射](../03-复合数据类型/02-maps.md)）：

- 切片/数组：`i, v` 分别是索引和值；不要索引时用 `_`（空白标识符）忽略
- **只写一个变量时拿到的是索引**（对字符串是字节偏移，对 map 是键），不是值

```go
package main

import "fmt"

func main() {
	fruits := []string{"苹果", "香蕉", "橙子"}

	// 同时拿索引和值
	for i, fruit := range fruits {
		fmt.Println(i, fruit)
	}

	// 用 _ 忽略索引，只要值
	for _, fruit := range fruits {
		fmt.Println(fruit)
	}

	// 只写一个变量，拿到的是索引
	for i := range fruits {
		fmt.Println("索引:", i)
	}
}
```

运行结果：

```text
0 苹果
1 香蕉
2 橙子
苹果
香蕉
橙子
索引: 0
索引: 1
索引: 2
```

遍历字符串时，第一个值是字节偏移，第二个值是 `rune`（单个 Unicode 字符，见 2.2）。**Go 1.22+** 还支持直接 `range` 一个整数，例如 `for i := range 5` 会依次产生 `0` 到 `4`。

```go
package main

import "fmt"

func main() {
	// 遍历字符串：i 是字节偏移，r 是单个字符（rune）
	for i, r := range "Go语言" {
		fmt.Printf("%d: %c\n", i, r)
	}

	// Go 1.22+：直接 range 整数，依次得到 0 到 4
	for i := range 5 {
		fmt.Print(i, " ")
	}
	fmt.Println()
}
```

运行结果：

```text
0: G
1: o
2: 语
5: 言
0 1 2 3 4 
```

## `break` 与 `continue`

`break` 直接结束当前循环；`continue` 跳过本轮剩余代码，直接进入下一轮。

```go
package main

import "fmt"

func main() {
	for i := 1; i <= 10; i++ {
		if i%2 == 0 {
			continue // 跳过偶数
		}
		if i > 7 {
			break // 超过 7 结束循环
		}
		fmt.Print(i, " ")
	}
	fmt.Println()
}
```

运行结果：

```text
1 3 5 7 
```

## 带标签的 `break` 与 `continue`

嵌套循环里，普通的 `break` / `continue` 只作用于最内层循环。在外层 `for` 前加标签（如 `outer:`），就能直接跳出或跳过外层循环。

```go
package main

import "fmt"

func main() {
outer:
	for i := 1; i <= 3; i++ {
		for j := 1; j <= 3; j++ {
			if j == 2 {
				continue outer // 直接跳过外层本轮，不再执行 j=3
			}
			if i == 3 && j == 1 {
				break outer // 直接结束两层循环
			}
			fmt.Printf("(%d,%d) ", i, j)
		}
	}
	fmt.Println()
}
```

运行结果：

```text
(1,1) (2,1) 
```

## `switch` 多分支

用 `switch` 替代冗长的 `if / else if` 判断，有几个关键特点：

- **默认不穿透**：匹配到某个 `case` 执行完就结束，不需要写 `break`
- **`case` 多值**：用逗号隔开，如 `case 6, 7:`
- **`fallthrough`**：强制继续执行紧邻的下一个 `case`（很少用，只穿透一层）

```go
package main

import "fmt"

func main() {
	day := 6
	switch day {
	case 1, 2, 3, 4, 5:
		fmt.Println("工作日")
	case 6, 7: // 一个 case 匹配多个值
		fmt.Println("周末")
	default:
		fmt.Println("无效日期")
	}

	// 需要穿透时显式写 fallthrough
	step := 1
	switch step {
	case 1:
		fmt.Println("执行步骤 1")
		fallthrough
	case 2:
		fmt.Println("执行步骤 2")
	case 3:
		fmt.Println("执行步骤 3")
	}
}
```

运行结果：

```text
周末
执行步骤 1
执行步骤 2
```

省略 `switch` 后面的表达式时，每个 `case` 可以写任意布尔条件，从上往下匹配第一条成立的（条件要从严到宽排）；`switch` 同样支持初始化语句。

```go
package main

import "fmt"

func main() {
	// 无表达式 switch，也支持初始化语句
	switch score := 85; {
	case score >= 90:
		fmt.Println("优秀")
	case score >= 60:
		fmt.Println("及格")
	default:
		fmt.Println("不及格")
	}
}
```

运行结果：

```text
及格
```

:::note
Go 还有用于判断接口实际类型的 `type switch`，将在 [4.2 接口](../04-方法与接口/02-interfaces.md) 中介绍。
:::

## 常见错误

1. **左花括号 `{` 单独换行**

```go
// ❌ 错误写法
if x > 0
{
	fmt.Println("正数")
}
```

编译报错：

```text
syntax error: unexpected newline, expected { after if clause
```

```go
// ✅ 正确写法
if x > 0 {
	fmt.Println("正数")
}
```

2. **`else` 单独换行**

```go
// ❌ 错误写法
if x > 0 {
	fmt.Println("正数")
}
else {
	fmt.Println("非正数")
}
```

编译报错：

```text
syntax error: unexpected keyword else, expected }
```

```go
// ✅ 正确写法
if x > 0 {
	fmt.Println("正数")
} else {
	fmt.Println("非正数")
}
```

3. **在 `if` 外面访问初始化变量**

```go
// ❌ 错误写法
if n := len("hello"); n > 3 {
	fmt.Println("长度:", n)
}
fmt.Println(n)
```

编译报错：

```text
undefined: n
```

```go
// ✅ 正确写法：需要在外面使用就提前声明
n := len("hello")
if n > 3 {
	fmt.Println("长度:", n)
}
fmt.Println(n)
```

4. **`for range` 只写一个变量，以为拿到的是值**（不报错，但结果不对）

```go
// ❌ 错误写法：打印 0 1 2，不是水果名
fruits := []string{"苹果", "香蕉", "橙子"}
for fruit := range fruits {
	fmt.Println(fruit)
}
```

```go
// ✅ 正确写法：用 _ 忽略索引
for _, fruit := range fruits {
	fmt.Println(fruit)
}
```

## 小结

- `if` / `for` / `switch` 条件不加括号，大括号不能省，左 `{` 不能换行，`else` 必须紧跟 `}`。
- `if` 和 `switch` 支持初始化语句，变量作用域仅限该语句块内。
- Go 只有 `for` 一种循环：三段式、只写条件（`while` 式）、无限循环和 `for range`（Go 1.22+ 支持 `range` 整数）。
- `for range` 只写一个变量时拿到的是索引（字符串为字节偏移，map 为键），要值写 `for _, v := range`。
- 嵌套循环用带标签的 `break` / `continue` 控制外层循环；`switch` 默认不穿透，需穿透时写 `fallthrough`。

## 练习

1. 用 `for` 计算 1 到 100 之间所有偶数的和并打印。
2. 用无表达式 `switch` 判断温度 `temp := 24`：`>= 30` 打印“炎热”，`>= 20` 打印“舒适”，`>= 10` 打印“微凉”，否则打印“寒冷”。
3. 用带标签的 `break` 在 `i`、`j` 均为 `1..3` 的双层循环里，找到第一对满足 `i*j == 4` 的数字并立即结束两层循环。

<details>
<summary>查看参考答案</summary>

练习 1：

```go
package main

import "fmt"

func main() {
	sum := 0
	for i := 1; i <= 100; i++ {
		if i%2 == 0 {
			sum += i
		}
	}
	fmt.Println(sum)
}
```

输出：`2550`

练习 2：

```go
package main

import "fmt"

func main() {
	temp := 24
	switch {
	case temp >= 30:
		fmt.Println("炎热")
	case temp >= 20:
		fmt.Println("舒适")
	case temp >= 10:
		fmt.Println("微凉")
	default:
		fmt.Println("寒冷")
	}
}
```

输出：`舒适`

练习 3：

```go
package main

import "fmt"

func main() {
search:
	for i := 1; i <= 3; i++ {
		for j := 1; j <= 3; j++ {
			if i*j == 4 {
				fmt.Printf("找到: i=%d, j=%d\n", i, j)
				break search
			}
		}
	}
}
```

输出：`找到: i=2, j=2`

</details>
