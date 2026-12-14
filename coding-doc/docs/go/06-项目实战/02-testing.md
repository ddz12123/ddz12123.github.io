# 6.2 单元测试

> 一句话：用 Go 自带的 `go test` 验证函数结果、定位 bug，并测量代码耗时。

延续上一节的 `myapp` 项目，本节只给 `calc` 包补上测试：

```text
myapp/
├── go.mod
└── calc/
    ├── calc.go
    └── calc_test.go
```

## 知识点 1：测试约定与第一个测试

Go 不需要装第三方框架，遵守三条约定即可：

- **文件名**：以 `_test.go` 结尾，和被测代码放同一目录。
- **函数名**：以 `Test` 开头，后面首字符不能是小写字母（惯例写大写，如 `TestAdd`），参数固定为 `t *testing.T`。
- **运行**：在包目录执行 `go test`，或在模块根目录执行 `go test ./calc`。

被测代码 `calc/calc.go`：

```go
package calc

import "errors"

// Add 返回两数之和
func Add(a, b int) int {
	return a + b
}

// Divide 返回 a 除以 b 的结果，除数为 0 时返回错误
func Divide(a, b float64) (float64, error) {
	if b == 0 {
		return 0, errors.New("除数不能为零")
	}
	return a / b, nil
}
```

测试代码 `calc/calc_test.go`：

```go
package calc

import "testing"

func TestAdd(t *testing.T) {
	got := Add(2, 3)
	want := 5
	if got != want {
		t.Errorf("Add(2, 3) = %d，期望 %d", got, want)
	}
}
```

运行 `go test ./calc`：

```text
ok  	myapp/calc	2.018s
```

如果把 `Add` 故意写错成 `return a - b`，失败输出长这样：

```text
--- FAIL: TestAdd (0.00s)
    calc_test.go:9: Add(2, 3) = -1，期望 5
FAIL
exit status 1
FAIL	faildemo	3.086s
```

输出会直接标出失败的函数名、文件名与行号，以及 `t.Errorf` 打印的具体原因（耗时数字每次可能不同）。

## 知识点 2：常用 `go test` 命令

| 命令 | 作用 |
|------|------|
| `go test ./calc` | 运行指定包的测试（当前目录可省略包名） |
| `go test ./...` | 运行当前模块所有包的测试（有独立 `go.mod` 的子模块会被跳过） |
| `go test -v ./calc` | 显示每个测试的详细过程和 `t.Log` 输出 |
| `go test -run TestDivide -v ./calc` | 只运行名字匹配正则的测试（支持子测试 `TestAddTable/负数`） |
| `go test -cover ./calc` | 显示语句覆盖率 |
| `go test -race ./...` | 开启竞态检测（并发代码常用） |

常用命令实测输出：

```bash
go test -run TestDivide -v ./calc
```

```text
=== RUN   TestDivide
=== RUN   TestDivide/正常除法
=== RUN   TestDivide/除以零
--- PASS: TestDivide (0.00s)
    --- PASS: TestDivide/正常除法 (0.00s)
    --- PASS: TestDivide/除以零 (0.00s)
PASS
ok  	myapp/calc	0.189s
```

```bash
go test -cover ./calc
```

```text
ok  	myapp/calc	2.359s	coverage: 100.0% of statements
```

## 知识点 3：`t.Error` / `t.Errorf` 与 `t.Fatal` / `t.Fatalf`

- `t.Error` / `t.Errorf`：记录失败，**继续执行**后面的代码（适合互相独立的检查）。
- `t.Fatal` / `t.Fatalf`：记录失败，**立刻终止**当前测试函数（适合前置条件失败、往下跑没有意义的场景）。

```go
package errfatal

import "testing"

func TestErrorContinues(t *testing.T) {
	t.Error("第一步失败")
	t.Log("t.Error 之后还会执行这里")
}

func TestFatalStops(t *testing.T) {
	t.Fatal("第一步失败")
	t.Log("t.Fatal 之后不会执行这里")
}
```

运行 `go test -v`：

```text
=== RUN   TestErrorContinues
    main_test.go:6: 第一步失败
    main_test.go:7: t.Error 之后还会执行这里
--- FAIL: TestErrorContinues (0.00s)
=== RUN   TestFatalStops
    main_test.go:11: 第一步失败
--- FAIL: TestFatalStops (0.00s)
FAIL
exit status 1
FAIL	errfatal	2.935s
```

带 `f` 的版本只是多支持格式化占位符（如 `%d`、`%v`）。

