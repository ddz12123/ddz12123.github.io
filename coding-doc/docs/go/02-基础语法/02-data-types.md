# 2.2 基本数据类型

> 一句话：掌握 Go 常用基本类型（整数、浮点、布尔、字符串）、中文字符处理以及类型与字符串的显式转换。

## 知识点 1：整数类型（`int`、`uint` 与范围）

日常优先用 `int`（64 位系统上占 64 位）；时间戳、文件大小等常用 `int64`；明确非负且有位宽要求时用无符号整数（unsigned integer）`uint` 系列。范围常量在标准库 `math` 包中：

| 类型 | 说明 | 范围 |
|------|------|------|
| `int8` | 8 位有符号整数 | `-128` 到 `127` |
| `uint8`（别名 `byte`） | 8 位无符号整数 | `0` 到 `255` |
| `int32`（别名 `rune`） | 32 位有符号整数 | `-2147483648` 到 `2147483647` |
| `int64` | 64 位有符号整数 | `-9223372036854775808` 到 `9223372036854775807` |
| `uint64` | 64 位无符号整数 | `0` 到 `18446744073709551615` |

```go
package main

import (
	"fmt"
	"math"
)

func main() {
	var count int = 42
	var ts int64 = 1700000000
	var port uint16 = 8080
	fmt.Println(count, ts, port)
	fmt.Println("int8:", math.MinInt8, "~", math.MaxInt8)
	fmt.Println("uint8:", 0, "~", math.MaxUint8)
	fmt.Println("int32:", math.MinInt32, "~", math.MaxInt32)
	fmt.Println("int64:", math.MinInt64, "~", math.MaxInt64)
	fmt.Println("uint64:", uint64(0), "~", uint64(math.MaxUint64))
}
```

运行结果：

```text
42 1700000000 8080
int8: -128 ~ 127
uint8: 0 ~ 255
int32: -2147483648 ~ 2147483647
int64: -9223372036854775808 ~ 9223372036854775807
uint64: 0 ~ 18446744073709551615
```

`int` 和 `uint` 的位宽随平台变化（32 位系统 32 位，64 位系统 64 位）。

## 知识点 2：浮点数（`float64` 与精度小坑）

带小数点的数字默认推断为 `float64`（精度更高，日常优先用它）。二进制无法精确存 `0.1` 等小数，因此不要用 `==` 直接比较浮点数，改用 `math.Abs(a-b) < 1e-9`；也**不要用浮点数存金额**（改用整数存“分”）。

```go
package main

import (
	"fmt"
	"math"
)

func main() {
	x, y := 0.1, 0.2
	sum := x + y
	fmt.Println("0.1 + 0.2 =", sum)
	fmt.Println("直接 == 比较:", sum == 0.3)
	fmt.Println("差值法比较:", math.Abs(sum-0.3) < 1e-9)
}
```

运行结果：

```text
0.1 + 0.2 = 0.30000000000000004
直接 == 比较: false
差值法比较: true
```

## 知识点 3：布尔（`bool`）

`bool` 只有 `true` 和 `false`，零值为 `false`。不能用 `0` / `1` 代替，没有“非零即真”。（`fmt.Printf` 打印布尔用 `%t`，其余占位符见 1.3 节。）

```go
package main

import "fmt"

func main() {
	var isDone bool
	ok := true
	fmt.Printf("isDone=%t ok=%t\n", isDone, ok)
}
```

运行结果：

```text
isDone=false ok=true
```

## 知识点 4：字符串（`string`）

- 双引号 `"..."` 解析 `\n` 等转义；反引号 `` `...` `` 是原始字符串（raw string），转义不生效且可跨行。
- 字符串**不可变（immutable）**，不能改某一位，只能重新赋值整个变量。

```go
package main

import "fmt"

func main() {
	s1 := "第一行\n第二行"
	s2 := `原样输出，\n 不转义
可以直接换行`
	s3 := "hello"
	s3 = "Hello" // 只能重新赋值整个字符串

	fmt.Println(s1)
	fmt.Println("---")
	fmt.Println(s2)
	fmt.Println("---")
	fmt.Println(s3)
}
```

运行结果：

```text
第一行
第二行
---
原样输出，\n 不转义
可以直接换行
---
Hello
```

## 知识点 5：`byte`、`rune` 与中文字符串

单引号 `'...'` 表示单个字符（打印字符用 `%c`）：

- `byte`（`uint8` 别名）表示 1 个字节；`rune`（`int32` 别名）表示 1 个 Unicode 码点（中英文通用）。
- UTF-8 中英文占 1 字节、常用汉字占 3 字节。**`len(s)` 返回字节数**，求字符数用 `utf8.RuneCountInString(s)`。
- 遍历含中文的字符串用 `for range`，自动按 `rune` 切分，下标是字节起始位置（详见 2.4 节）。

```go
package main

import (
	"fmt"
	"unicode/utf8"
)

func main() {
	var b byte = 'A'
	var r rune = '中'
	fmt.Printf("b: %c (%T), r: %c (%T)\n", b, b, r, r)

	s := "Go语言"
	fmt.Println("字节数 len:", len(s))
	fmt.Println("字符数 RuneCount:", utf8.RuneCountInString(s))

	// for range 按字符遍历（语法见 2.4 节）
	for i, ch := range s {
		fmt.Printf("字节位置=%d 字符=%c\n", i, ch)
	}
}
```

