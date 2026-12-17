# 4.2 map 映射

`map[键类型]值类型` 按键值对存数据，按键秒查。**键必须是可比较类型**（字符串、数字、布尔等；切片、map、函数不能当键）。

## 1. 创建与增删改查

- 用前**必须**用 `make` 或字面量初始化：`var m map[K]V` 得到的是 `nil` map，**只能读、一写就 panic**；
- `m[k] = v` 有则改、无则增；`delete(m, k)` 键不存在也不报错；
- 查不存在的键返回**零值**，不报错。要区分“没有这个键”和“值恰好是零值”，用 **`v, ok := m[k]`**（comma-ok 写法）：

```go
package main

import "fmt"

func main() {
	scores := map[string]int{
		"张三": 90,
		"小明": 0, // 末尾逗号不能少
	}
	scores["李四"] = 85    // 增
	scores["张三"] = 95    // 改
	delete(scores, "路人") // 不存在也不报错

	fmt.Println("小明:", scores["小明"], "路人:", scores["路人"]) // 都是 0，分不清！

	if v, ok := scores["小明"]; ok {
		fmt.Println("找到小明，分数:", v)
	}
	if _, ok := scores["路人"]; !ok {
		fmt.Println("查无此人")
	}
}
```

预期输出：

```text
小明: 0 路人: 0
找到小明，分数: 0
查无此人
```

## 2. 遍历（顺序是随机的）

Go 故意打乱 map 的遍历顺序。需要固定顺序时，先把键取出来排序（`slices.Sorted(maps.Keys(m))` 需 Go 1.23+）：

```go
package main

import (
	"fmt"
	"maps"
	"slices"
)

func main() {
	scores := map[string]int{"张三": 90, "李四": 85, "王五": 78}

	for _, name := range slices.Sorted(maps.Keys(scores)) {
		fmt.Println(name, scores[name])
	}
}
```

预期输出：

```text
张三 90
李四 85
王五 78
```

## 3. 三个高频套路：计数、分组、去重

因为不存在的键返回零值，计数可以直接 `count[w]++`，分组可以直接 `append`；Go 没有内置集合（set），习惯用 `map[T]struct{}`（空结构体不占内存）：

```go
package main

import "fmt"

func main() {
	words := []string{"go", "java", "go", "python", "go"}

	// 1. 计数
	count := make(map[string]int)
	for _, w := range words {
		count[w]++
	}
	fmt.Println("计数:", count)

	// 2. 分组
	groups := make(map[byte][]string)
	for _, w := range words {
		groups[w[0]] = append(groups[w[0]], w)
	}
	fmt.Println("g组:", groups['g'])

	// 3. 去重（集合）
	set := make(map[string]struct{})
	for _, w := range words {
		set[w] = struct{}{}
	}
	_, hasGo := set["go"]
	fmt.Println("种类数:", len(set), "有go吗:", hasGo)
}
```

预期输出：

```text
计数: map[go:3 java:1 python:1]
g组: [go go go]
种类数: 3 有go吗: true
```

## 4. 共享引用、`clear` 与 `maps.Clone`

和切片一样，map 赋值和传参**共享同一份数据**。需要独立副本用 `maps.Clone(m)`，清空用 `clear(m)`（Go 1.21+）。

> **并发警告**：普通 map 不是并发安全的，多个 goroutine 同时读写会直接崩溃，需要加锁（见 7.3）。

## 常见报错速查

| 错误写法 | 报错 | 改法 |
| --- | --- | --- |
| `var m map[string]int; m["a"] = 1` | `panic: assignment to entry in nil map` | 先用 `make(map[string]int)` 初始化 |
| `map[[]int]string{}` | `invalid map key type []int` | 键换用可比较类型（如 `string`） |

## 本节小结

- `map[K]V` 写入前必须 `make` 或字面量初始化；
- 区分“没有键”与“零值”用 `v, ok := m[k]`；
- 遍历顺序随机，要有序先 `slices.Sorted(maps.Keys(m))`；
- 计数 `m[k]++`，去重集合 `map[T]struct{}`；
- map 传参共享底层数据，克隆用 `maps.Clone`，清空用 `clear`。
