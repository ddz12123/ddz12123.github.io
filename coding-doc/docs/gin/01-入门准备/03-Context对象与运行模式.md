# 1.3 Context 对象与运行模式

`c *gin.Context` 是**单次请求的上下文对象**：读参数、写响应头、回 JSON、在中间件和处理函数之间传值，全部通过它完成。每个请求都会分配独立的 `Context`，请求结束即回收。

```mermaid
flowchart LR
    Req["HTTP 请求"] --> MW["中间件（c.Set / c.Header）"]
    MW --> H["Handler（c.Param / ShouldBindJSON / c.JSON）"]
    H --> Resp["HTTP 响应"]
```

## 1. Context 常用方法速查

| 分类 | 常用方法 | 作用 |
| --- | --- | --- |
| 读参数 | `c.Param("id")` | 读取路径参数 `/users/:id` |
| 读参数 | `c.Query("q")` / `c.DefaultQuery("q", "all")` | 读取 URL 查询参数 `?q=go` |
| 读参数 | `c.PostForm("name")` / `c.FormFile("file")` | 读取表单字段 / 上传文件 |
| 读请求体 | `c.ShouldBindJSON(&req)` | 解析 JSON 请求体并校验 |
| 读请求信息 | `c.GetHeader("X-Token")`、`c.ClientIP()`、`c.Request.Method` | 读取请求头、客户端 IP、HTTP 方法 |
| 写响应 | `c.JSON`、`c.String`、`c.File`、`c.Status` | 返回响应体和状态码 |
| 写响应头 | `c.Header("X-Key", "val")` | 设置响应头（必须在写响应体前调用） |
| 流程控制 | `c.Next()`、`c.Abort()`、`c.AbortWithStatusJSON(...)` | 中间件放行 / 终止后续处理 |
| 传值 | `c.Set("k", v)` / `c.Get("k")` | 在同一请求的中间件与处理函数间传递数据 |

## 2. 完整可运行示例

下面把请求信息读取、响应头设置和 `Set/Get` 传值串起来运行：

```go
package main

import (
	"log"
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	r := gin.Default()

	// 简单中间件预览（第 4 章详解）：往 Context 里塞 request_id，并加响应头
	r.Use(func(c *gin.Context) {
		c.Set("request_id", "req-001")
		c.Header("X-App", "gin-tutorial")
		c.Next()
	})

	r.GET("/inspect/:id", func(c *gin.Context) {
		reqID, _ := c.Get("request_id") // 或直接用 c.GetString("request_id")

		c.JSON(http.StatusOK, gin.H{
			"request_id": reqID,
			"method":     c.Request.Method,
			"path":       c.Request.URL.Path,
			"id":         c.Param("id"),
			"lang":       c.DefaultQuery("lang", "zh"),
			"user_agent": c.GetHeader("User-Agent"),
			"client_ip":  c.ClientIP(),
		})
	})

	if err := r.Run(":8080"); err != nil {
		log.Fatal(err)
	}
}
```

验证：

```bash
curl -i "http://localhost:8080/inspect/42?lang=en"
```

预期响应（`User-Agent` 和 `client_ip` 会随环境变化）：

```text
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
X-App: gin-tutorial

{"client_ip":"::1","id":"42","lang":"en","method":"GET","path":"/inspect/42","request_id":"req-001","user_agent":"curl/8.x.x"}
```

说明：除了 `c.Get("k")`，Gin 还提供了带类型的快捷方法：`c.GetString("k")`、`c.GetInt("k")`、`c.GetBool("k")`（键不存在或类型不对时返回零值）。

## 3. `gin.Default()` 与 `gin.New()`

| 构造方式 | 自带中间件 | 适用场景 |
| --- | --- | --- |
| `gin.Default()` | `Logger()` + `Recovery()` | 新手与绝大多数项目 |
| `gin.New()` | 无（空引擎） | 需要自定义日志库、自定义 panic 返回格式时 |

- `Logger()`：每个请求打印方法、路径、状态码和耗时。
- `Recovery()`：处理函数发生 `panic` 时兜底返回 HTTP 500，防止整个服务崩溃退出。

用 `gin.New()` 时，记得自己挂上恢复中间件：

```go
r := gin.New()
r.Use(gin.Logger(), gin.Recovery())
```

## 4. 三种运行模式

| 模式 | 常量 | 环境变量值 | 行为差异 |
| --- | --- | --- | --- |
| 调试（默认） | `gin.DebugMode` | `debug` | 启动时打印全部路由表和警告信息 |
| 发布 | `gin.ReleaseMode` | `release` | 隐藏调试输出，适合线上生产 |
| 测试 | `gin.TestMode` | `test` | 保持安静，适合单元测试 `go test` |

**重要顺序：`gin.SetMode(...)` 必须写在 `gin.Default()` / `gin.New()` 之前。**

```go
package main

import (
	"log"
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	gin.SetMode(gin.ReleaseMode) // 必须放在创建引擎之前
	r := gin.Default()
	r.GET("/health", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{"status": "ok", "mode": gin.Mode()})
	})
	if err := r.Run(":8080"); err != nil {
		log.Fatal(err)
	}
}
```

更推荐不写死在代码里，而是通过环境变量切换：

```bash
# macOS / Linux
GIN_MODE=release go run .

# Windows PowerShell
$env:GIN_MODE="release"; go run .
```

验证 `curl http://localhost:8080/health`，预期输出：

```json
{"mode":"release","status":"ok"}
```

## 常见坑

| 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `SetMode` 写了但启动仍打印 debug 警告 | 写在 `gin.Default()` 之后了 | 移到创建引擎之前，或改用 `GIN_MODE=release` |
| 某接口 `panic` 后整个进程直接退出 | 用了 `gin.New()` 却没挂 `Recovery()` | 改用 `gin.Default()` 或手动 `r.Use(gin.Recovery())` |
| `c.Header(...)` 没出现在响应头里 | 写在 `c.JSON(...)` 之后了 | 必须在写出响应体之前设置响应头 |
| 异步 goroutine 里直接用 `c` 偶发数据错乱 | 请求结束后 `Context` 会被复用 | 传给 goroutine 前先调 `cp := c.Copy()`（见 4.1） |

## 本节小结

- 一次请求对应一个 `*gin.Context`；常用 `Param` / `Query` / `ShouldBindJSON` / `JSON` / `Header` / `Set` / `Get`。
- `gin.Default()` 自带日志与 panic 恢复；`gin.New()` 用于完全自定义中间件。
- 上线用 `GIN_MODE=release`，代码里调 `gin.SetMode` 必须在建引擎之前。
