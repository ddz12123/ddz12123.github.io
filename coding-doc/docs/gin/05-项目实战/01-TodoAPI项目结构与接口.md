# 5.1 Todo API：写接口

> 本节目标：把前面学的路由、绑定校验、统一响应、中间件全部组装起来，亲手写出一个完整的 Todo 接口服务（增删改查）。

## 一、项目与数据结构

新建项目（目录名随你，这里用 `todo-api`）：

```bash
mkdir todo-api
cd todo-api
go mod init todoapi
go get -u github.com/gin-gonic/gin
```

数据先放内存里（结构体切片），重启即清空——本章重点是接口长什么样，落数据库是连接 [Go 教程 GORM 章节](../../go/07-GORM数据库操作/01-gorm-intro.md) 的事。

```go
package main

import "github.com/gin-gonic/gin"

type Todo struct {
	ID    int    `json:"id"`
	Title string `json:"title"`
	Done  bool   `json:"done"`
}

type createReq struct {
	Title string `json:"title" binding:"required,min=1,max=100"`
}
```

## 二、统一响应（沿用第 3 章的 ok / fail）

```go
func ok(c *gin.Context, status int, data any) {
	c.JSON(status, gin.H{"code": 0, "message": "success", "data": data})
}

func fail(c *gin.Context, status int, code int, message string) {
	c.JSON(status, gin.H{"code": code, "message": message, "data": nil})
}
```

## 三、四个接口

先准备内存仓库（包级变量，简单直接）：

```go
var (
	todos  []Todo
	nextID = 1
)
```

然后是四个处理函数。**先看整体，再逐个拆**：

```go
// GET /api/v1/todos —— 列表
func listTodos(c *gin.Context) {
	if todos == nil {
		ok(c, 200, []Todo{})
		return
	}
	ok(c, 200, todos)
}

// POST /api/v1/todos —— 新建
func createTodo(c *gin.Context) {
	var in createReq
	if err := c.ShouldBindJSON(&in); err != nil {
		fail(c, 400, 40001, "参数不合法：title 必填且长度 1~100")
		return
	}
	todo := Todo{ID: nextID, Title: in.Title, Done: false}
	nextID++
	todos = append(todos, todo)
	ok(c, 201, todo)
}

// PUT /api/v1/todos/:id —— 更新（这里只更新 done 与 title）
func updateTodo(c *gin.Context) {
	id := c.Param("id")
	for i := range todos {
		if itoa(todos[i].ID) == id {
			var in struct {
				Title string `json:"title"`
				Done  *bool  `json:"done"`
			}
			if err := c.ShouldBindJSON(&in); err != nil {
				fail(c, 400, 40001, "参数不合法")
				return
			}
			if in.Title != "" {
				todos[i].Title = in.Title
			}
			if in.Done != nil {
				todos[i].Done = *in.Done
			}
			ok(c, 200, todos[i])
			return
		}
	}
	fail(c, 404, 40401, "待办不存在")
}

// DELETE /api/v1/todos/:id —— 删除
func deleteTodo(c *gin.Context) {
	id := c.Param("id")
	for i := range todos {
		if itoa(todos[i].ID) == id {
			todos = append(todos[:i], todos[i+1:]...)
			ok(c, 200, gin.H{"deleted": true})
			return
		}
	}
	fail(c, 404, 40401, "待办不存在")
}
```

> 说明两个小细节：
>
> 1. 更新接口里 `Done` 用 `*bool` 指针字段：JSON 没传 `done` 时它是 `nil`（表示"不改"），传 `false` 时它指向 false（表示"改成未完成"）。普通 `bool` 分不出"没传"和"传了 false"，这是指针字段的经典用途。
> 2. `itoa` 是本章的小工具函数，把 int 转成字符串好和路径参数（永远是字符串）比较，下一节给出它的实现（`strconv.Itoa` 一行包办）。

## 四、组装路由并启动

```go
func main() {
	r := gin.Default()
	api := r.Group("/api/v1")
	api.GET("/todos", listTodos)
	api.POST("/todos", createTodo)
	api.PUT("/todos/:id", updateTodo)
	api.DELETE("/todos/:id", deleteTodo)
	r.Run(":8080")
}
```

