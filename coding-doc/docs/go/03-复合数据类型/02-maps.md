# 3.2 map 映射

> 一句话：用 map 存“键 → 值”对，按键秒查，学会增删改查、遍历、计数和去重。

## 知识点 1：创建 map

- 类型写法 `map[键类型]值类型`；键必须是可比较类型（字符串、数字、布尔等），切片、map、函数不能当键
- `make(map[K]V)` 创建空 map；字面量创建并初始化；`var m map[K]V` 得到的是 nil map（只能读，不能写）

```go
package main

import "fmt"

func main() {
	a := make(map[string]int)
	a["张三"] = 90

	b := map[string]int{
		"张三": 90,
		"李四": 85, // 多行写时，最后一项也要有逗号
	}

	var c map[string]int // nil map

	fmt.Println(a, len(a))
	fmt.Println(b, len(b))
	fmt.Println(c == nil, len(c), c["任何键"]) // nil map 可以读
}
```

运行结果：

```text
map[张三:90] 1
map[张三:90 李四:85] 2
true 0 0
```

`fmt` 打印 map 时会按键排序，所以输出稳定。

## 知识点 2：增删改查

- 增和改是同一个写法 `m[k] = v`：键不存在就新增，存在就覆盖
- 查 `m[k]`：键不存在时返回值类型的零值，**不会报错**
- 删 `delete(m, k)`：键不存在也不报错
- `len(m)` 是键值对个数

```go
package main

import "fmt"

func main() {
	scores := make(map[string]int)

	scores["张三"] = 90 // 增
	scores["李四"] = 85
	scores["张三"] = 95 // 改
	fmt.Println(scores["张三"], len(scores))

	delete(scores, "李四") // 删
	delete(scores, "路人") // 删不存在的键：什么也不发生
	fmt.Println(scores, len(scores))

	fmt.Println(scores["路人"]) // 查不存在的键：得到零值 0
}
```

运行结果：

```text
95 2
map[张三:95] 1
0
```

## 知识点 3：comma-ok——区分“没有这个键”和“值恰好是零值”

`v, ok := m[k]`：`ok` 为 `true` 表示键存在。常和 `if` 的初始化语句连用。

```go
package main

import "fmt"

func main() {
	scores := map[string]int{"张三": 90, "小明": 0}

	fmt.Println(scores["小明"], scores["路人"]) // 都是 0，分不清

	v, ok := scores["小明"]
	fmt.Println(v, ok) // 有这个人，成绩就是 0

	if v, ok := scores["路人"]; ok {
		fmt.Println("找到了", v)
	} else {
		fmt.Println("查无此人")
	}
}
```

运行结果：

```text
0 0
0 true
查无此人
```

## 知识点 4：遍历——顺序是随机的

- `for k, v := range m` 遍历键值；`for k := range m` 只要键
- Go 故意打乱遍历顺序，**不能依赖**它；需要稳定输出时，先把键取出来排序
- `slices.Sorted(maps.Keys(m))` 一行搞定（Go 1.23+）

```go
package main

import (
	"fmt"
	"maps"
	"slices"
)

func main() {
	scores := map[string]int{"张三": 90, "李四": 85, "王五": 78}

	// 顺序每次运行可能不同
	for name, score := range scores {
		fmt.Println(name, score)
	}

	fmt.Println("--- 按键排序后遍历 ---")
	for _, name := range slices.Sorted(maps.Keys(scores)) {
		fmt.Println(name, scores[name])
	}
}
```

运行结果（上半部分顺序每次可能不同）：

```text
张三 90
李四 85
王五 78
--- 按键排序后遍历 ---
张三 90
李四 85
王五 78
```

Go 1.21 及更早没有 `maps.Keys` 的这个用法，写成三步：收集键到切片 → `slices.Sort` → 按序取值。

## 知识点 5：用 map 做计数和分组

键不存在时 `m[k]` 返回零值，所以计数可以直接 `m[k]++`；值是切片时，`append` 同样能直接用。

```go
package main

import "fmt"

func main() {
	words := []string{"go", "java", "go", "python", "go", "java"}

	count := make(map[string]int)
	for _, w := range words {
		count[w]++
	}
	fmt.Println(count)

	// 按首字母分组：值是切片
	groups := make(map[byte][]string)
	for _, w := range words {
		groups[w[0]] = append(groups[w[0]], w)
	}
	fmt.Println(groups['g'], groups['j'], groups['p'])
}
```

运行结果：

```text
map[go:3 java:2 python:1]
[go go go] [java java] [python]
```

## 知识点 6：用 map 实现集合（去重）

Go 没有内置集合类型。用 `map[T]struct{}`（空结构体不占内存）或 `map[T]bool` 表示：键存在就是“在集合里”。

