# 1.3 Context 对象与运行模式

`c *gin.Context` 是每个请求的处理上下文：读参数、回响应、设响应头、中间件之间传数据都通过它。处理函数签名始终为 `func(c *gin.Context)`。

## 一、Context 常用方法

| 需求 | 方法 |
|------|------|
| 取 URL 路径参数（如 `/users/42` 里的 42） | `c.Param("id")` |
| 取查询参数（`?q=go`） | `c.Query("q")`、`c.DefaultQuery("q", "默认值")` |
| 读 JSON 请求体 | `c.ShouldBindJSON(&v)` |
| 回 JSON 响应 | `c.JSON(状态码, 数据)` |
| 设响应头 | `c.Header("X-Name", "value")` |
| 中间件之间传递数据 | `c.Set("key", 值)` / `c.Get("key")` |

```go
func(c *gin.Context) {
	// 函数体
}
```

```go
c.Param("id")      // 路径参数：/users/:id 里的 :id
c.Query("q")       // 查询参数：?q=go（没有就是空字符串）
c.DefaultQuery("q", "none")  // 查询参数没有时用 "none"
c.JSON(200, gin.H{"ok": true})  // 状态码 + JSON 内容，一行回响应
c.Header("X-Powered-By", "gin-tutorial")  // 给响应加一个响应头
```

前三个方法取参数，后两个回响应、设响应头。

## 二、gin.Default() 与 gin.New()

```go
r1 := gin.Default()  // 带日志中间件 + 崩溃恢复中间件
r2 := gin.New()      // 什么中间件都不带，干净的空引擎
```

`Default()` 预装：

- **日志中间件**：每条请求打印方法、路径、状态码、耗时。
- **恢复中间件（Recovery）**：处理函数 panic 时接住并回 500，服务不因单个接口崩溃而停止。

`New()` 不预装中间件，适合自己控制中间件顺序时使用。新手项目用 `Default()`。

## 三、运行模式

三种模式决定日志详细程度：

| 模式 | 常量 | 使用场景 |
|------|------|-----------|
| 调试模式（默认） | `gin.DebugMode` | 本地开发：打印详细日志 |
| 发布模式 | `gin.ReleaseMode` | 正式上线：关掉调试日志 |
| 测试模式 | `gin.TestMode` | 自动化测试 |

`gin.SetMode(...)` 必须在创建引擎**之前**执行：

```go
package main

import "github.com/gin-gonic/gin"

func main() {
	gin.SetMode(gin.ReleaseMode) // 发布模式：上线时用
	r := gin.Default()
	r.GET("/hello", func(c *gin.Context) {
		c.JSON(200, gin.H{"message": "hello gin"})
	})
	r.Run(":8080")
}
```

也可用环境变量：`GIN_MODE=release go run .`。不设置时为默认 Debug 模式。

## 新手常见坑

| 现象 | 原因 | 解决 |
|------|------|------|
| 改了模式不生效 | `SetMode` 写在建引擎之后，建引擎那一刻已打出的警告改不回来 | 在建引擎前调 `gin.SetMode(...)` |
| 某个接口报错后整个服务停了 | 用了 `gin.New()` 且没加 Recovery 中间件 | 改用 `gin.Default()`，或加 `r.Use(gin.Recovery())` |
| 发布后日志刷屏 | 还在 Debug 模式 | 上线前 `gin.SetMode(gin.ReleaseMode)` |

## 本节小结

- `c *gin.Context`：读参数、回响应、传数据都靠它。
- `gin.Default()` = 引擎 + 日志 + 崩溃恢复。
- `gin.SetMode()` 切换调试/发布/测试模式，在建引擎之前执行。
