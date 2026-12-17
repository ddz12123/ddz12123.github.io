# 1.1 Gin 架构与设计定位

Gin 是构建在 Go 标准库 `net/http` 之上的高性能 HTTP Web 框架，核心特性来自三部分底层机制：

1. **基数树路由（Radix Tree，衍生自 `httprouter`）**：无正则回溯，路由匹配时间复杂度与路径段长度相关，零额外堆分配。
2. **`*gin.Context` 对象池（`sync.Pool`）**：每个请求从池中获取 `Context`，请求结束立即重置并归还，大幅降低高并发下的 GC 压力。
3. **中间件处理器链（`[]gin.HandlerFunc`）**：通过 `c.index` 游标与 `c.Next()` / `c.Abort()` 实现洋葱模型调度。

## 1. 标准库 `net/http` vs Gin 对比

实现 `GET /users/42?lang=zh`：

**标准库写法**（手动判定方法、截前缀、取参数、设响应头、JSON 编码）：

```go
package main

import (
	"encoding/json"
	"net/http"
	"strings"
)

func main() {
	http.HandleFunc("/users/", func(w http.ResponseWriter, r *http.Request) {
		if r.Method != http.MethodGet {
			http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
			return
		}
		id := strings.TrimPrefix(r.URL.Path, "/users/")
		lang := r.URL.Query().Get("lang")
		if lang == "" {
			lang = "en"
		}
		w.Header().Set("Content-Type", "application/json; charset=utf-8")
		w.WriteHeader(http.StatusOK)
		_ = json.NewEncoder(w).Encode(map[string]string{
			"id":   id,
			"lang": lang,
		})
	})
	_ = http.ListenAndServe(":8080", nil)
}
```

**Gin 写法**：

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	r := gin.Default()
	r.GET("/users/:id", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{
			"id":   c.Param("id"),
			"lang": c.DefaultQuery("lang", "en"),
		})
	})
	_ = r.Run(":8080")
}
```

> `*gin.Engine` 完整实现了标准库的 `http.Handler` 接口（`ServeHTTP(http.ResponseWriter, *http.Request)`），因此可直接传入 `http.Server{Handler: r}`、`httptest.NewRecorder()` 或现有标准库中间件生态。`gin.H` 即 `type H map[string]any`。

## 2. 职责边界

| 层 / 能力 | Gin 是否内置 | 推荐配套 |
| --- | --- | --- |
| 路由、分组、参数解析 | 是 | — |
| JSON/Query/URI/Header 绑定与校验 | 是（基于 `go-playground/validator/v10`） | 自定义中文翻译或 `RegisterTagNameFunc` |
| 响应序列化（JSON/Stream/SSE/File） | 是 | — |
| 中间件、Recovery、基础 Logger | 是 | 生产常换 `log/slog` 或 Zap |
| 数据库 / ORM | 否 | [GORM 教程](../../gorm/)、`sqlx`、`pgx` 或 `database/sql` |
| JWT / Session / RBAC | 否 | `github.com/golang-jwt/jwt/v5` + 自定义中间件 |
| 配置管理 / 链路追踪 | 否 | 环境变量、`viper`、OpenTelemetry |

## 3. 选型参考

| 场景 | 选型建议 |
| --- | --- |
| RESTful JSON API、管理后台、前后端分离 | Gin（生态成熟、心智负担低、性能充裕） |
| 极简探针/单文件代理服务 | 标准库 `net/http`（Go 1.22+ `ServeMux` 已支持方法与 `{id}` 路径变量，对比见 [Go 8.4 极简待办 API](../../go/08-工程化与标准库/04-实战-极简待办API.md)） |
| 企业级 RPC/微服务治理框架 | Kratos、Hertz、go-zero 等 |

## 本教程路线

```mermaid
flowchart LR
    A["01 入门准备"] --> B["02 路由与参数"]
    B --> C["03 绑定与响应"]
    C --> D["04 中间件与配置"]
    D --> E["05 Todo API 与测试"]
    E --> F["06 Swagger 文档"]
```

## 本节小结

- Gin 基于 `net/http`，利用基数树路由与 `sync.Pool` 复用 `*gin.Context` 实现高性能。
- `*gin.Engine` 实现 `http.Handler`，仅负责 HTTP 层，不绑定 ORM 与鉴权方案。
