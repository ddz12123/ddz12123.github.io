# 3.3 结构体

结构体是用 `type` 定义的复合类型，把若干字段（名称 + 类型）打包成一个值；字段类型可以各不相同，由编译器检查。

## 定义结构体

```go
type Student struct {
    Name  string
    Age   int
    Score float64
}
```

- `type` 定义一个新类型，从此 `Student` 和 `int`、`string` 一样是合法类型：能声明变量、当函数参数、塞进切片和 map
- 大括号里每行是"字段名 + 字段类型"，名字在前、类型在后（和 2.1 的变量声明同一个方向）
- `Name`、`Age`、`Score` 叫**字段**（field）

> Go 没有 class。结构体存数据，第四章的方法绑行为、接口做抽象，三样合起来覆盖面向对象的核心能力。

定义完就能用：

```go
var s Student        // Student 已是合法类型
s.Name = "张三"
fmt.Println(s.Name)  // 张三
```

## 创建实例

```go
// 方式 1：字段名初始化
s1 := Student{
    Name:  "张三",
    Age:   18,
    Score: 92.5,       // 换行写时最后一行的逗号不能少
}

// 方式 2：只给部分字段
s2 := Student{Name: "李四"}     // Age=0, Score=0
fmt.Printf("%+v\n", s2)         // {Name:李四 Age:0 Score:0}

// 方式 3：零值结构体
var s3 Student                  // 所有字段都是各自的零值
s3.Name = "王五"

// 方式 4：按顺序初始化
s4 := Student{"赵六", 20, 88.0}
```

| 写法 | 说明 |
|------|------|
| `Student{Name: "张三", Age: 18}` | **字段名初始化（推荐）**：清晰，字段顺序随意，少几个也行 |
| `Student{Name: "李四"}` | 只给部分字段，其余自动零值 |
| `var s Student` | 零值结构体，之后逐个赋值 |
| `Student{"赵六", 20, 88.0}` | 按顺序初始化（不推荐：字段一多必错位） |

没写的字段自动零值。

> **结构体本身没有 nil 问题**：`var s3 Student` 直接可用，每个字段都是零值——对比 3.2 的 nil map 陷阱。但字段里若有 map、切片头、指针，它们仍然是 nil——结构体零值直接往其 map 字段写入照样 panic `assignment to entry in nil map`，要先 `make` 初始化。按顺序初始化必须写全字段、顺序正确，少写报 `too few values in struct literal`。

## 访问字段

| 操作 | 语法 | 说明 |
|------|------|------|
| 读字段 | `s.Name` | 点号访问 |
| 改字段 | `s.Score = 95.0` | 直接赋值 |
| 调试打印 | `fmt.Printf("%+v\n", s)` | 带字段名打印整个结构体 |

```go
s := Student{Name: "张三", Age: 18, Score: 92.5}

fmt.Println(s.Name)      // 张三
s.Score = 95.0           // 直接赋值修改

fmt.Printf("%+v\n", s)   // {Name:张三 Age:18 Score:95}
fmt.Printf("%v\n", s)    // {张三 18 95} —— 不带字段名
```

- `%+v` 带字段名，`%v` 只打值；字段一多，用 `%+v` 才分得清谁是谁
- 访问写错字段名是**编译错误**（如 `s.Nmae undefined`）。对比 map 拼错键默默返回零值——结构体的手误在编译期就被发现

## 结构体是值类型

不同复合类型的赋值/传参行为不同：

| 类型 | 赋值/传参行为 |
|------|--------------|
| int、float64、string、bool、数组 | **复制**，各改各的 |
| **结构体** | **整体复制（浅拷贝）**：标量字段独立，但切片/map/指针字段复制的是头部或指针，仍共享指向的数据 |
| 切片、map | **共享**底层数据，一改都变 |

赋值复制：

```go
a := Student{Name: "张三", Age: 18}
b := a              // 把 a 完整拷贝一份，两块独立内存
b.Name = "李四"
fmt.Println(a.Name) // 张三 —— a 不受影响
```

传参也是复制，函数改不动原件：

```go
func birthday(s Student) {
    s.Age++             // 改的是拷贝
}

func main() {
    s := Student{Name: "张三", Age: 18}
    birthday(s)
    fmt.Println(s.Age)  // 18 —— 没变，且不报错
}
```

要让函数修改原结构体，传**指针**（原理 3.4 彻底讲透，此处先记写法）：

```go
func birthday(s *Student) {   // *Student：接收"指向 Student 的指针"
    s.Age++                   // 通过指针改到原件
}

func main() {
    s := Student{Name: "张三", Age: 18}
    birthday(&s)              // &s：取 s 的地址传过去
    fmt.Println(s.Age)        // 19 —— 变了
}
```

这个值语义还会影响 for range 遍历（见下文）。

## 结构体嵌套：具名与匿名嵌入

| 写法 | 含义 |
|------|------|
| `Addr Address` | 具名嵌套：字段的类型是另一个结构体 |
| `Person`（只写类型，不写字段名） | **匿名嵌入（embedding）**：被嵌入类型的字段"提升"到外层 |

具名嵌套：

