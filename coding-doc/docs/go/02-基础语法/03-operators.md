# 2.3 运算符

> 一句话：掌握 Go 的算术、比较、逻辑、赋值、位运算与字符串拼接，避开 `++` 和区间比较等常见坑。

## 知识点 1：算术运算符

常用 `+`、`-`、`*`、`/`、`%`（取模/取余）：

- 两个整数相除会**向零截断小数**，想要小数就让至少一边是浮点数。
- 取模 `%` 的余数符号跟随被除数（`-5 % 2` 得 `-1`）。
- Go 没有幂运算符，求幂用 `math.Pow`（返回 `float64`）。

```go
package main

import (
	"fmt"
	"math"
)

func main() {
	fmt.Println(5 + 2)
	fmt.Println(5 - 2)
	fmt.Println(5 * 2)
	fmt.Println(5 / 2)   // 整数除法截断小数
	fmt.Println(5.0 / 2) // 有浮点参与才是浮点除法
	fmt.Println(5 % 2)   // 取模
	fmt.Println(-5 % 2)  // 余数符号跟随被除数
	fmt.Println(math.Pow(2, 10))

	total := 3725
	hours := total / 3600
	minutes := total % 3600 / 60
	seconds := total % 60
	fmt.Printf("%d 秒 = %d 时 %d 分 %d 秒\n", total, hours, minutes, seconds)
}
```

运行结果：

```text
7
3
10
2
2.5
1
-1
1024
3725 秒 = 1 时 2 分 5 秒
```

## 知识点 2：比较运算符

比较运算符有 `==`、`!=`、`>`、`<`、`>=`、`<=`，结果都是 `bool`。判等用 `==`（不是 `=`）；字符串可直接按字典序比较；**不同类型必须先显式转换**再比较。

```go
package main

import "fmt"

func main() {
	fmt.Println(3 == 3)
	fmt.Println(3 != 5)
	fmt.Println("abc" == "abc")
	fmt.Println("a" < "b")

	var a int = 3
	var b float64 = 3.0
	fmt.Println(float64(a) == b) // 先转成同类型再比较
}
```

运行结果：

```text
true
true
true
true
true
```

## 知识点 3：逻辑运算符与短路求值

Go 用 `&&`（与）、`||`（或）、`!`（非），不用 `and`/`or`/`not`；也没有三元运算符 `a ? b : c`（用 `if/else`，见 2.4 节）。

- **区间条件必须拆开写完整**：如 `age >= 18 && age <= 60`。
- **短路求值（short-circuit）**：`&&` 左边为 `false` 时右边不执行；`||` 左边为 `true` 时右边不执行。可用来先做安全检查再访问元素。

```go
package main

import "fmt"

func main() {
	age := 20
	day := 6
	isDone := false

	fmt.Println(age >= 18 && age <= 60) // 区间条件必须拆开写完整
	fmt.Println(day == 6 || day == 7)
	fmt.Println(!isDone)

	// 短路求值：左边为 false，右边 s[0] 不会执行，避免越界 panic
	s := ""
	if len(s) > 0 && s[0] == 'A' {
		fmt.Println("以 A 开头")
	} else {
		fmt.Println("空字符串，右侧未执行")
	}
}
```

运行结果：

```text
true
true
true
空字符串，右侧未执行
```

## 知识点 4：赋值简写与 `++` / `--`

赋值简写有 `+=`、`-=`、`*=`、`/=`、`%=`。**`i++` 和 `i--` 只能作为独立语句**，不能写进表达式（如 `j := i++`），也没有前缀写法（`++i`）。

```go
package main

import "fmt"

func main() {
	x := 10
	x += 5 // 15
	x -= 3 // 12
	x *= 2 // 24
	x /= 4 // 6
	x %= 4 // 2
	fmt.Println("x =", x)

	i := 0
	i++ // 只能独立成语句
	i++
	i--
	fmt.Println("i =", i)
}
```

运行结果：

```text
x = 2
i = 1
```

## 知识点 5：位运算简述

位运算符直接操作二进制位：`&`（按位与）、`|`（按位或）、`^`（按位异或）、`<<`（左移）、`>>`（右移）。

:::warning
`^` 是**按位异或**，不是幂运算。`2 ^ 10` 不报错但结果是 `8`，求幂用 `math.Pow(2, 10)`。
:::