## 知识点 4：表驱动测试与 `t.Run` 子测试

测多组输入时，把用例放进切片（“表格”），再循环调用 `t.Run` 开子测试：

```go
func TestAddTable(t *testing.T) {
	tests := []struct {
		name string
		a, b int
		want int
	}{
		{"正数相加", 2, 3, 5},
		{"负数相加", -1, -2, -3},
		{"与零相加", 0, 7, 7},
		{"正负抵消", 5, -5, 0},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got := Add(tt.a, tt.b)
			if got != tt.want {
				t.Errorf("Add(%d, %d) = %d，期望 %d", tt.a, tt.b, got, tt.want)
			}
		})
	}
}
```

测返回 `error` 的函数时，给表格加一个 `wantErr bool` 字段：错误情况不符用 `t.Fatalf`，值不符用 `t.Errorf`：

```go
func TestDivide(t *testing.T) {
	tests := []struct {
		name    string
		a, b    float64
		want    float64
		wantErr bool
	}{
		{"正常除法", 10, 2, 5, false},
		{"除以零", 10, 0, 0, true},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got, err := Divide(tt.a, tt.b)
			if (err != nil) != tt.wantErr {
				t.Fatalf("错误情况不符：err = %v，wantErr = %v", err, tt.wantErr)
			}
			if !tt.wantErr && got != tt.want {
				t.Errorf("Divide(%v, %v) = %v，期望 %v", tt.a, tt.b, got, tt.want)
			}
		})
	}
}
```

可以用 `-run` 只重跑某一行子测试：`go test -run 'TestAddTable/负数' -v ./calc`：

```text
=== RUN   TestAddTable
=== RUN   TestAddTable/负数相加
--- PASS: TestAddTable (0.00s)
    --- PASS: TestAddTable/负数相加 (0.00s)
PASS
ok  	myapp/calc	0.285s
```

## 知识点 5：`t.Helper()`、`t.Cleanup()` 与 `t.TempDir()`

写测试辅助函数时加上 `t.Helper()`，失败时会报**调用处**的行号，而不是辅助函数内部的行号：

```go
package helperdemo

import "testing"

func assertNoHelper(t *testing.T, got, want int) {
	if got != want {
		t.Errorf("得到 %d，期望 %d", got, want)
	}
}

func assertWithHelper(t *testing.T, got, want int) {
	t.Helper() // 失败时报告调用处的行号
	if got != want {
		t.Errorf("得到 %d，期望 %d", got, want)
	}
}

func TestHelper(t *testing.T) {
	assertNoHelper(t, 1, 2)
	assertWithHelper(t, 1, 2)
}
```

运行 `go test -v`：

```text
=== RUN   TestHelper
    main_test.go:7: 得到 1，期望 2
    main_test.go:20: 得到 1，期望 2
--- FAIL: TestHelper (0.00s)
FAIL
exit status 1
FAIL	helperdemo	4.441s
```

第一条指向 `assertNoHelper` 内部第 7 行；加了 `t.Helper()` 的第二条直接指向 `TestHelper` 里的第 20 行。

资源清理和临时目录也有现成工具（放进 `calc/calc_test.go`，记得导入 `"os"` 和 `"path/filepath"`）：

- `t.Cleanup(fn)`：注册清理函数，测试（及子测试）结束时自动按后进先出顺序执行。
- `t.TempDir()`：创建专属临时目录，测试结束时自动删除。

```go
func TestWithCleanup(t *testing.T) {
	state := "已打开"
	t.Cleanup(func() {
		state = "已关闭"
		t.Log("清理完成：", state)
	})
	t.Log("测试中：", state)
}

func TestTempDir(t *testing.T) {
	dir := t.TempDir() // 测试结束自动删除
	path := filepath.Join(dir, "note.txt")
	if err := os.WriteFile(path, []byte("hello"), 0644); err != nil {
		t.Fatalf("写入失败：%v", err)
	}
	data, err := os.ReadFile(path)
	if err != nil {
		t.Fatalf("读取失败：%v", err)
	}
	if string(data) != "hello" {
		t.Errorf("内容 = %q，期望 %q", string(data), "hello")
	}
}
```

在完整 `calc/calc_test.go` 中运行 `go test -v ./calc` 时，这两段的输出为（行号以完整文件为准）：

```text
=== RUN   TestWithCleanup
    calc_test.go:82: 测试中： 已打开
    calc_test.go:80: 清理完成： 已关闭
--- PASS: TestWithCleanup (0.00s)
=== RUN   TestTempDir
--- PASS: TestTempDir (0.01s)
```

