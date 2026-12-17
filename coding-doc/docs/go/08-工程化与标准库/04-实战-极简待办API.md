# 8.4 实战：极简待办清单 HTTP API

这一节用**纯 Go 标准库（零第三方依赖）**写一个真正能跑、带并发安全、带单元测试的待办清单 REST API，把前面 8 章学的知识点一次串起来——写完之后你再去学 [Gin 教程](../../gin/README.md)，就会瞬间看懂框架到底帮你省了哪些活。

## 项目结构

```text
todoapi/
├── go.mod
├── main.go         # 业务结构、HTTP 路由与启动入口
└── main_test.go    # 用 httptest 写接口测试
```

初始化项目：

```bash
mkdir todoapi
cd todoapi
go mod init todoapi
```

## 1. 编写 `main.go`

利用 Go 1.22+ `http.ServeMux` 支持的 **`"GET /todos"`、`"DELETE /todos/{id}"`** 路由写法：

```go
package main

import (
	"encoding/json"
	"log/slog"
	"net/http"
	"os"
	"slices"
	"strconv"
	"sync"
)

type Todo struct {
	ID    int    `json:"id"`
	Title string `json:"title"`
	Done  bool   `json:"done"`
}

type TodoServer struct {
	mu     sync.Mutex
	nextID int
	items  []Todo
}

func NewTodoServer() *TodoServer {
	return &TodoServer{
		nextID: 1,
		items:  []Todo{}, // 初始化空切片，序列化为 [] 而不是 null
	}
}

func (s *TodoServer) routes() *http.ServeMux {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /todos", s.handleList)
	mux.HandleFunc("POST /todos", s.handleCreate)
	mux.HandleFunc("DELETE /todos/{id}", s.handleDelete)
	return mux
}

func (s *TodoServer) handleList(w http.ResponseWriter, r *http.Request) {
	s.mu.Lock()
	defer s.mu.Unlock()
	writeJSON(w, http.StatusOK, s.items)
}

func (s *TodoServer) handleCreate(w http.ResponseWriter, r *http.Request) {
	var req struct {
		Title string `json:"title"`
	}
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil || req.Title == "" {
		writeJSON(w, http.StatusBadRequest, map[string]string{"error": "title is required"})
		return
	}

	s.mu.Lock()
	todo := Todo{ID: s.nextID, Title: req.Title}
	s.nextID++
	s.items = append(s.items, todo)
	s.mu.Unlock()

	writeJSON(w, http.StatusCreated, todo)
}

func (s *TodoServer) handleDelete(w http.ResponseWriter, r *http.Request) {
	id, err := strconv.Atoi(r.PathValue("id"))
	if err != nil {
		writeJSON(w, http.StatusBadRequest, map[string]string{"error": "invalid id"})
		return
	}

	s.mu.Lock()
	defer s.mu.Unlock()
	for i, item := range s.items {
		if item.ID == id {
			s.items = slices.Delete(s.items, i, i+1)
			w.WriteHeader(http.StatusNoContent)
			return
		}
	}
	writeJSON(w, http.StatusNotFound, map[string]string{"error": "todo not found"})
}

func writeJSON(w http.ResponseWriter, status int, v any) {
	w.Header().Set("Content-Type", "application/json; charset=utf-8")
	w.WriteHeader(status)
	if err := json.NewEncoder(w).Encode(v); err != nil {
		slog.Error("encode json failed", "err", err)
	}
}

func main() {
	srv := NewTodoServer()
	addr := ":8080"
	slog.Info("todo api started", "addr", addr)
	if err := http.ListenAndServe(addr, srv.routes()); err != nil {
		slog.Error("server failed", "err", err)
		os.Exit(1)
	}
}
```

## 2. 运行并手动验证

```bash
go run .
```

另开一个终端用 `curl` 验证：

```bash
curl -X POST http://localhost:8080/todos -H "Content-Type: application/json" -d '{"title":"学完 Go 教程"}'
curl http://localhost:8080/todos
curl -X DELETE http://localhost:8080/todos/1
```

## 3. 编写接口测试 `main_test.go`

不用启动端口，直接用 `net/http/httptest` 测完整路由链路：

```go
package main

import (
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"
)

func TestCreateAndListTodos(t *testing.T) {
	handler := NewTodoServer().routes()

	// 1. 新增一条待办
	req := httptest.NewRequest("POST", "/todos", strings.NewReader(`{"title":"写测试"}`))
	rec := httptest.NewRecorder()
	handler.ServeHTTP(rec, req)
	if rec.Code != http.StatusCreated {
		t.Fatalf("POST status = %d, want 201", rec.Code)
	}

	// 2. 查询列表
	req = httptest.NewRequest("GET", "/todos", nil)
	rec = httptest.NewRecorder()
	handler.ServeHTTP(rec, req)
	if rec.Code != http.StatusOK {
		t.Fatalf("GET status = %d, want 200", rec.Code)
	}
	if !strings.Contains(rec.Body.String(), "写测试") {
		t.Errorf("unexpected body: %s", rec.Body.String())
	}
}
```

运行：`go test -v`。

## 知识点串联回顾

| 用到的知识点 | 在哪一行 |
| --- | --- |
| 结构体 + JSON 标签 | `type Todo struct`、`var req struct`（匿名结构体） |
| 构造方法 + 指针接收者方法 | `NewTodoServer()`、`func (s *TodoServer) handle...` |
| 切片 + `slices.Delete` | `s.items` 增删 |
| `sync.Mutex` + `defer Unlock` | 防止多个 HTTP 请求并发改切片出错 |
| `strconv` + 错误早返回 | `strconv.Atoi(r.PathValue("id"))` |
| `net/http` + `encoding/json` + `log/slog` | 路由、JSON 编解码、结构化日志 |
| `go test` + `httptest` | 零端口依赖的接口测试 |

## 下一步去哪

- 想用框架更优雅地写校验、中间件、Swagger 文档：看 [Gin 教程](../../gin/README.md)；
- 想把数据存进 MySQL 而不是内存切片：看 [GORM 教程](../../gorm/README.md)。
