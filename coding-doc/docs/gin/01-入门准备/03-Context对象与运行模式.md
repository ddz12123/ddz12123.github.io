# 1.3 Context 对象、Engine 选项与运行模式

`*gin.Context` 封装了单次 HTTP 请求的读写入口、响应写入器（`gin.ResponseWriter`）、处理器链游标（`handlers`/`index`）、请求级键值存储（`Keys`）与错误收集切片（`Errors`）。

```mermaid
flowchart LR
    Pool["sync.Pool 取 Context"] --> MW["中间件（c.Set / c.Header）"]
    MW --> H["Handler（Bind / c.JSON）"]
    H --> Reset["reset() 并归还 sync.Pool"]
```

## 1. `*gin.Context` 核心字段与方法

| 分类 | 方法 / 字段 | 语义与注意事项 |
| --- | --- | --- |
| 路由/查询/表单 | `c.Param("id")`、`c.Query("q")`、`c.DefaultQuery`、`c.PostForm`、`c.FormFile` | 返回原始字符串或 `*multipart.FileHeader` |
| 绑定与校验 | `c.ShouldBindJSON`、`c.ShouldBindQuery`、`c.ShouldBindUri`、`c.ShouldBindHeader` | 仅返回 `error`，由业务决定响应格式 |
| 请求元数据 | `c.Request`（原生 `*http.Request`）、`c.GetHeader`、`c.ClientIP()`、`c.RemoteIP()` | `ClientIP()` 受 `SetTrustedProxies` 与 `ForwardedByClientIP` 控制 |
| **向下游传 `context.Context`** | **`c.Request.Context()`** | 传给 GORM `WithContext`、Redis、下游 HTTP 请求；客户端断开/超时时自动取消 |
| 响应写入 | `c.JSON`、`c.PureJSON`、`c.String`、`c.Data`、`c.File`、`c.Status` | `c.Header(...)` 须在写出响应体**之前**调用 |
| 流程控制 | `c.Next()`、`c.Abort()`、`c.AbortWithStatusJSON(...)` | 详见 4.1 处理器链机制 |
| 键值传递 | `c.Set(k, v)`、`c.Get(k)`、`c.MustGet(k)`、`c.GetString`/`GetInt`/`GetBool` | **非并发安全**；仅限单次请求同步调用链，`MustGet` 键不存在会 `panic` |
| 错误收集 | `c.Error(err)`、`c.Errors` | 将错误挂入请求上下文供日志中间件统一采集 |

> **关键区别**：`c`（`*gin.Context`）是请求级 Gin 对象；**向数据库/RPC 层传递超时与取消信号时，应传 `c.Request.Context()`**（标准库 `context.Context`），不要将 `*gin.Context` 泄漏进 `service` 或 `repository` 层。

## 2. `sync.Pool` 复用与 `c.Copy()`

Gin 在请求结束时调用 `c.reset()` 并将其放回 `sync.Pool`，随后**立即被其他请求复用**。若在 handler 内启动异步 goroutine：

```go
r.GET("/async", func(c *gin.Context) {
	cp := c.Copy() // 拷贝只读快照（保留 Request、Params、Keys 的浅拷贝副本）
	go func() {
		log.Println("async path:", cp.Request.URL.Path, "reqID:", cp.GetString("request_id"))
	}()
	c.JSON(http.StatusAccepted, gin.H{"status": "accepted"})
})
```

`c.Copy()` 精确行为：
- 会把 `cp.Writer` 置为空实现、清空 `cp.handlers` 并设 `cp.index = abortIndex`（**异步 goroutine 不能再向客户端写响应或调 `c.Next()`**）；
- 复制 `Keys` map 与 `Params` 切片结构（但若 `Keys` 里存的是**可变指针/引用对象**，仍需自行保证并发安全）；
- **注意**：`c.Request.Context()` 在原 HTTP 请求返回后会被 `net/http` 立即 `cancel`！若后台 goroutine 需要执行 DB/HTTP 异步任务，应使用 `context.WithoutCancel(c.Request.Context())`（Go 1.21+）或 `context.WithTimeout(context.Background(), ...)`。