```go
type Address struct {
    City   string
    Street string
}

type Person struct {
    Name string
    Age  int
    Addr Address       // 字段类型是另一个结构体
}

p := Person{
    Name: "张三",
    Age:  18,
    Addr: Address{
        City:   "北京",
        Street: "中关村大街",
    },
}

fmt.Println(p.Addr.City)   // 北京 —— 点号一路点下去
```

匿名嵌入：

```go
type Person struct {
    Name string
    Age  int
}

type Employee struct {
    Person          // 匿名嵌入：只写类型
    Company string
}

e := Employee{
    Person:  Person{Name: "张三", Age: 25},
    Company: "某大厂",
}

fmt.Println(e.Name)          // 张三 —— Person 的字段"提升"到了外层，直接点
fmt.Println(e.Person.Name)   // 写全也行，同一个东西
```

> 嵌入的效果类似继承，但 Go 官方称之为**组合（composition）**：Employee 不是"是一种 Person"，而是"内含一个 Person"。**组合优于继承**是 Go 的核心哲学，第四章讲方法时会大量使用。

## 实战主力阵型：结构体 + 切片 + map

| 写法 | 含义 |
|------|------|
| `[]Student` | 结构体切片：字面量里类型可省略，直接写 `{}` |
| `map[string]Student` | 值为结构体的 map：按键直查 |

```go
type Student struct {
    Name  string
    Score float64
}

// 结构体切片：学生列表
students := []Student{
    {Name: "张三", Score: 92},
    {Name: "李四", Score: 78},
    {Name: "王五", Score: 85},
}

// 遍历筛选
for _, s := range students {
    if s.Score >= 80 {
        fmt.Println(s.Name, "优良")
    }
}

// map 值是结构体：按 ID 直查
idMap := map[string]Student{
    "1001": {Name: "张三", Score: 92},
}
```

> **for range 改结构体切片，改不动原数据**。range 变量 s 是每个元素的**拷贝**（值语义）：
>
> ```go
> for _, s := range students {
>     s.Score = 100        // 毫无效果
> }
> fmt.Println(students[0].Score)   // 还是 92
>
> for i := range students {
>     students[i].Score = 100   // 通过下标直达原件
> }
> ```

## 匿名结构体（认识即可）

```go
point := struct {      // 只写结构体形状，不起类型名
    X, Y int
}{X: 10, Y: 20}

fmt.Println(point.X)   // 10
```

只用一次、不值得起名的临时结构；写测试用例时很常见（第六章见），现在认得出来即可。

## 字段可见性：首字母大小写

2.1 的规则在结构体字段上同样生效：**字段首字母大写才对其他包可见**。

| 字段 | 可见性 |
|------|--------|
| `Name string` | 其他包能访问 |
| `email string` | 只有本包能访问 |

```go
type User struct {
    Name  string    // 其他包能访问
    email string    // 只有本包能访问
}
```

> JSON 序列化库在"其他包"里：**小写字段它看不见，转 JSON 时会静默丢失**（第六章细讲）。实战中结构体字段几乎都大写开头。

## 常用操作速查

| 需求 | 写法 |
|------|------|
| 定义结构体 | `type Student struct { Name string }` |
| 创建（推荐） | `s := Student{Name: "张三"}` |
| 零值创建 | `var s Student` |
| 读 / 写字段 | `s.Name` / `s.Name = "李四"` |
| 调试打印 | `fmt.Printf("%+v\n", s)` |
| 函数修改原结构体 | 参数 `*Student`，调用传 `&s` |
| 匿名嵌入 | `type Employee struct { Person }` |
| 修改切片元素的字段 | `students[i].Score = 100` |

## 新手常见坑

| 现象 | 原因 | 解决 |
|------|------|------|
| `s.Nmae undefined (type Student has no field or method Nmae)` | 字段名拼错，编译器当场发现 | 改正拼写 |
| `syntax error: unexpected newline in composite literal; possibly missing comma or }` | 多行初始化最后一行漏了逗号 | 补上逗号 |
| `too few values in struct literal` | 按顺序初始化时少给了字段 | 改用字段名初始化 |
| 函数里改了结构体，外面没变 | 值类型传参是拷贝 | 参数改 `*Student`，调用传 `&s` |
| for range 里改字段不生效 | range 变量是元素拷贝 | 用下标 `students[i].X = ...` |
| JSON 转出来少字段 | 字段首字母小写，外部包看不见 | 字段大写开头，配 json 标签（第六章细讲） |

## 本节小结

- `type Name struct {...}` 定义新类型；字段名+类型，首字母大写才对外可见
- 创建首选**字段名初始化**；`var s Student` 零值直接可用，没有 nil 陷阱
- 点号访问字段，拼错是编译错误（优于 map）；`%+v` 调试打印
- **结构体是值类型**：赋值/传参/range 变量全是拷贝——切片 map 共享、结构体复制
- 函数要修改原结构体：传 `*Student`，调用时 `&s`（3.4 讲透原理）
- 嵌套用字段名，**匿名嵌入**实现字段提升——Go 的组合哲学
- 实战主力：`[]Student` 和 `map[string]Student`