```go
package main

import (
	"fmt"
	"math"
)

func main() {
	a, b := 6, 3 // 二进制：0110 与 0011
	fmt.Println("a & b =", a&b)
	fmt.Println("a | b =", a|b)
	fmt.Println("a ^ b =", a^b)
	fmt.Println("1 << 3 =", 1<<3)
	fmt.Println("8 >> 1 =", 8>>1)

	// 注意：^ 是异或，不是幂运算
	fmt.Println("2 ^ 10 =", 2^10)
	fmt.Println("Pow(2, 10) =", math.Pow(2, 10))
}
```

运行结果：

```text
a & b = 2
a | b = 7
a ^ b = 5
1 << 3 = 8
8 >> 1 = 4
2 ^ 10 = 8
Pow(2, 10) = 1024
```

## 知识点 6：字符串拼接

少量拼接直接用 `+`；**循环里大量拼接时用 `strings.Builder`**，避免反复分配新字符串。

```go
package main

import (
	"fmt"
	"strings"
)

func main() {
	s := "你好" + "，" + "Go"
	fmt.Println(s)

	// 循环里大量拼接时用 strings.Builder，避免反复分配内存
	var b strings.Builder
	for i := 0; i < 3; i++ {
		b.WriteString("Go")
	}
	fmt.Println(b.String())
}
```

运行结果：

```text
你好，Go
GoGoGo
```

## 知识点 7：优先级

常用优先级从高到低：`!` → `*` `/` `%` `<<` `>>` → `+` `-` → `==` `!=` `<` `<=` `>` `>=` → `&&` → `||`；**记不住就直接加括号。**

```go
package main

import "fmt"

func main() {
	fmt.Println(1 + 2*3)               // 先乘除后加减：7
	fmt.Println((1 + 2) * 3 / (4 - 5)) // 加括号最清晰：-9
}
```

运行结果：

```text
7
-9
```

## 常见错误

**1. 把 `++` 写进表达式或写成前缀 `++i`**

```go
// ❌ 不能写进表达式
j := i++
```

```text
syntax error: unexpected ++ at end of statement
```

（若写成 `++i`，则报 `syntax error: unexpected ++, expected }`。）

✅ 先独立写 `i++`，下一行再 `j := i`。

**2. 把区间条件连着写**

```go
// ❌ 18 <= age 的结果是 bool
if 18 <= age <= 60 {}
```

```text
invalid operation: 18 <= age <= 60 (mismatched types untyped bool and untyped int)
```

✅ 拆成 `if age >= 18 && age <= 60 {}`。

**3. 在 `if` 里把 `==` 写成 `=`**

```go
// ❌ 单等号是赋值
if x = 5 {}
```

```text
syntax error: cannot use assignment x = 5 as value
```

✅ 判等用 `if x == 5 {}`。

**4. 不同类型直接比较**

```go
// ❌ a 是 int，b 是 float64
fmt.Println(a == b)
```

```text
invalid operation: a == b (mismatched types int and float64)
```

✅ 先显式转换：`float64(a) == b`。

## 小结

- 整数相除截断小数，`%` 余数符号跟随被除数；求幂用 `math.Pow`，`^` 是异或。
- 不同类型不能直接比较，判等用 `==`；区间条件必须拆成 `&&` 连接。
- 逻辑运算用 `&&` `||` `!`；短路求值可用来先做安全检查再访问。
- `i++` 和 `i--` 只能作为独立语句，不能写进表达式或写成 `++i`。
- 少量拼接用 `+`，大量循环拼接用 `strings.Builder`；优先级拿不准就加括号。

## 练习

1. 判断整数 `n := 14` 是否为偶数并打印结果（`true` / `false`）。
2. 不用三元运算符，用 `if` 求出 `a := 3`、`b := 5` 中的较大值并打印。
3. 利用短路求值，安全判断 `s := "go"` 是否非空且首字节为 `'g'` 并打印。

<details>
<summary>参考答案</summary>

```go
package main

import "fmt"

func main() {
	// 1. 判断偶数
	n := 14
	fmt.Println(n%2 == 0)

	// 2. 用 if 求较大值
	a, b := 3, 5
	maxVal := a
	if b > a {
		maxVal = b
	}
	fmt.Println(maxVal)

	// 3. 短路求值安全检查首字节
	s := "go"
	fmt.Println(len(s) > 0 && s[0] == 'g')
}
```

</details>
