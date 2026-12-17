# 4.2 接入 Gin 实战：实现 TodoRepository

在 [Gin 5.3 项目分层与进阶方向](../../gin/05-实战与测试/03-项目分层与进阶方向.md) 中，我们按 `router → handler → service → repository` 搭好了骨架。这一节把内存版存储换成 **GORM 持久化实现**，重点示范三件事：

1. **怎么注入 `*gorm.DB`**：不到处直呼全局变量 `db.DB`，而是通过 `NewTodoRepo(db)` 注入，方便替换和单元测试。
2. **怎么传递请求上下文**：每条查询都带 `WithContext(ctx)`，请求取消或超时时能中断数据库调用。
3. **怎么映射数据库错误**：在 `repository` 层把 `gorm.ErrRecordNotFound` / `gorm.ErrDuplicatedKey` 翻译成领域错误，不让 `gorm` 泄漏到 `service` 和 `handler`。

## 1. 调用链与错误边界

```mermaid
flowchart LR
    H["handler<br/>c.Request.Context()<br/>领域错误 -> 404 / 409 / 500"] --> S["service<br/>业务规则<br/>（不导 gin，不导 gorm）"]
    S --> R["repository<br/>WithContext(ctx)<br/>gorm 错误 -> 领域错误"]
    R --> DB["MySQL / SQLite"]
```

## 2. 四层最小完整代码

### `internal/model/todo.go`

```go
package model

import "time"

type Todo struct {
	ID        uint      `gorm:"primaryKey" json:"id"`
	Title     string    `gorm:"size:100;not null;uniqueIndex" json:"title"`
	Done      bool      `gorm:"not null;default:false" json:"done"`
	CreatedAt time.Time `json:"created_at"`
	UpdatedAt time.Time `json:"updated_at"`
}

type CreateTodoReq struct {
	Title string `json:"title" binding:"required,min=1,max=100"`
}
```

### `internal/repository/todo_repo.go`

```go
package repository

import (
	"context"
	"errors"

	"gorm.io/gorm"

	"gin-todo/internal/model"
)

var (
	ErrTodoNotFound   = errors.New("todo not found")
	ErrDuplicateTitle = errors.New("duplicate todo title")
)

type TodoRepository struct {
	db *gorm.DB
}

func NewTodoRepository(db *gorm.DB) *TodoRepository {
	return &TodoRepository{db: db}
}

func (r *TodoRepository) Create(ctx context.Context, todo *model.Todo) error {
	err := r.db.WithContext(ctx).Create(todo).Error
	if errors.Is(err, gorm.ErrDuplicatedKey) {
		return ErrDuplicateTitle
	}
	return err
}

func (r *TodoRepository) GetByID(ctx context.Context, id uint) (*model.Todo, error) {
	var todo model.Todo
	err := r.db.WithContext(ctx).First(&todo, id).Error
	if errors.Is(err, gorm.ErrRecordNotFound) {
		return nil, ErrTodoNotFound
	}
	if err != nil {
		return nil, err
	}
	return &todo, nil
}

func (r *TodoRepository) List(ctx context.Context, done *bool, page, size int) ([]model.Todo, int64, error) {
	if page < 1 {
		page = 1
	}
	if size < 1 || size > 100 {
		size = 10
	}

	var (
		items = make([]model.Todo, 0)
		total int64
	)
	q := r.db.WithContext(ctx).Model(&model.Todo{})
	if done != nil {
		q = q.Where("done = ?", *done)
	}
	if err := q.Count(&total).Error; err != nil {
		return nil, 0, err
	}
	if total == 0 {
		return items, 0, nil
	}

	err := q.Order("id DESC").
		Limit(size).
		Offset((page - 1) * size).
		Find(&items).Error
	return items, total, err
}

func (r *TodoRepository) UpdateDone(ctx context.Context, id uint, done bool) error {
	res := r.db.WithContext(ctx).
		Model(&model.Todo{}).
		Where("id = ?", id).
		Update("done", done) // 单列更新：false（零值）也会正常写入
	if res.Error != nil {
		return res.Error
	}
	if res.RowsAffected == 0 {
		return ErrTodoNotFound
	}
	return nil
}

func (r *TodoRepository) Delete(ctx context.Context, id uint) error {
	res := r.db.WithContext(ctx).Delete(&model.Todo{}, id)
	if res.Error != nil {
		return res.Error
	}
	if res.RowsAffected == 0 {
		return ErrTodoNotFound
	}
	return nil
}
```

> 关键点：想让 `gorm.ErrDuplicatedKey` 生效，打开连接时**必须配置 `TranslateError: true`**（见 [1.1 认识 GORM 与连接数据库](../01-快速入门/01-认识GORM与连接数据库.md)）。

### `internal/service/todo_service.go`

注意这个文件**既不导入 `gin`，也不导入 `gorm`**：

