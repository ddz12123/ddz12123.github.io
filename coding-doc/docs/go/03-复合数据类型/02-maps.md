# 3.2 map 映射

map 是键值对集合：按键直接存取，键必须是可比较类型（字符串、数字、结构体等）。类似 Python 的 dict、Java 的 HashMap。写法统一为 `map[键类型]值类型`。

## 声明与创建

| 写法 | 结果 | 说明 |
|------|------|------|
| `m := make(map[string]int)` | 空 map，可写入 | 最常用 |
| `m := map[string]int{"张三": 90}` | 创建并初始化 | 一开始就有数据时用 |
| `var m map[string]int` | nil map | **只能读，写入会 panic** |

```go
scores := make(map[string]int)      // 空 map

scores2 := map[string]int{          // 字面量创建并初始化
    "张三": 90,
    "李四": 85,     // 换行写时，最后一项后面的逗号必须有
}
fmt.Println(len(scores2))           // 2
```

> **nil map 不能写入**。nil 切片可以直接 append（见 3.1），map 没有对应规则：
>
> ```go
> var m map[string]int    // 只声明不初始化 → m 是 nil
> m["a"] = 1              // 错误示例：panic: assignment to entry in nil map
> ```
>
> 规则：**map 用前必须 make 或字面量初始化**；nil map 只能读（读到零值）。

## 增删改查

**键不存在就新增，存在就覆盖**——增和改是同一个语法，没有单独的新增写法。

| 操作 | 语法 | 说明 |
|------|------|------|
| 增 / 改 | `m[k] = v` | 同一个语法 |
| 查 | `v := m[k]` | 键不存在返回零值 |
| 删 | `delete(m, k)` | 删不存在的键**静默无事**，不报错 |
| 数量 | `len(m)` | 键值对个数 |

```go
scores := make(map[string]int)

scores["张三"] = 90           // 增
scores["李四"] = 85           // 增
scores["张三"] = 95           // 改：覆盖成 95

fmt.Println(scores["张三"])   // 95

delete(scores, "李四")        // 删：内置 delete 函数
fmt.Println(len(scores))      // 1
```

## 查不存在的键：comma ok

查不存在的键**不报错**，返回值类型的零值——和 Python 抛 KeyError 相反。但这带来歧义：查到 0，是"考了 0 分"还是"查无此人"？comma ok 用来消除歧义：多接一个 bool，键存在为 true。

| 写法 | 结果 |
|------|------|
| `v := m[k]` | 键不存在时 v 是零值，"0 分"和"查无此人"分不开 |
| `v, ok := m[k]` | 多接一个 bool，键是否存在一清二楚 |

```go
scores := map[string]int{"张三": 90}

fmt.Println(scores["路人甲"])   // 0 —— 不报错，返回值类型的零值

score, ok := scores["张三"]
if ok {
    fmt.Println("找到了，分数是", score)
} else {
    fmt.Println("查无此人")
}

// 配合 2.4 的 if 初始化语句，Go 程序员的惯用写法：
if score, ok := scores["张三"]; ok {
    fmt.Println("分数是", score)
}
```

使用时机：**"键不存在"和"值恰好是零值"需要区分时**用 comma ok；无所谓时（比如计数器）直接取。

## 遍历 map：顺序是随机的

还是 2.4 的 for range，两个变量这次是**键、值**：

| 写法 | 含义 |
|------|------|
| `for k, v := range m` | 同时取键和值 |
| `for k := range m` | 只取键 |

> **遍历顺序是随机的**：每次遍历（同一进程内多次遍历也会变）顺序都可能不同。这是 Go 故意的——防止写出依赖顺序的代码。

```go
scores := map[string]int{"张三": 90, "李四": 85, "王五": 78}

for name, score := range scores {
    fmt.Println(name, score)
}

for name := range scores {     // 只要键
    fmt.Println(name)
}
```

要按顺序输出，先把键收集成切片、排序，再按键取值——固定三步套路：

```go
import "slices"

keys := make([]string, 0, len(scores))
for k := range scores {
    keys = append(keys, k)
}
slices.Sort(keys)

for _, k := range keys {
    fmt.Println(k, scores[k])   // 按键的字典序输出
}
```

