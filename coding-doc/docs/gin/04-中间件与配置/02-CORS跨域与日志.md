# 4.2 CORS 跨域与请求日志

前后端分离开发时，浏览器常因“同源策略”拦截接口响应。本节写出**支持域名白名单的 CORS 中间件**，以及记录关键字段的**自定义请求日志中间件**。

## 1. 什么是跨域与预检请求

只要 **协议、域名、端口** 三者有一个不同就算跨域（例如前端 `http://localhost:5173` 请求后端 `http://localhost:8080`）。

- 非简单请求（如带 `Content-Type: application/json` 或自定义头 `Authorization`）时，浏览器会先发一次 **`OPTIONS` 预检请求**；
- 服务器必须返回允许的响应头，浏览器才放行真正请求。

| 响应头 | 作用 |
| --- | --- |
| `Access-Control-Allow-Origin` | 允许的来源（如 `http://localhost:5173`；仅本地测试才用 `*`） |
| `Access-Control-Allow-Methods` | 允许的 HTTP 方法 |
| `Access-Control-Allow-Headers` | 允许的请求头（如 `Content-Type, Authorization`） |
| `Access-Control-Allow-Credentials` | 设为 `true` 时允许携带 Cookie（此时 Origin **不能**写成 `*`） |
| `Access-Control-Max-Age` | 预检结果缓存秒数，减少重复 OPTIONS 请求 |

## 2. 完整可运行示例（白名单 CORS + 结构化请求日志）

```go
package main

import (
	"log"
	"net/http"
	"time"

	"github.com/gin-gonic/gin"
)

// 支持白名单和 Credentials 的 CORS 中间件
func corsMiddleware(allowedOrigins []string) gin.HandlerFunc {
	allowSet := make(map[string]bool, len(allowedOrigins))
	for _, o := range allowedOrigins {
		allowSet[o] = true
	}

	return func(c *gin.Context) {
		origin := c.GetHeader("Origin")
		if allowSet["*"] {
			c.Header("Access-Control-Allow-Origin", "*")
		} else if origin != "" && allowSet[origin] {
			c.Header("Access-Control-Allow-Origin", origin)
			c.Header("Access-Control-Allow-Credentials", "true")
			// 告知缓存/CDN：响应因 Origin 不同而不同
			c.Header("Vary", "Origin")
		}

		c.Header("Access-Control-Allow-Methods", "GET, POST, PUT, PATCH, DELETE, OPTIONS")
		c.Header("Access-Control-Allow-Headers", "Origin, Content-Type, Authorization, X-Request-Id")
		c.Header("Access-Control-Max-Age", "600")

		if c.Request.Method == http.MethodOptions {
			c.AbortWithStatus(http.StatusNoContent)
			return
		}
		c.Next()
	}
}

// 自定义请求日志中间件
func accessLogMiddleware() gin.HandlerFunc {
	return func(c *gin.Context) {
		start := time.Now()
		path := c.Request.URL.Path
		query := c.Request.URL.RawQuery

		c.Next()

		latency := time.Since(start)
		status := c.Writer.Status()
		if query != "" {
			path = path + "?" + query
		}
		log.Printf(
			"status=%d method=%s path=%s ip=%s latency=%s err=%q",
			status,
			c.Request.Method,
			path,
			c.ClientIP(),
			latency,
			c.Errors.ByType(gin.ErrorTypePrivate).String(),
		)
	}
}

func main() {
	r := gin.New()
	r.Use(gin.Recovery(), accessLogMiddleware())

	// 默认不要信任所有代理头（否则客户端可伪造 X-Forwarded-For）；部署在 Nginx 后填 Nginx IP
	if err := r.SetTrustedProxies([]string{"127.0.0.1"}); err != nil {
		log.Fatal(err)
	}

	// 只放行指定的两个前端地址（本地调试需要临时放开可传 []string{"*"}）
	r.Use(corsMiddleware([]string{
		"http://localhost:5173",
		"https://app.example.com",
	}))

	r.GET("/hello", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{"message": "hello cors"})
	})

	if err := r.Run(":8080"); err != nil {
		log.Fatal(err)
	}
}
```

## 3. 验证与预期输出

```bash
# 1. 模拟允许来源的预检请求
curl -i -X OPTIONS http://localhost:8080/hello \
  -H "Origin: http://localhost:5173" \
  -H "Access-Control-Request-Method: GET"

# 2. 模拟允许来源的正式请求
curl -i http://localhost:8080/hello -H "Origin: http://localhost:5173"

# 3. 模拟不在白名单的来源
curl -i http://localhost:8080/hello -H "Origin: https://evil.example.com"
```

第 1 条返回 `HTTP/1.1 204 No Content`，且含：

```text
Access-Control-Allow-Credentials: true
Access-Control-Allow-Headers: Origin, Content-Type, Authorization, X-Request-Id
Access-Control-Allow-Methods: GET, POST, PUT, PATCH, DELETE, OPTIONS
Access-Control-Allow-Origin: http://localhost:5173
Access-Control-Max-Age: 600
Vary: Origin
```

第 3 条不会返回 `Access-Control-Allow-Origin`，浏览器就会拦截其 JS 读取响应。

服务端终端日志输出：

```text
status=204 method=OPTIONS path=/hello ip=::1 latency=11.4µs err=""
status=200 method=GET path=/hello ip=::1 latency=32.8µs err=""
```

## 常见坑

| 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `curl` 能通，浏览器报 CORS 错误 | 同源策略只由浏览器强制执行 | 必须用浏览器或 `curl -i -X OPTIONS` 核对响应头 |
| 带 Cookie 时浏览器报 `wildcard '*' cannot be used` | 同时返回了 `Allow-Origin: *` 和 `Allow-Credentials: true` | 改用白名单返回具体的请求 `Origin` |
| 前端报自定义头 `X-Token` 不允许 | `Allow-Headers` 里漏了该请求头 | 把前端会发的自定义头全部加进 `Allow-Headers` |
| 启动报 `[GIN-debug] [WARNING] You trusted all proxies` | Gin 默认信任所有代理 | 显式调用 `r.SetTrustedProxies(nil)` 或填写反向代理 IP |

## 本节小结

- 跨域由浏览器触发；生产环境用 **Origin 白名单 + `Vary: Origin`**，不要裸用 `*`。
- CORS 中间件要拦截 `OPTIONS` 预检并直接 `AbortWithStatus(204)`。
- 自定义日志中间件在 `c.Next()` 后采集状态码、耗时、`c.ClientIP()` 和 `c.Errors`。
- 部署时记得配置 `SetTrustedProxies`，避免客户端伪造 IP。