需要补的导入与工具函数：

```go
import (
	"strconv"

	"github.com/gin-gonic/gin"
)

func itoa(n int) string { return strconv.Itoa(n) }
```

## 五、手工验证一遍

```bash
# 新建两条
curl -X POST http://localhost:8080/api/v1/todos -H "Content-Type: application/json" -d '{"title":"学 Gin"}'
curl -X POST http://localhost:8080/api/v1/todos -H "Content-Type: application/json" -d '{"title":"写实战项目"}'

# 列表
curl http://localhost:8080/api/v1/todos

# 把 1 号标记完成
curl -X PUT http://localhost:8080/api/v1/todos/1 -H "Content-Type: application/json" -d '{"done":true}'

# 删掉 2 号
curl -X DELETE http://localhost:8080/api/v1/todos/2

# 访问不存在的 id（注意：GET 单个待办这条路由并没有注册）
curl http://localhost:8080/api/v1/todos/999
```

预期中几个关键返回（其余按格式类推）：

```json
{"code":0,"data":{"id":1,"title":"学 Gin","done":false},"message":"success"}
```

最后一个请求要特别注意：我们**没有注册** `GET /todos/:id` 这条路由（只有列表 GET、POST 新建、PUT/DELETE 更新删除），所以请求 `/todos/999` 时 Gin 直接回纯文本 404 `404 page not found`——这是“路径根本没注册”的 404，跟业务 404 不是一回事。本节的业务 404（`{"code":40401,...}`）要在 PUT/DELETE 一个不存在的 id 时才会出现（动手验一下：`curl -X DELETE http://localhost:8080/api/v1/todos/999`）。以后调试接口时看到 404，先分清是哪一种：纯文本多半是路径/方法没注册对，JSON 业务码才是“接口在、资源不存在”。想做“查单个待办”，按列表接口的样子再注册一条 `GET /todos/:id` 即可。

## 新手常见坑

| 现象 | 原因 | 解决 |
|------|------|------|
| 列表接口 data 返回 null 不是 [] | `todos` 是 nil 切片，JSON 序列化为 null | 列表 handler 里对 nil 切片回空切片 `[]Todo{}`（本节代码已处理） |
| 更新 done 传 false 不生效 | 用了普通 `bool`，分不出"没传" | 用 `*bool` 指针字段判断是否传了 |
| PUT 与 POST 行为混了调不通 | 路由方法对不上（更新注册了 PUT，却用 POST 请求） | 四件套对应关系记牢：查 GET、新建 POST、改 PUT、删 DELETE |
| 并发下数据偶尔乱 | 本章用包级变量裸奔多 goroutine 访问（真实并发问题） | 学习项目可接受；正式项目要么落数据库，要么加锁——见 [Go 教程 sync 章节](../../go/05-并发编程/03-sync.md) |

## 练习

**1. 动手**：按本节跑通整套 curl，逐个核对返回，最后查列表确认只剩 1 条且已完成。

**2. 动手**：给列表接口加查询参数 `?done=true` 只返回已完成的（提示：`c.Query("done")`）。

**3. 思考**：把内存切片换成数据库时，接口函数签名需要变吗？变的应该只是"数据从哪来"这部分——想想看。

<details>
<summary>点击查看练习 3 答案</summary>

接口函数签名（`func(c *gin.Context)`）与路由都不用变，要替换的只有存取数据的几行（`todos` 切片换成 GORM 的增删改查）。这正是先用内存跑通接口的好处：业务面先定型，存储细节后替换。

</details>

## 本节小结

- 一个完整接口服务 = 数据结构 + 统一响应（ok/fail）+ 处理函数 + 分组路由，四件套缺一不可
- `*bool` 指针字段解决"没传 vs 传 false"的区分
- 内存存储先跑通接口，之后按同一形状换数据库

下一节：[5.2 Todo API：接口测试](02-TodoAPI测试与运行检查.md)