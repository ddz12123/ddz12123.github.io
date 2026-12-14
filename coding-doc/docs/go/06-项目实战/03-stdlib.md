# 6.3 常用标准库速览

> 一句话：快速掌握日常开发最常用的 10 个 Go 标准库和它们的核心函数。

标准库开箱即用，无需 `go get`。记不住完整参数时去官方文档 [pkg.go.dev/std](https://pkg.go.dev/std) 查即可。

## 知识点 1：`fmt` 格式化输出与构造字符串

最常用：`Println`（换行打印）、`Printf`（按格式打印）、`Sprintf`（返回格式化字符串）、`Errorf`（返回格式化错误）。

```go
package main

import "fmt"

func main() {
	name, score := "小明", 95
	fmt.Println("成绩：", name, score)
	fmt.Printf("%s考了 %d 分\n", name, score)

	msg := fmt.Sprintf("user=%s,score=%d", name, score)
	fmt.Println(msg)

	err := fmt.Errorf("分数无效：%d", -1)
	fmt.Println(err)
}
```

运行结果：

```text
成绩： 小明 95
小明考了 95 分
user=小明,score=95
分数无效：-1
```

## 知识点 2：`strings` 字符串处理

最常用：`Contains`、`HasPrefix`、`Split`、`Join`、`ReplaceAll`、`TrimSpace`。

```go
package main

import (
	"fmt"
	"strings"
)

func main() {
	s := "  Hello, Go Go  "
	trimmed := strings.TrimSpace(s)
	fmt.Println(trimmed)
	fmt.Println(strings.Contains(trimmed, "Go"))
	fmt.Println(strings.HasPrefix(trimmed, "Hello"))
	fmt.Println(strings.ReplaceAll(trimmed, "Go", "World"))

	parts := strings.Split("a,b,c", ",")
	fmt.Println(parts)
	fmt.Println(strings.Join(parts, "-"))
}
```

运行结果：

```text
Hello, Go Go
true
true
Hello, World World
[a b c]
a-b-c
```

## 知识点 3：`strconv` 字符串与基本类型互转

最常用：`Atoi`、`Itoa`、`ParseFloat`、`FormatBool`。解析类函数都会返回 `error`，不要忽略。

```go
package main

import (
	"fmt"
	"strconv"
)

func main() {
	n, err := strconv.Atoi("42")
	fmt.Println(n, err)
	fmt.Println(strconv.Itoa(42))

	f, err := strconv.ParseFloat("3.14", 64)
	fmt.Println(f, err)
	fmt.Println(strconv.FormatBool(true))

	// 解析失败会返回 error
	_, err = strconv.Atoi("abc")
	fmt.Println(err)
}
```

运行结果：

```text
42 <nil>
42
3.14 <nil>
true
strconv.Atoi: parsing "abc": invalid syntax
```

## 知识点 4：`time` 时间与时长

Go 不用 `yyyy-MM-dd`，而是用参考时间 `2006-01-02 15:04:05`（美式记法 1 月 2 日 3 点 4 分 5 秒 2006 年）作为格式模板。常用：`time.Date` / `time.Now`、`Format`、`Parse`、`Add` / `Sub`（返回 `time.Duration`）、`Since`。

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	// 固定时间，方便演示格式化
	t := time.Date(2026, 6, 1, 9, 30, 0, 0, time.UTC)
	fmt.Println(t.Format("2006-01-02 15:04:05"))

	// 按同样模板解析字符串
	parsed, err := time.Parse("2006-01-02", "2026-06-05")
	fmt.Println(parsed.Format("2006年01月02日"), err)

	// Duration 计算
	later := t.Add(2*time.Hour + 30*time.Minute)
	fmt.Println(later.Sub(t))

	// 计时：Since 返回从 start 到现在的 Duration
	start := time.Now()
	time.Sleep(20 * time.Millisecond)
	fmt.Println("已耗时 > 0:", time.Since(start) > 0)
}
```

运行结果：

```text
2026-06-01 09:30:00
2026年06月05日 <nil>
2h30m0s
已耗时 > 0: true
```

## 知识点 5：`os` 与 `path/filepath` 文件、环境变量与参数

最常用：`os.WriteFile`、`os.ReadFile`、`os.MkdirTemp`（或 `os.CreateTemp`）、`os.Getenv`、`os.Args`、`filepath.Join`（自动适配各系统路径分隔符）。

```go
package main

import (
	"fmt"
	"os"
	"path/filepath"
)