## 知识点 6：基准测试 `BenchmarkXxx` 与示例函数

基准测试用来测单次操作耗时，函数名以 `Benchmark` 开头，参数为 `b *testing.B`；示例函数以 `Example` 开头，`// Output:` 注释会当作断言自动校验（需在 `calc_test.go` 导入 `"fmt"`）：

```go
func BenchmarkAdd(b *testing.B) {
	for b.Loop() { // Go 1.24+；老版本写 for i := 0; i < b.N; i++
		Add(2, 3)
	}
}

func ExampleAdd() {
	fmt.Println(Add(2, 3))
	// Output: 5
}
```

只跑基准测试（`-run=^$` 表示跳过普通单元测试）：

```bash
go test '-bench=.' '-run=^$' ./calc
```

```text
goos: windows
goarch: amd64
pkg: myapp/calc
cpu: 13th Gen Intel(R) Core(TM) i5-13400F
BenchmarkAdd-16    	1000000000	         0.6931 ns/op
PASS
ok  	myapp/calc	0.874s
```

`0.6931 ns/op` 表示每次调用平均耗时约 0.69 纳秒（不同电脑数值不同）。

:::tip
在 Windows PowerShell 中，请像上面一样给 `'-bench=.'` 和 `'-run=^$'` 加上引号，避免参数解析出错。
:::

## 常见错误

**1. 测试文件名没以 `_test.go` 结尾**

❌ 把文件写成 `calc_tests.go`，`go test` 会直接跳过它：

```text
?   	notest	[no test files]
```

✅ 改成 `calc_test.go`，和被测代码放在同一目录。

**2. `Test` 后面紧跟小写字母**

❌ 写成 `func Testadd(t *testing.T)`，Go 1.27.3 默认 `vet` 检查会直接让构建失败：

```text
.\calc_test.go:5:6: Testadd has malformed name: first letter after 'Test' must not be lowercase
FAIL	badname [build failed]
```

加 `-vet=off` 时也只是打印警告后跳过：

```text
testing: warning: no tests to run
PASS
ok  	badname	3.325s
```

✅ 改成大写开头 `TestAdd`，跑完后习惯用 `go test -v` 看清到底执行了哪些测试。

## 小结

- 约定：`_test.go` 文件 + `TestXxx(t *testing.T)` 函数 + `go test`。
- 常用命令：`go test ./...`、`-v`、`-run`、`-cover`、`-race`。
- 失败报告：`t.Error` / `t.Errorf` 记错继续跑，`t.Fatal` / `t.Fatalf` 记错立刻停。
- 表驱动 + `t.Run` 是 Go 主流写法，正常与错误路径放同一张表。
- `t.Helper()` 定位调用行号，`t.Cleanup()` 自动清理，`t.TempDir()` 提供自动删除的临时目录。
- `BenchmarkXxx(b *testing.B)` 用 `go test -bench=.` 测耗时（Go 1.24+ 可用 `b.Loop()`）。

## 练习

1. 给 `func IsEven(n int) bool` 写一个表驱动测试，覆盖偶数、奇数、0 和负偶数。
2. 写一个测试：用 `t.TempDir()` 创建临时目录，写入 `data.txt` 后再读回来断言内容一致。

<details>
<summary>参考答案</summary>

```go
// mathutil.go
package mathutil

// IsEven 判断整数是否为偶数
func IsEven(n int) bool {
	return n%2 == 0
}
```

```go
// mathutil_test.go
package mathutil

import (
	"os"
	"path/filepath"
	"testing"
)

func TestIsEven(t *testing.T) {
	tests := []struct {
		name string
		n    int
		want bool
	}{
		{"偶数", 4, true},
		{"奇数", 3, false},
		{"零", 0, true},
		{"负偶数", -2, true},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			if got := IsEven(tt.n); got != tt.want {
				t.Errorf("IsEven(%d) = %v，期望 %v", tt.n, got, tt.want)
			}
		})
	}
}

func TestWriteAndRead(t *testing.T) {
	path := filepath.Join(t.TempDir(), "data.txt")
	if err := os.WriteFile(path, []byte("ok"), 0644); err != nil {
		t.Fatalf("写入失败：%v", err)
	}
	data, err := os.ReadFile(path)
	if err != nil {
		t.Fatalf("读取失败：%v", err)
	}
	if string(data) != "ok" {
		t.Errorf("得到 %q，期望 %q", string(data), "ok")
	}
}
```

</details>
