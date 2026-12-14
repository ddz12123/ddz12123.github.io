# 5.1 Todo API 完整实战

这一节把前 4 章的所有知识点串起来，写出一个**零数据库依赖、并发安全、可直接运行**的 RESTful Todo API 服务。

包含功能：

- 完整 CRUD：列表（筛选 + 分页）、详情、新建、局部更新、删除
- 并发安全的内存存储（`sync.RWMutex`）
- 泛型统一响应 `Response[T]` 与 `PageData[T]`
- 参数校验 + 可读错误提示 + 指针字段局部更新
- 请求日志、CORS 中间件、自定义 JSON 404/405
- 环境变量端口 + `http.Server` 超时 + 优雅停机
- 抽离 `setupRouter()`，方便下一节直接写单元测试

## 1. 接口清单

| 方法 | 路径 | 说明 | 成功状态码 |
| --- | --- | --- | --- |
| `GET` | `/api/v1/health` | 健康检查 | `200` |
| `GET` | `/api/v1/todos` | 获取列表（支持 `completed`、`keyword`、`page`、`page_size`） | `200` |
| `GET` | `/api/v1/todos/:id` | 获取单条待办 | `200` |
| `POST` | `/api/v1/todos` | 新建待办 | `201` |
| `PUT` | `/api/v1/todos/:id` | 更新待办（支持只传 `title` 或只传 `completed`） | `200` |
| `DELETE` | `/api/v1/todos/:id` | 删除待办 | `200` |

## 2. 创建项目

```bash
mkdir gin-todo
cd gin-todo
go mod init gin-todo
go get github.com/gin-gonic/gin@latest
```

## 3. 编写 `main.go`

