# 1.1 认识 Gin

Gin 是基于 Go 标准库 `net/http` 的轻量 Web 框架，帮你把**路由匹配、参数解析、JSON 序列化、参数校验和中间件**封装好，让你只专注写业务逻辑。

## 标准库 vs Gin 直观对比

实现同一个接口 `GET /users/42?lang=zh`，返回 JSON：

**标准库写法**（路由解析、查询参数、响应头、JSON 编码都要自己写）：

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

import "github.com/gin-gonic/gin"

func main() {
	r := gin.Default()
	r.GET("/users/:id", func(c *gin.Context) {
		c.JSON(200, gin.H{
			"id":   c.Param("id"),
			"lang": c.DefaultQuery("lang", "en"),
		})
	})
	_ = r.Run(":8080")
}
```

预期输出（请求 `GET http://localhost:8080/users/42?lang=zh`）：

```json
{"id":"42","lang":"zh"}
```

## Gin 核心能力一览

| 模块 | Gin 写法 | 解决什么问题 |
| --- | --- | --- |
| 路由与分组 | `r.GET("/users/:id", ...)`、`r.Group("/api/v1")` | 区分 HTTP 方法、路径参数、前缀和整组鉴权 |
| 参数读取 | `c.Param`、`c.Query`、`c.PostForm`、`c.FormFile` | 统一读 URL、表单、上传文件 |
| 绑定与校验 | `c.ShouldBindJSON(&req)` + `binding:"required,min=2"` | 解析 JSON 到结构体并自动校验字段 |
| 响应输出 | `c.JSON`、`c.String`、`c.File`、`c.Status` | 自动设置状态码、`Content-Type` 和序列化 |
| 中间件 | `r.Use(...)`、`c.Next()`、`c.AbortWithStatusJSON` | 鉴权、日志、CORS、panic 恢复只写一次 |

## Gin 不负责什么

Gin 只负责 **HTTP 层**（收请求、验参数、发响应），以下能力需要自己搭配：

- **数据库操作**：搭配 GORM（见 [GORM 教程](../../gorm/)）或 `sqlx` / `database/sql`
- **认证签发（JWT/Session）**：自己写中间件或接入成熟库
- **配置/日志/监控**：按项目规模搭配环境变量、`log/slog` 等

## 选型建议

| 场景 | 建议 |
| --- | --- |
| JSON API 服务、管理后台、前后端分离 | **用 Gin**，开发快、生态成熟 |
| 只有一个健康检查或极简代理 | 标准库 `net/http` 就够，少一个依赖（对比见 [Go 8.4 极简待办 API](../../go/08-工程化与标准库/04-实战-极简待办API.md)） |
| 需要完整依赖注入/微服务治理 | 可后续了解 Echo、Fiber、Kratos、Hertz 等 |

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

- Gin 封装在标准库 `net/http` 之上，接口签名和底层服务器仍完全兼容标准库。
- 它只管 HTTP 路由、参数、校验、响应和中间件，不绑定数据库和业务结构。