```go
package main

import "fmt"

func main() {
	nums := []int{3, 1, 3, 2, 1, 3}

	set := make(map[int]struct{})
	for _, n := range nums {
		set[n] = struct{}{}
	}

	_, has2 := set[2]
	_, has9 := set[9]
	fmt.Println(len(set), has2, has9)
}
```

运行结果：

```text
3 true false
```

## 知识点 7：值是结构体时不能直接改字段

`m[k]` 取出来的是一份拷贝，Go 不允许对拷贝的字段赋值。做法：取出来改完再放回去（结构体见 3.3）。

```go
package main

import "fmt"

type Student struct {
	Name string
	Age  int
}

func main() {
	m := map[string]Student{"a": {Name: "张三", Age: 18}}

	s := m["a"] // 取出拷贝
	s.Age++     // 改拷贝
	m["a"] = s  // 放回去
	fmt.Println(m["a"])
}
```

运行结果：

```text
{张三 19}
```

如果值改用指针 `map[string]*Student`，就能直接 `m["a"].Age++`（见 3.4）。

## 知识点 8：map 是共享的；clear 与 maps 包

- map 赋值、传参不复制数据，多个变量指向同一份，函数里改了外面能看到
- `clear(m)` 清空所有键值（Go 1.21+）
- `maps.Clone(m)` 得到独立副本（Go 1.21+）

```go
package main

import (
	"fmt"
	"maps"
)

func addOne(m map[string]int) {
	m["new"] = 1 // 改的是同一份数据
}

func main() {
	m1 := map[string]int{"a": 1}
	m2 := m1
	m2["a"] = 100
	addOne(m1)
	fmt.Println(m1)

	m3 := maps.Clone(m1) // 独立副本
	m3["a"] = -1
	fmt.Println(m1["a"], m3["a"])

	clear(m1)
	fmt.Println(len(m1), len(m3))
}
```

运行结果：

```text
map[a:100 new:1]
100 -1
0 2
```

:::warning
map 不是并发安全的：多个 goroutine 同时读写同一个 map 会崩溃，需要加锁（5.3 讲）。
:::

## 常见错误

**1. 往 nil map 里写入**

```go
package main

func main() {
	var m map[string]int
	m["a"] = 1
}
```

报错：

```text
panic: assignment to entry in nil map
```

✅ 先初始化：`m := make(map[string]int)`。

**2. 直接修改 map 里结构体的字段**

```go
package main

type Student struct{ Age int }

func main() {
	m := map[string]Student{"a": {Age: 18}}
	m["a"].Age = 19
}
```

报错：

```text
# command-line-arguments
./main.go:7:2: cannot assign to struct field m["a"].Age in map
```

✅ 取出整个结构体，改完再放回去（见知识点 7）。

**3. 用切片当键**

```go
package main

func main() {
	m := map[[]int]string{}
	_ = m
}
```

报错：

```text
# command-line-arguments
./main.go:4:11: invalid map key type []int
```

✅ 换成可比较的类型，比如字符串或数组 `[2]int`。

## 小结

- `map[K]V`：用前必须 `make` 或字面量初始化，nil map 只能读，写入会 panic
- 增改同一个写法 `m[k] = v`，删用 `delete`；查不存在的键返回零值，不报错
- 要区分“没有键”和“零值”，用 `v, ok := m[k]`
- 遍历顺序随机；要稳定输出就先排序键（`slices.Sorted(maps.Keys(m))`）
- 计数用 `m[k]++`，集合用 `map[T]struct{}`
- map 赋值、传参是共享的；独立副本用 `maps.Clone`，清空用 `clear`
- map 里的结构体值不能直接改字段；map 非并发安全

## 练习

1. 统计字符串 `"hello world"` 中每个字母出现的次数（忽略空格），按字母顺序打印。
2. 给定 `[]string{"a", "b", "a", "c", "b"}`，输出去重后的元素个数。
3. 写函数 `lookup(m map[string]int, k string) string`：键存在返回 `"找到 值"`，不存在返回 `"没有"`。

<details>
<summary>参考答案</summary>

```go
package main

import (
	"fmt"
	"maps"
	"slices"
)

func lookup(m map[string]int, k string) string {
	if v, ok := m[k]; ok {
		return fmt.Sprint("找到 ", v)
	}
	return "没有"
}

func main() {
	// 1
	count := make(map[rune]int)
	for _, ch := range "hello world" {
		if ch != ' ' {
			count[ch]++
		}
	}
	for _, ch := range slices.Sorted(maps.Keys(count)) {
		fmt.Printf("%c:%d ", ch, count[ch])
	}
	fmt.Println()

	// 2
	set := make(map[string]struct{})
	for _, s := range []string{"a", "b", "a", "c", "b"} {
		set[s] = struct{}{}
	}
	fmt.Println(len(set))

	// 3
	m := map[string]int{"a": 1}
	fmt.Println(lookup(m, "a"), lookup(m, "z"))
}
```

</details>