func main() {
	// 临时目录，用完自动删，不污染当前目录
	dir, err := os.MkdirTemp("", "demo-*")
	if err != nil {
		panic(err)
	}
	defer os.RemoveAll(dir)

	path := filepath.Join(dir, "hello.txt")
	if err := os.WriteFile(path, []byte("你好 Go"), 0644); err != nil {
		panic(err)
	}
	data, err := os.ReadFile(path)
	if err != nil {
		panic(err)
	}

	fmt.Println("文件内容:", string(data))
	fmt.Println("环境变量:", os.Getenv("APP_ENV"))
	fmt.Println("命令行参数:", os.Args[1:]) // os.Args[0] 是程序本身路径
}
```

带环境变量和参数运行（PowerShell 用 `$env:APP_ENV="dev"; go run . hello world`；macOS / Linux 用 `APP_ENV=dev go run . hello world`）：

```text
文件内容: 你好 Go
环境变量: dev
命令行参数: [hello world]
```

:::note
`os.Exit(1)` 会立刻退出进程，`defer` 不会执行；有清理逻辑时优先用 `return` 把错误交回 `main`。
:::

## 知识点 6：`bufio` 按行读取

`bufio.NewScanner` 默认按行切分，适合读文本流（文件、`os.Stdin` 或 `strings.NewReader`）。循环结束后记得检查 `scanner.Err()`。

```go
package main

import (
	"bufio"
	"fmt"
	"strings"
)

func main() {
	input := "第一行\n第二行\n第三行"
	scanner := bufio.NewScanner(strings.NewReader(input))

	lineNo := 1
	for scanner.Scan() {
		fmt.Printf("%d: %s\n", lineNo, scanner.Text())
		lineNo++
	}
	if err := scanner.Err(); err != nil {
		fmt.Println("读取出错:", err)
	}
}
```

运行结果：

```text
1: 第一行
2: 第二行
3: 第三行
```

## 知识点 7：`encoding/json` 序列化与反序列化

最常用：`Marshal`（转紧凑 JSON）、`MarshalIndent`（带缩进）、`Unmarshal`（JSON 转回结构体，**必须传指针**）。字段标签（struct tag）如 `` `json:"email,omitempty"` `` 可指定键名并在零值时省略该字段。

```go
package main

import (
	"encoding/json"
	"fmt"
)

type User struct {
	Name  string `json:"name"`
	Age   int    `json:"age"`
	Email string `json:"email,omitempty"` // 零值时省略
}

func main() {
	u := User{Name: "张三", Age: 18}
	data, err := json.Marshal(u)
	fmt.Println(string(data), err)

	pretty, _ := json.MarshalIndent(u, "", "  ")
	fmt.Println(string(pretty))

	raw := `{"name":"李四","age":25}`
	var u2 User
	if err := json.Unmarshal([]byte(raw), &u2); err != nil {
		panic(err)
	}
	fmt.Printf("%+v\n", u2)
}
```

运行结果：

```text
{"name":"张三","age":18} <nil>
{
  "name": "张三",
  "age": 18
}
{Name:李四 Age:25 Email:}
```

## 知识点 8：`net/http` 写处理函数与发请求

下面用标准库 `net/http/httptest` 的 `NewServer` 在本地起临时服务，再用 `http.Get` 请求它——不依赖外网，输出完全确定：

```go
package main

import (
	"fmt"
	"io"
	"net/http"
	"net/http/httptest"
)

func main() {
	// 用 httptest 在本地起一个临时服务，不依赖外网
	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Hello, %s!", r.URL.Path)
	}))
	defer srv.Close()

	resp, err := http.Get(srv.URL + "/go")
	if err != nil {
		fmt.Println("请求失败:", err)
		return
	}
	defer resp.Body.Close() // 别忘关闭响应体

	body, err := io.ReadAll(resp.Body)
	if err != nil {
		fmt.Println("读取失败:", err)
		return
	}
	fmt.Println("状态码:", resp.StatusCode)
	fmt.Println("响应体:", string(body))
}
```

运行结果：

```text
状态码: 200
响应体: Hello, /go!
```

:::tip
真实服务用 `http.ListenAndServe(":8080", nil)` 监听端口；生产客户端建议用 `&http.Client{Timeout: 2 * time.Second}` 设置超时，并在判断 `err` 后继续检查 `resp.StatusCode`（服务端返回 404/500 时 `err` 仍是 `nil`）。
:::

## 知识点 9：`slices` 与 `maps`（Go 1.21+ / 1.23+）

- `slices.Sort`、`slices.Contains`、`slices.BinarySearch`、`maps.Clone`：Go 1.21+。
- `maps.Keys`（返回迭代器）与 `slices.Sorted`：Go 1.23+。

```go
package main

import (
	"fmt"
	"maps"
	"slices"
)