运行结果：

```text
b: A (uint8), r: 中 (int32)
字节数 len: 8
字符数 RuneCount: 4
字节位置=0 字符=G
字节位置=1 字符=o
字节位置=2 字符=语
字节位置=5 字符=言
```

## 知识点 6：显式类型转换

已声明的不同类型变量之间**没有隐式转换**，必须写成 `目标类型(值)`（无类型常量如 `7.0 / 2` 会自动适配上下文）。

:::warning
`string(65)` 不是 `"65"`，而是把 `65` 当作 Unicode 码点得到 `"A"`。数字与字符串互转请用 `strconv`。
:::

```go
package main

import "fmt"

func main() {
	var a int = 10
	var b float64 = 3.5

	fmt.Println("float64(a) + b =", float64(a)+b)
	fmt.Println("a + int(b) =", a+int(b)) // 小数部分被截断
	fmt.Println("string(65) =", string(65))
}
```

运行结果：

```text
float64(a) + b = 13.5
a + int(b) = 13
string(65) = A
```

## 知识点 7：字符串与数字互转（`strconv`）

- 整数互转：`strconv.Itoa`（整数→字符串）、`strconv.Atoi`（字符串→整数）。
- 浮点互转：`strconv.FormatFloat(f, 'f', 2, 64)`（普通小数格式、保留 2 位、`float64` 精度）、`strconv.ParseFloat(s, 64)`。
- 字符串转数字可能失败，会返回第二个值 `err`（错误处理详见 4.3 节）。

```go
package main

import (
	"fmt"
	"strconv"
)

func main() {
	s1 := strconv.Itoa(123)
	n, err := strconv.Atoi("456")
	fmt.Printf("Itoa: %q, Atoi: %d (err=%v)\n", s1, n, err)

	s2 := strconv.FormatFloat(3.14159, 'f', 2, 64)
	f, err := strconv.ParseFloat("3.14", 64)
	fmt.Printf("FormatFloat: %q, ParseFloat: %v (err=%v)\n", s2, f, err)

	// 转换失败时会返回非 nil 的 error
	_, err = strconv.Atoi("abc")
	if err != nil {
		fmt.Println("转换失败:", err)
	}
}
```

运行结果：

```text
Itoa: "123", Atoi: 456 (err=<nil>)
FormatFloat: "3.14", ParseFloat: 3.14 (err=<nil>)
转换失败: strconv.Atoi: parsing "abc": invalid syntax
```

## 常见错误

**1. 不同类型直接运算**

```go
// ❌ a 是 int，b 是 float64
fmt.Println(a + b)
```

```text
invalid operation: a + b (mismatched types int and float64)
```

✅ 显式转换：`float64(a) + b` 或 `a + int(b)`。

**2. 直接修改字符串的某一位**

```go
// ❌ 字符串不可变
s := "hello"
s[0] = 'H'
```

```text
cannot assign to s[0] (neither addressable nor a map index expression)
```

✅ 重新赋值整个字符串：`s = "Hello"`。

**3. 单引号里放多个字符**

```go
// ❌ 单引号只能装单个字符
c := 'abc'
```

```text
more than one character in rune literal
```

✅ 字符串用双引号 `"abc"`。

**4. 在 `if` 里直接放数字**

```go
// ❌ Go 不认“非零即真”
if 1 {
	fmt.Println("ok")
}
```

```text
non-boolean condition in if statement
```

✅ 写成布尔表达式，如 `if n != 0`。

## 小结

- 整数常用 `int`、`int64`、`uint` 系列，范围常量在 `math` 包。
- `float64` 有精度误差，比较用 `math.Abs(a-b) < 1e-9`，金额用整数存“分”。
- `bool` 只有 `true`/`false`，没有“非零即真”。
- 字符串不可变；反引号 `` `...` `` 写原始多行字符串；单引号 `'...'` 表示 `rune`。
- `len(s)` 返回字节数，中文字符数用 `utf8.RuneCountInString(s)`，遍历用 `for range`。
- 不同类型需显式转换；字符串与数字互转用 `strconv` 的 `Atoi`/`Itoa`/`ParseFloat`/`FormatFloat`。

## 练习

1. 对字符串 `"你好Go"` 分别打印字节数和字符数。
2. 把 `"12.345"` 转成 `float64`，乘 `2` 后保留 2 位小数格式化成字符串打印。
3. 用变量 `x := 0.2`、`y := 0.4`，分别用 `==` 和差值法判断 `x+y` 是否等于 `0.6`。

<details>
<summary>参考答案</summary>

```go
package main

import (
	"fmt"
	"math"
	"strconv"
	"unicode/utf8"
)

func main() {
	// 1. 字节数与字符数
	s := "你好Go"
	fmt.Println(len(s), utf8.RuneCountInString(s))

	// 2. 字符串与浮点数互转
	f, err := strconv.ParseFloat("12.345", 64)
	if err != nil {
		fmt.Println("转换失败:", err)
		return
	}
	fmt.Println(strconv.FormatFloat(f*2, 'f', 2, 64))

	// 3. 浮点数比较
	x, y := 0.2, 0.4
	fmt.Println(x+y == 0.6, math.Abs((x+y)-0.6) < 1e-9)
}
```

</details>