## 键和值的类型

### 值类型：任意类型都能装

`map[string]int` 里的 int 换成任何类型都行，类型从外往里读：

| 写法 | 含义 |
|------|------|
| `map[string][]string` | 值是切片 |
| `map[string]map[string]string` | 值是嵌套 map |
| `map[string]Student` | 值是结构体——实际项目最常见的形态，见下一节 |

```go
// 值是切片：一个人多个爱好
hobbies := map[string][]string{
    "张三": {"篮球", "编程"},
    "李四": {"阅读"},
}
hobbies["张三"] = append(hobbies["张三"], "游泳")

// 值是 map：嵌套
users := map[string]map[string]string{
    "u1001": {"name": "张三", "city": "北京"},
}
fmt.Println(users["u1001"]["name"])   // 张三
```

### 键类型：必须可比较

键的限制只有一条：**键必须是可比较的类型**（能跑 `==`）。string、int、bool、数组都行；**切片、map、函数不能当键**——它们不支持 `==`，编译报错 `invalid map key type`。

## 经典应用：计数器

```go
words := []string{"go", "python", "go", "java", "go", "python"}

counter := make(map[string]int)
for _, w := range words {
    counter[w]++      // 一行完成统计
}

fmt.Println(counter)  // map[go:3 java:1 python:2]
```

`counter[w]++` 第一次遇到新键也不会出错：键不存在 → 取到零值 0 → 加 1 → 存回。不用先判断"键在不在，不在先设 0"。

`fmt` 打印 map 时按字典序输出，这和 range 遍历的随机顺序是两回事。

## map 的赋值与传参：共享

和切片一样（3.1），map 赋值、传参**不复制数据**，两端指向同一份数据：

```go
m1 := map[string]int{"a": 1}
m2 := m1            // 指向同一份数据
m2["a"] = 100
fmt.Println(m1)     // map[a:100] —— m1 也变了
```

- 把 map 传进函数，函数内的修改外面全看得见
- 该特性与结构体（3.3）、指针（3.4）的语义会串成完整的图景

## 常用操作速查

| 需求 | 写法 |
|------|------|
| 创建空 map | `m := make(map[K]V)` |
| 创建并初始化 | `m := map[K]V{k1: v1}` |
| 增 / 改 | `m[k] = v` |
| 查（区分不存在） | `v, ok := m[k]` |
| 删 | `delete(m, k)` |
| 键值对个数 | `len(m)` |
| 遍历 | `for k, v := range m` |
| 有序遍历 | 收集键 → `slices.Sort` → 按序取值 |
| 计数 | `m[k]++` |

## 新手常见坑

| 现象 | 原因 | 解决 |
|------|------|------|
| `panic: assignment to entry in nil map` | 对只声明未初始化的 nil map 写入 | 先 `make(map[K]V)` 或字面量初始化 |
| 查不存在的键得到 0 / "" / false | 返回值类型的零值，不是 bug | 要区分就用 `v, ok := m[k]` |
| 每次运行遍历顺序不一样 | Go 故意打乱遍历顺序 | 收集键 → `slices.Sort` → 按序取值 |
| `invalid operation: m1 == m2` | map 之间不能比较 | 只能和 nil 比较 |
| `invalid map key type []int` | 切片、map、函数不能当键 | 改用可比较类型当键 |
| `syntax error: unexpected newline in composite literal; possibly missing comma or }` | 字面量换行写时最后一项漏了逗号 | 补上逗号 |

## 本节小结

- map 是键值对：`map[键类型]值类型`；**用前必须 make 或字面量初始化**，nil map 一写就 panic
- 增/改同一个语法 `m[k] = v`，删用 `delete(m, k)`
- **查不存在的键返回零值不报错**；要区分就用 comma ok：`if v, ok := m[k]; ok`
- 遍历顺序随机是故意的；要有序：收集键 → 排序 → 按序取
- 计数器 `counter[w]++` 是 map 最高频的实战套路
- map 赋值/传参共享数据；切片、map、函数不能当键