func main() {
	nums := []int{5, 1, 4, 2}
	slices.Sort(nums) // Go 1.21+
	fmt.Println("排序后:", nums)
	fmt.Println("包含 4:", slices.Contains(nums, 4))
	idx, found := slices.BinarySearch(nums, 4)
	fmt.Println("二分查找 4:", idx, found)

	scores := map[string]int{"小明": 90, "小红": 95}
	cp := maps.Clone(scores) // Go 1.21+：拷贝一份，改副本不影响原 map
	cp["小刚"] = 80
	// maps.Keys 返回迭代器（Go 1.23+），用 slices.Sorted 收集并排序
	fmt.Println("原 map 键:", slices.Sorted(maps.Keys(scores)))
	fmt.Println("副本键:", slices.Sorted(maps.Keys(cp)))
}
```

运行结果：

```text
排序后: [1 2 4 5]
包含 4: true
二分查找 4: 2 true
原 map 键: [小明 小红]
副本键: [小刚 小明 小红]
```

## 知识点 10：`log/slog` 结构化日志（Go 1.21+）

带级别和键值对的日志库，默认支持文本（`NewTextHandler`）和 JSON（`NewJSONHandler`）两种输出。

```go
package main

import (
	"log/slog"
	"os"
)

func main() {
	// Go 1.21+ 结构化日志，也可以换成 slog.NewJSONHandler
	logger := slog.New(slog.NewTextHandler(os.Stdout, nil))
	logger.Info("用户登录", "user", "小明", "age", 18)
	logger.Warn("重试请求", "attempt", 2)
}
```

运行结果（`time` 字段随运行时刻变化）：

```text
time=2026-12-14T14:08:02.964+08:00 level=INFO msg=用户登录 user=小明 age=18
time=2026-12-14T14:08:03.023+08:00 level=WARN msg=重试请求 attempt=2
```

## 常见错误

**1. `time.Format` 写成 `yyyy-MM-dd`**

❌ `t.Format("yyyy-MM-dd")` 会把不认识的字母原样输出：

```text
yyyy-MM-dd
```

✅ 用参考时间片段：`t.Format("2006-01-02")`。

**2. `json.Unmarshal` 漏传指针 `&`**

❌ 下面漏写了 `&`：

```go
err := json.Unmarshal([]byte(`{"name":"李四","age":25}`), u)
```

```text
json: Unmarshal(non-pointer main.User)
{Name: Age:0}
```

✅ 传指针 `&u`，并检查返回的 `err`。

**3. JSON 结构体字段首字母小写**

❌ 下面字段是未导出的，序列化时会静默忽略，不报错：

```go
type User struct {
	name string `json:"name"`
}
```

```text
{}
```

✅ 字段名首字母大写：`Name string`。

## 小结

- 字符串与类型转换：`fmt` 格式化，`strings` 拆拼替换，`strconv` 数字字符串互转。
- 时间与文件：`time` 用 `2006-01-02 15:04:05` 模板；`os` + `filepath.Join` 读写文件；`bufio.NewScanner` 按行读取。
- 数据与网络：`encoding/json` 记得字段大写和传指针 `&`；`net/http` 记得 `defer resp.Body.Close()` 并检查 `resp.StatusCode`。
- 现代工具：`slices` / `maps`（Go 1.21+ / 1.23+）简化切片与映射操作，`log/slog`（Go 1.21+）输出结构化日志。
- 记不住参数时查 [pkg.go.dev/std](https://pkg.go.dev/std)。

## 练习

1. 定义结构体 `Book`（含 `Title`、`Pages` 和 JSON tag），序列化为 JSON 后再反序列化回来，打印两者是否相等。
2. 用 `bufio.NewScanner` 按行读取 `"小明,90\n小红,95\n小刚,80"`，配合 `strings.Split` 和 `strconv.Atoi` 算出总分。

<details>
<summary>参考答案</summary>

```go
// 练习 1
package main

import (
	"encoding/json"
	"fmt"
)

type Book struct {
	Title string `json:"title"`
	Pages int    `json:"pages"`
}

func main() {
	b1 := Book{Title: "Go 入门", Pages: 200}
	data, err := json.Marshal(b1)
	if err != nil {
		panic(err)
	}
	var b2 Book
	if err := json.Unmarshal(data, &b2); err != nil {
		panic(err)
	}
	fmt.Println(string(data), b1 == b2) // {"title":"Go 入门","pages":200} true
}
```

```go
// 练习 2
package main

import (
	"bufio"
	"fmt"
	"strconv"
	"strings"
)

func main() {
	scanner := bufio.NewScanner(strings.NewReader("小明,90\n小红,95\n小刚,80"))
	total := 0
	for scanner.Scan() {
		parts := strings.Split(scanner.Text(), ",")
		n, err := strconv.Atoi(parts[1])
		if err != nil {
			panic(err)
		}
		total += n
	}
	if err := scanner.Err(); err != nil {
		panic(err)
	}
	fmt.Println("总分:", total) // 总分: 265
}
```

</details>