## 3. `gin.Default()` vs `gin.New()` 与 Engine 关键开关

| 构造 / 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `gin.Default()` | `Logger()` + `Recovery()` | 内置访问日志与 `panic` 恢复（500） |
| `gin.New()` | 无中间件 | 需自行 `r.Use(...)` 挂载 Recovery 与日志 |
| `r.RedirectTrailingSlash` | `true` | `/foo/` 未匹配而 `/foo` 存在时返回 301/307 重定向 |
| `r.RedirectFixedPath` | `false` | 尝试忽略大小写/多余斜杠做路由修正重定向 |
| `r.HandleMethodNotAllowed` | `false` | 设为 `true` 时，路径存在但方法不匹配走 `NoMethod`（405）而非 `NoRoute`（404） |
| `r.ForwardedByClientIP` | `true` | 是否从 `X-Forwarded-For` / `X-Real-IP` 解析客户端 IP |
| `r.MaxMultipartMemory` | `32 << 20`（32 MiB） | multipart 内存缓冲阈值（超出落临时盘，非上传上限） |

## 4. 三种运行模式与设置顺序

| 模式 | 常量 | `GIN_MODE` | 差异 |
| --- | --- | --- | --- |
| 调试（默认） | `gin.DebugMode` | `debug` | 打印路由注册表与调试警告 |
| 发布 | `gin.ReleaseMode` | `release` | 静音调试输出（生产必开） |
| 测试 | `gin.TestMode` | `test` | 静音调试输出（单元测试使用） |

**顺序要求**：`gin.SetMode(...)` 必须在 `gin.Default()` / `gin.New()` **之前**调用（否则引擎初始化时的警告与路由调试标记已生效）。生产推荐通过环境变量 `GIN_MODE=release` 注入。

## 5. 完整示例

```go
package main

import (
	"log"
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	gin.SetMode(gin.ReleaseMode)
	r := gin.Default()
	if err := r.SetTrustedProxies(nil); err != nil {
		log.Fatal(err)
	}

	r.Use(func(c *gin.Context) {
		c.Set("request_id", "req-001")
		c.Header("X-App", "gin-tutorial")
		c.Next()
	})

	r.GET("/inspect/:id", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{
			"request_id": c.GetString("request_id"),
			"method":     c.Request.Method,
			"path":       c.Request.URL.Path,
			"id":         c.Param("id"),
			"lang":       c.DefaultQuery("lang", "zh"),
			"user_agent": c.GetHeader("User-Agent"),
			"client_ip":  c.ClientIP(),
			"mode":       gin.Mode(),
		})
	})

	if err := r.Run(":8080"); err != nil {
		log.Fatal(err)
	}
}
```

## 常见坑

| 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| 后台 goroutine 读取 `c.Param` 或 `c.Keys` panic / 串数据 | 请求结束 `c` 被归还 `sync.Pool` 复用 | 调用 `cp := c.Copy()`；后台 DB/HTTP 使用 `context.WithoutCancel(c.Request.Context())` |
| `c.Header(...)` 未出现在响应中 | 在 `c.JSON(...)` / `c.String(...)` 写出响应体后设置 | 响应头必须在写响应体之前设定 |
| `gin.SetMode` 未抑制启动 debug 日志 | 写在 `gin.Default()` 之后 | 移到创建引擎前或设 `GIN_MODE=release` |
| `gin.New()` 某接口 `panic` 导致进程退出 | 未挂载 `gin.Recovery()` | 补充 `r.Use(gin.Recovery())` 或 `gin.CustomRecovery(...)` |

## 本节小结

- `*gin.Context` 由 `sync.Pool` 复用：同步链路内使用，跨 goroutine 必 `c.Copy()`；向下游库传 `c.Request.Context()`。
- `gin.Default()` 含 `Logger` + `Recovery`；`gin.SetMode` 必须早于引擎初始化。
- 生产环境配置 `GIN_MODE=release` 与 `SetTrustedProxies`。