```go
package service

import (
	"context"
	"strings"

	"gin-todo/internal/model"
)

type TodoRepo interface {
	Create(ctx context.Context, todo *model.Todo) error
	GetByID(ctx context.Context, id uint) (*model.Todo, error)
}

type TodoService struct {
	repo TodoRepo
}

func NewTodoService(repo TodoRepo) *TodoService {
	return &TodoService{repo: repo}
}

func (s *TodoService) Create(ctx context.Context, title string) (*model.Todo, error) {
	todo := &model.Todo{Title: strings.TrimSpace(title)}
	if err := s.repo.Create(ctx, todo); err != nil {
		return nil, err
	}
	return todo, nil
}

func (s *TodoService) GetByID(ctx context.Context, id uint) (*model.Todo, error) {
	return s.repo.GetByID(ctx, id)
}
```

### `internal/handler/todo_handler.go`

```go
package handler

import (
	"errors"
	"net/http"
	"strconv"

	"github.com/gin-gonic/gin"

	"gin-todo/internal/model"
	"gin-todo/internal/repository"
	"gin-todo/internal/service"
)

type TodoHandler struct {
	svc *service.TodoService
}

func NewTodoHandler(svc *service.TodoService) *TodoHandler {
	return &TodoHandler{svc: svc}
}

func (h *TodoHandler) Create(c *gin.Context) {
	var req model.CreateTodoReq
	if err := c.ShouldBindJSON(&req); err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"code": 40001, "message": "参数不合法", "data": nil})
		return
	}
	todo, err := h.svc.Create(c.Request.Context(), req.Title)
	if errors.Is(err, repository.ErrDuplicateTitle) {
		c.JSON(http.StatusConflict, gin.H{"code": 40901, "message": "标题已存在", "data": nil})
		return
	}
	if err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"code": 50001, "message": "创建失败", "data": nil})
		return
	}
	c.JSON(http.StatusCreated, gin.H{"code": 0, "message": "created", "data": todo})
}

func (h *TodoHandler) GetByID(c *gin.Context) {
	id, err := strconv.ParseUint(c.Param("id"), 10, 64)
	if err != nil || id == 0 {
		c.JSON(http.StatusBadRequest, gin.H{"code": 40001, "message": "无效 ID", "data": nil})
		return
	}
	todo, err := h.svc.GetByID(c.Request.Context(), uint(id))
	if errors.Is(err, repository.ErrTodoNotFound) {
		c.JSON(http.StatusNotFound, gin.H{"code": 40401, "message": "Todo 不存在", "data": nil})
		return
	}
	if err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"code": 50001, "message": "查询失败", "data": nil})
		return
	}
	c.JSON(http.StatusOK, gin.H{"code": 0, "message": "ok", "data": todo})
}
```

## 3. 在 `cmd/server/main.go` 组装与优雅停机清理

```go
if err := db.Init(dsn); err != nil {
	log.Fatalf("连接数据库失败: %v", err)
}
sqlDB, err := db.DB.DB()
if err != nil {
	log.Fatalf("获取底层连接池失败: %v", err)
}

if err := db.DB.AutoMigrate(&model.Todo{}); err != nil {
	log.Fatalf("迁移失败: %v", err)
}

todoRepo := repository.NewTodoRepository(db.DB)
todoSvc := service.NewTodoService(todoRepo)
todoHandler := handler.NewTodoHandler(todoSvc)

// ... 启动 http.Server 并监听 SIGINT / SIGTERM ...
// 退出顺序：先 srv.Shutdown(shutdownCtx) 等待在途请求结束，再关闭 sqlDB！
if err := srv.Shutdown(shutdownCtx); err != nil {
	log.Fatalf("优雅停机失败: %v", err)
}
if err := sqlDB.Close(); err != nil {
	log.Printf("关闭数据库连接池失败: %v", err)
}
```

> **接口归属与停机顺序**：Go 惯例由消费方（`service`）定义 `TodoRepo` 接口，`service` 既不导入 `gin` 也不导入 `gorm`，便于传入 fake 单元测；`sqlDB.Close()` 必须置于 `srv.Shutdown()` **之后**，避免在途请求因连接池提前关闭而报错。若启用软删除，唯一索引 `Title` 需结合 2.4 节的 `soft_delete` 或 PG 部分唯一索引方案。

## 常见坑

| 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| 重复标题仍返回 500 而不是 409 | `gorm.Open` 没开 `TranslateError: true` | 在 `gorm.Config` 中开启 `TranslateError: true` |
| 客户端断开连接后慢 SQL 仍在跑 | 没把 `c.Request.Context()` 传入 GORM | 统一写 `r.db.WithContext(ctx)` |
| 用 `Updates(model.Todo{Done: false})` 更新失败 | struct 忽略零值 `false` | 用单列 `Update("done", false)` 或 `map[string]any{"done": false}` |
| `service` 层测试必须连真 MySQL | `service` 直接调用了 `db.DB` | 通过 `TodoRepo` 接口依赖注入，测试时传内存 fake |

## 本节小结

- 通过 `NewTodoRepository(db)` 注入 `*gorm.DB`，并全程传递 `ctx`。
- 在 `repository` 层统一把 `gorm.ErrRecordNotFound` / `gorm.ErrDuplicatedKey` 翻译成领域错误，由 `handler` 映射为 HTTP `404` / `409`。
- `service` 保持零框架依赖（不导入 `gin` 和 `gorm`），程序退出时 `defer sqlDB.Close()`。