```go
package main

import (
	"context"
	"errors"
	"log"
	"net/http"
	"os"
	"os/signal"
	"sort"
	"strconv"
	"strings"
	"sync"
	"syscall"
	"time"

	"github.com/gin-gonic/gin"
)

// ---------- 模型与统一响应 ----------

type Todo struct {
	ID        int       `json:"id"`
	Title     string    `json:"title"`
	Completed bool      `json:"completed"`
	CreatedAt time.Time `json:"created_at"`
}

type CreateTodoReq struct {
	Title string `json:"title" binding:"required,min=1,max=100"`
}

type UpdateTodoReq struct {
	Title     *string `json:"title" binding:"omitempty,min=1,max=100"`
	Completed *bool   `json:"completed"`
}

type ListTodoQuery struct {
	Completed *bool  `form:"completed"`
	Keyword   string `form:"keyword"`
	Page      int    `form:"page,default=1" binding:"min=1"`
	PageSize  int    `form:"page_size,default=10" binding:"min=1,max=100"`
}

type Response[T any] struct {
	Code    int    `json:"code"`
	Message string `json:"message"`
	Data    T      `json:"data"`
}

type PageData[T any] struct {
	Items    []T `json:"items"`
	Total    int `json:"total"`
	Page     int `json:"page"`
	PageSize int `json:"page_size"`
}

func OK[T any](c *gin.Context, data T) {
	c.JSON(http.StatusOK, Response[T]{Code: 0, Message: "success", Data: data})
}

func Created[T any](c *gin.Context, data T) {
	c.JSON(http.StatusCreated, Response[T]{Code: 0, Message: "created", Data: data})
}

func Fail(c *gin.Context, httpStatus, bizCode int, msg string) {
	c.JSON(httpStatus, Response[any]{Code: bizCode, Message: msg, Data: nil})
}

// ---------- 并发安全的内存存储 ----------

type TodoStore struct {
	mu     sync.RWMutex
	nextID int
	items  map[int]Todo
}

func NewTodoStore() *TodoStore {
	return &TodoStore{
		nextID: 1,
		items:  make(map[int]Todo),
	}
}

func (s *TodoStore) Create(title string) Todo {
	s.mu.Lock()
	defer s.mu.Unlock()

	todo := Todo{
		ID:        s.nextID,
		Title:     strings.TrimSpace(title),
		Completed: false,
		CreatedAt: time.Now(),
	}
	s.items[todo.ID] = todo
	s.nextID++
	return todo
}

func (s *TodoStore) Get(id int) (Todo, bool) {
	s.mu.RLock()
	defer s.mu.RUnlock()

	todo, ok := s.items[id]
	return todo, ok
}

func (s *TodoStore) List(q ListTodoQuery) PageData[Todo] {
	s.mu.RLock()
	defer s.mu.RUnlock()

	filtered := make([]Todo, 0)
	kw := strings.ToLower(strings.TrimSpace(q.Keyword))
	for _, t := range s.items {
		if q.Completed != nil && t.Completed != *q.Completed {
			continue
		}
		if kw != "" && !strings.Contains(strings.ToLower(t.Title), kw) {
			continue
		}
		filtered = append(filtered, t)
	}

	sort.Slice(filtered, func(i, j int) bool {
		return filtered[i].ID < filtered[j].ID
	})

	total := len(filtered)
	start := (q.Page - 1) * q.PageSize
	if start >= total {
		return PageData[Todo]{
			Items:    make([]Todo, 0),
			Total:    total,
			Page:     q.Page,
			PageSize: q.PageSize,
		}
	}
	end := start + q.PageSize
	if end > total {
		end = total
	}

	return PageData[Todo]{
		Items:    filtered[start:end],
		Total:    total,
		Page:     q.Page,
		PageSize: q.PageSize,
	}
}

func (s *TodoStore) Update(id int, req UpdateTodoReq) (Todo, bool) {
	s.mu.Lock()
	defer s.mu.Unlock()

	todo, ok := s.items[id]
	if !ok {
		return Todo{}, false
	}
	if req.Title != nil {
		todo.Title = strings.TrimSpace(*req.Title)
	}
	if req.Completed != nil {
		todo.Completed = *req.Completed
	}
	s.items[id] = todo
	return todo, true
}

func (s *TodoStore) Delete(id int) bool {
	s.mu.Lock()
	defer s.mu.Unlock()

	if _, ok := s.items[id]; !ok {
		return false
	}
	delete(s.items, id)
	return true
}

// ---------- 中间件 ----------

func corsMiddleware() gin.HandlerFunc {
	return func(c *gin.Context) {
		c.Header("Access-Control-Allow-Origin", "*")
		c.Header("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE, OPTIONS")
		c.Header("Access-Control-Allow-Headers", "Origin, Content-Type, Authorization")
		if c.Request.Method == http.MethodOptions {
			c.AbortWithStatus(http.StatusNoContent)
			return
		}
		c.Next()
	}
}

// ---------- 路由与处理器 ----------

func parseID(c *gin.Context) (int, bool) {
	id, err := strconv.Atoi(c.Param("id"))
	if err != nil || id <= 0 {
		Fail(c, http.StatusBadRequest, 40001, "id 必须是正整数")
		return 0, false
	}
	return id, true
}

func setupRouter(store *TodoStore) *gin.Engine {
	r := gin.New()
	r.Use(gin.Logger(), gin.Recovery(), corsMiddleware())
	r.HandleMethodNotAllowed = true

	r.NoRoute(func(c *gin.Context) {
		Fail(c, http.StatusNotFound, 40400, "接口不存在")
	})
	r.NoMethod(func(c *gin.Context) {
		Fail(c, http.StatusMethodNotAllowed, 40500, "请求方法不支持")
	})

	v1 := r.Group("/api/v1")
	{
		v1.GET("/health", func(c *gin.Context) {
			OK(c, gin.H{"status": "ok"})
		})

		todos := v1.Group("/todos")
		{
			todos.GET("", func(c *gin.Context) {
				var q ListTodoQuery
				if err := c.ShouldBindQuery(&q); err != nil {
					Fail(c, http.StatusBadRequest, 40001, "查询参数不合法")
					return
				}
				OK(c, store.List(q))
			})

			todos.GET("/:id", func(c *gin.Context) {
				id, ok := parseID(c)
				if !ok {
					return
				}
				todo, found := store.Get(id)
				if !found {
					Fail(c, http.StatusNotFound, 40401, "待办不存在")
					return
				}
				OK(c, todo)
			})

			todos.POST("", func(c *gin.Context) {
				var req CreateTodoReq
				if err := c.ShouldBindJSON(&req); err != nil {
					Fail(c, http.StatusBadRequest, 40001, "title 必填且长度为 1~100 字符")
					return
				}
				if strings.TrimSpace(req.Title) == "" {
					Fail(c, http.StatusBadRequest, 40001, "title 不能全是空格")
					return
				}
				Created(c, store.Create(req.Title))
			})

			todos.PUT("/:id", func(c *gin.Context) {
				id, ok := parseID(c)
				if !ok {
					return
				}
				var req UpdateTodoReq
				if err := c.ShouldBindJSON(&req); err != nil {
					Fail(c, http.StatusBadRequest, 40001, "更新参数不合法")
					return
				}
				if req.Title == nil && req.Completed == nil {
					Fail(c, http.StatusBadRequest, 40001, "至少提供 title 或 completed 之一")
					return
				}
				if req.Title != nil && strings.TrimSpace(*req.Title) == "" {
					Fail(c, http.StatusBadRequest, 40001, "title 不能全是空格")
					return
				}
				todo, found := store.Update(id, req)
				if !found {
					Fail(c, http.StatusNotFound, 40401, "待办不存在")
					return
				}
				OK(c, todo)
			})

			todos.DELETE("/:id", func(c *gin.Context) {
				id, ok := parseID(c)
				if !ok {
					return
				}
				if !store.Delete(id) {
					Fail(c, http.StatusNotFound, 40401, "待办不存在")
					return
				}
				OK(c, gin.H{"deleted_id": id})
			})
		}
	}

	return r
}

func main() {
	port := os.Getenv("PORT")
	if port == "" {
		port = "8080"
	}

	store := NewTodoStore()
	router := setupRouter(store)

	srv := &http.Server{
		Addr:              ":" + port,
		Handler:           router,
		ReadHeaderTimeout: 5 * time.Second,
		ReadTimeout:       10 * time.Second,
		WriteTimeout:      15 * time.Second,
		IdleTimeout:       60 * time.Second,
	}

	go func() {
		log.Printf("Todo API 已启动: http://localhost:%s", port)
		if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
			log.Fatalf("服务启动失败: %v", err)
		}
	}()

	quit := make(chan os.Signal, 1)
	signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
	<-quit

	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	if err := srv.Shutdown(ctx); err != nil {
		log.Fatalf("优雅停机失败: %v", err)
	}
	log.Println("Todo API 已安全退出")
}
```

