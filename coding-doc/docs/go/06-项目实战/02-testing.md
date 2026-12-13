# 6.2 单元测试

> 本节目标：学会用 Go 内置的测试框架写单元测试，掌握 Go 特色的表驱动测试。

## 一、测试的三条约定

不需要安装任何测试框架，Go 自带。只要遵守三条约定：

| 约定 | 说明 |
|------|------|
| 文件名 | 以 `_test.go` 结尾（如 `calc_test.go`），和被测代码放同一目录 |
| 函数名 | 以 `Test` 开头，参数固定为 `t *testing.T` |
| 运行 | `go test` 自动执行 |

## 二、第一个测试：认识测试函数的样子

被测代码：

```go
// calc.go
package calc

func Add(a, b int) int {
    return a + b
}
```

测试代码：

```go
// calc_test.go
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

测试函数的签名是固定格式，拆开看：

```
func TestAdd(t *testing.T) {
     ↑       ↑
     Test 开头、后面首字符不能是小写字母（惯例写大写字母；数字、下划线开头也能被识别）—— go test 认测试函数就靠这一条
             测试报告工具 —— 测试框架传进来的，报告失败、终止测试全靠它
```

读作：**定义测试函数 TestAdd**；参数 t 是框架递过来的报告工具，测试失败要用它记录。

测试的逻辑很朴素，三步：调用函数 → 比较"实际结果 got"和"期望结果 want" → 不一致就用 `t.Errorf` 报告。

```bash
go test           # 运行当前包的测试
```

通过时输出：

```
PASS
ok      myapp/calc    0.2s
```

把 `Add` 改错（`return a - b`）再运行，看失败输出：

```
--- FAIL: TestAdd (0.00s)
    calc_test.go:10: Add(2, 3) = -1，期望 5
FAIL
exit status 1
FAIL	myapp/calc	0.123s
```

> 💡 没有断言库也能干活；社区也常用 `testify` 库让断言更简洁，入门阶段标准库足够。

## 三、两种报告方式：t.Errorf 与 t.Fatalf

| 函数 | 报告失败后 | 什么时候用 |
|------|------|------|
| `t.Errorf(...)` | 记一条失败，**继续执行后面的检查** | 后面的检查还有意义：比如比完输入 a 再比输入 b |
| `t.Fatalf(...)` | 记一条失败，**立刻终止当前测试函数** | 后面的检查已经没有意义：比如第一步就出错，再往下只会连环报错 |

第六节测 `Divide` 时两个都会用到：错误情况不符用 `t.Fatalf`——错误都错了，再比较返回值没有意义；返回值不符用 `t.Errorf`，让其余检查继续跑。

## 四、go test 常用命令

| 命令 | 作用 |
|------|------|
| `go test` | 运行当前包的测试 |
| `go test ./...` | 运行当前模块所有包（最常用；子目录有独立 `go.mod` 的嵌套子模块会被跳过，需进入子模块单独运行） |
| `go test -v` | 显示每个测试的执行详情 |
| `go test -run TestAdd` | 只运行名字匹配的测试 |
| `go test -race` | 加上竞态检测（并发代码必备） |
| `go test -cover` | 显示测试覆盖率 |

> `./...` 怎么读：**当前模块内、当前目录和所有子目录里的包，全部扫一遍**——三个点就是"所有"的意思。（例外：子目录若有自己独立的 `go.mod`（嵌套子模块），会被跳过，要单独进入该子模块运行。）

## 五、表驱动测试：Go 的招牌写法

要测多组输入输出，把用例做成"表格"，而不是复制粘贴 N 个测试函数：

```go
func TestAdd(t *testing.T) {
    tests := []struct {
        name string      // 用例名称
        a, b int         // 输入
        want int         // 期望输出
    }{
        {"正数相加", 2, 3, 5},
        {"负数相加", -1, -2, -3},
        {"与零相加", 0, 7, 7},
        {"正负抵消", 5, -5, 0},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {   // 子测试：每行用例独立运行、独立报告
            got := Add(tt.a, tt.b)
            if got != tt.want {
                t.Errorf("Add(%d, %d) = %d，期望 %d", tt.a, tt.b, got, tt.want)
            }
        })
    }
}
```

两个新面孔：

- `tests` 是**匿名结构体切片**——临时定义一种"表格形状"：每行有 name、a、b、want 四列，然后一口气填四行用例
- `t.Run` 开**子测试**，拆开看：

```
t.Run(tt.name, func(t *testing.T) { ... })
  ↑   ↑             ↑
 开一个子测试
      用例名 —— 显示在输出里，哪行失败一眼定位
                    子测试自己的 t —— 在子测试里报错，用它