## 4. 启动并用 `curl` 走一遍完整增删改查

启动服务：

```bash
go run .
```

依次执行验证命令（Windows 下把 `curl` 换成 `curl.exe`）：

```bash
# 1. 新建两条待办
curl -X POST http://localhost:8080/api/v1/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"学习 Gin 路由"}'

curl -X POST http://localhost:8080/api/v1/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"写单元测试"}'

# 2. 查询全部列表
curl "http://localhost:8080/api/v1/todos?page=1&page_size=10"

# 3. 局部更新（只把 id=1 标记为已完成，title 保持不变）
curl -X PUT http://localhost:8080/api/v1/todos/1 \
  -H "Content-Type: application/json" \
  -d '{"completed":true}'

# 4. 按状态筛选
curl "http://localhost:8080/api/v1/todos?completed=true"

# 5. 删除 id=2
curl -X DELETE http://localhost:8080/api/v1/todos/2

# 6. 查询已删除的 id=2（预期 404）
curl http://localhost:8080/api/v1/todos/2
```

关键预期输出：

```json
// 1. POST 第 1 条（201）
{"code":0,"message":"created","data":{"id":1,"title":"学习 Gin 路由","completed":false,"created_at":"..."}}

// 3. PUT id=1（200）
{"code":0,"message":"success","data":{"id":1,"title":"学习 Gin 路由","completed":true,"created_at":"..."}}

// 4. GET ?completed=true（200）
{"code":0,"message":"success","data":{"items":[{"id":1,"title":"学习 Gin 路由","completed":true,"created_at":"..."}],"total":1,"page":1,"page_size":10}}

// 5. DELETE id=2（200）
{"code":0,"message":"success","data":{"deleted_id":2}}

// 6. GET id=2（404）
{"code":40401,"message":"待办不存在","data":null}
```

## 本节小结

- 用 `sync.RWMutex` 保护内存 map，防止并发请求触发 `concurrent map writes` panic。
- 局部更新结构体使用指针 `*string` / `*bool`，既能区分“未传”，又允许把 `completed` 改回 `false`。
- 列表返回固定按 ID 排序，空列表初始化为 `make([]Todo, 0)`，避免 JSON 变成 `null`。
- 把 `setupRouter()` 从 `main()` 拆出来，下一节可以直接用 `httptest` 写自动化测试。