```

`go test -v` 的输出，每个用例独立报告：

```
=== RUN   TestAdd
=== RUN   TestAdd/正数相加
=== RUN   TestAdd/负数相加
...
--- PASS: TestAdd (0.00s)
    --- PASS: TestAdd/正数相加 (0.00s)
    --- PASS: TestAdd/负数相加 (0.00s)
    ...（其余子测试略）
PASS
ok  	myapp/calc	0.123s
```

加用例只需在表里加一行；哪一组失败一目了然。表驱动是 Go 社区的主流模式，值得作为默认写法。

## 六、测试返回 error 的函数

```go
// 被测函数
func Divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("除数不能为零")
    }
    return a / b, nil
}

// 测试
func TestDivide(t *testing.T) {
    tests := []struct {
        name    string
        a, b    float64
        want    float64
        wantErr bool       // 是否期望出错
    }{
        {"正常除法", 10, 2, 5, false},
        {"除以零", 10, 0, 0, true},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got, err := Divide(tt.a, tt.b)

            if (err != nil) != tt.wantErr {
                t.Fatalf("错误情况不符：err = %v, wantErr = %v", err, tt.wantErr)
            }
            if !tt.wantErr && got != tt.want {
                t.Errorf("Divide(%v, %v) = %v，期望 %v", tt.a, tt.b, got, tt.want)
            }
        })
    }
}
```

两个要点：

- 错误情况不符用 `t.Fatalf`，值不符用 `t.Errorf`——正好是第三节两种报告方式的实战分工
- `wantErr bool` 字段统一表达"是否期望出错"，正常路径和错误路径都进表

## 七、基准测试与示例函数（了解）

| 类型 | 函数签名 | 运行方式 |
|------|------|------|
| 基准测试 | `func BenchmarkXxx(b *testing.B)` | `go test -bench=.` |
| 示例函数 | `func ExampleXxx()` | 随 `go test` 自动验证 |

```go
// 基准测试：go test -bench=. 运行
func BenchmarkAdd(b *testing.B) {
    for i := 0; i < b.N; i++ {
        Add(2, 3)
    }
}

// 示例函数（必须写在 _test.go 文件里，如 calc_test.go；写进普通 .go 文件 go test 不会运行它）：会出现在文档里，且 Output 注释会被当作断言验证。粘贴时别忘了补导入：这个文件至少要 import fmt（BenchmarkAdd 还要用 testing），缺了会报 undefined: fmt 直接构建失败
func ExampleAdd() {
    fmt.Println(Add(2, 3))
    // Output: 5
}
```

- `b.N` 由测试框架动态调整，循环体里只放要测的调用
- `// Output: 5` 注释是断言：实际输出与注释不符，测试失败

## 八、为什么要写测试

- 改代码有保障：跑一遍 `go test ./...`，全部通过即可放心
- 测试是最好的文档：看用例就知道函数怎么用、边界在哪
- 好测的代码通常是好设计：函数难测往往说明它职责太杂

**建议**：每写一个含逻辑的函数（不是简单打印），顺手写一个表驱动测试，长期受益。

---

## 新手常见坑

这一节的坑特点是不报错：测试悄悄没有运行，容易误以为全部通过。

| 现象 | 原因 | 解决 |
|------|------|------|
| `go test` 显示 `?   myapp/calc [no test files]` | 测试文件名不是 `_test.go` 结尾，go test 根本不认 | 文件名改成 `xxx_test.go`，和被测代码放同一目录 |
| 输出 `testing: warning: no tests to run` 后 PASS，或新版 Go 红字报 `Testadd has malformed name... [build failed]` | 测试函数 `Test` 后面跟了小写字母（如 `Testadd`），不算测试函数 | 规则是 Test 后首字符不能为小写（写成 `TestXxx` 大写开头只是惯例）；以 Go 1.27.3 实测为准：默认 vet 会直接让构建失败报 `[build failed]`，加 `-vet=off` 时才只是打印 warning 后 PASS——两种表现都是“没被识别”；用 `go test -v` 看清到底跑了谁 |
| 测试全绿，bug 还是上线了 | 只测了正常路径 | 边界（0、负数、空字符串、空切片）和错误路径才是 bug 高发区，用表驱动列全 |
| 两次运行结果时好时坏 | 测试之间共享状态、依赖执行顺序 | 每个测试独立：自己准备数据、自己清理，不碰共享变量 |

---

## 练习

1. 给你在上一节写的 `geometry` 包补上表驱动测试，覆盖正常值、零值、负数（负数宽高应该怎么处理？先想清楚行为，再写测试和实现）。
2. 写函数 `IsPalindrome(s string) bool` 判断回文串，先写测试用例（"aba"、""、"ab"、"中文文中"），再写实现，体验"测试先行"。
3. 用 `go test -cover` 看看你的测试覆盖率是多少。

<details>
<summary>点击查看答案</summary>

**1. 先做决策：负数/零宽高不是合法矩形，返回 error**，而不是悄悄返回 0；调用方需要能区分"面积恰好为 0"和"参数非法"：

```go
// geometry/rect.go
package geometry

import "fmt"

func RectArea(w, h float64) (float64, error) {
    if w <= 0 || h <= 0 {
        return 0, fmt.Errorf("宽高必须为正数，得到 %v 和 %v", w, h)
    }
    return w * h, nil
}
```

表驱动用例（正常、零、负、错误路径全占）：

```go
func TestRectArea(t *testing.T) {
    tests := []struct {
        name    string
        w, h    float64
        want    float64
        wantErr bool
    }{
        {"正常", 3, 4, 12, false},
        {"宽为零", 0, 4, 0, true},
        {"高为负", 3, -1, 0, true},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got, err := RectArea(tt.w, tt.h)
            if (err != nil) != tt.wantErr {
                t.Fatalf("err = %v, wantErr = %v", err, tt.wantErr)
            }
            if !tt.wantErr && got != tt.want {
                t.Errorf("RectArea(%v, %v) = %v，期望 %v", tt.w, tt.h, got, tt.want)
            }
        })
    }
}
```

**2. 双指针实现要点**：一头一尾两个下标往中间走，不相等就 false，碰头就是回文。**坑：字符串下标取的是字节**（2.2 节讲过），中文必须先转 `[]rune` 再比：

```go
func IsPalindrome(s string) bool {
    r := []rune(s)
    for i, j := 0, len(r)-1; i < j; i, j = i+1, j-1 {
        if r[i] != r[j] {
            return false
        }
    }
    return true
}
```

空串边界：`len("")-1 = -1`，循环一次都不跑，直接返回 true——**空串算回文**。先在用例表里写 `{"", true}` 把这个行为钉死：

```go
tests := []struct {
    in   string
    want bool
}{
    {"aba", true},
    {"", true},          // 边界：空串视为回文，用测试钉死
    {"ab", false},
    {"中文文中", true},
}
```

**3.** `go test -cover` 会输出类似 `coverage: 78.6% of statements`。它只统计语句覆盖，不必追求 100%，重点放在**分支和边界**上。

</details>

## 本节小结

- 测试零配置：`xxx_test.go` 文件 + `TestXxx(t *testing.T)` 函数 + `go test`，标准库全搞定
- 表驱动是 Go 招牌：用例进表格、`t.Run` 子测试独立报告，加用例只加一行
- `t.Errorf` 记错继续跑、`t.Fatalf` 记错立刻停；边界和错误路径才是 bug 高发区
- 静默不运行的常见原因：文件名不带 `_test.go`、`Test` 后首字符为小写——怀疑时用 `go test -v` 验证

下一节：[6.3 常用标准库速览](03-stdlib.md)
