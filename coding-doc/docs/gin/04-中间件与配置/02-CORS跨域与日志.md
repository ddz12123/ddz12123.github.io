# 4.2 CORS 跨域、`slog` 结构化日志与代理信任

## 1. CORS 机制与预检头

浏览器在 **协议 + 域名 + 端口** 任一不同时强制执行同源策略（`curl`/Postman 不执行）。携带自定义头（如 `Authorization`）、非简单方法（`PUT`/`PATCH`/`DELETE`）或 `Content-Type: application/json` 时，浏览器先发送 `OPTIONS` 预检请求。

| 响应头 | 语义 | 约束 |
| --- | --- | --- |
| `Access-Control-Allow-Origin` | 允许的来源 | 与 `Allow-Credentials: true` 同时使用时**不可为 `*`** |
| `Access-Control-Allow-Methods` | 允许的 HTTP 方法 | — |
| `Access-Control-Allow-Headers` | 允许的请求头 | 须覆盖 `Authorization`、`X-Request-Id` 等自定义头 |
| `Access-Control-Expose-Headers` | 允许前端 JS 读取的响应头 | 如 `X-Request-Id` |
| `Access-Control-Allow-Credentials` | 是否允许携带 Cookie/凭证 | `"true"` |
| `Access-Control-Max-Age` | 预检结果缓存秒数 | 如 `"600"` |
| `Vary: Origin` | 告知 CDN/代理缓存按 `Origin` 区分缓存键 | 动态回传 Origin 白名单时**必加**，防缓存投毒 |

> 官方维护库 `github.com/gin-contrib/cors` 已封装完整 CORS 规范；以下给出零第三方依赖的白名单实现便于理解全部响应头。

## 2. 代理信任与 `ClientIP()` vs `RemoteIP()`

Gin 默认信任所有代理（启动输出 `[GIN-debug] [WARNING] You trusted all proxies`），恶意客户端可直接伪造 `X-Forwarded-For: 1.2.3.4` 欺骗 `c.ClientIP()` 绕过 IP 限流/审计。

- **无反向代理（直连公网）**：`r.SetTrustedProxies(nil)`。
- **位于 Nginx / K8s Ingress 后**：传入精确内网 IP 或 CIDR，如 `r.SetTrustedProxies([]string{"127.0.0.1", "10.0.0.0/8"})`。
- `c.RemoteIP()` 返回 TCP 对端直连地址（忽略转发头）；`c.ClientIP()` 仅在直连 IP 命中可信代理列表时才读取 `X-Forwarded-For` / `X-Real-IP`。

## 3. 完整示例（白名单 CORS + `X-Request-ID` + `log/slog` JSON 日志）

```go
package main

import (
	"context"
	"crypto/rand"
	"encoding/hex"
	"log"
	"log/slog"
	"net/http"
	"os"
	"time"

	"github.com/gin-gonic/gin"
)

type ctxKey string

const requestIDKey ctxKey = "request_id"

func genRequestID() string {
	b := make([]byte, 8)
	_, _ = rand.Read(b)
	return hex.EncodeToString(b)
}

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
			c.Header("Vary", "Origin")
		}

		c.Header("Access-Control-Allow-Methods", "GET, POST, PUT, PATCH, DELETE, OPTIONS")
		c.Header("Access-Control-Allow-Headers", "Origin, Content-Type, Authorization, X-Request-Id")
		c.Header("Access-Control-Expose-Headers", "X-Request-Id")
		c.Header("Access-Control-Max-Age", "600")

		if c.Request.Method == http.MethodOptions {
			c.AbortWithStatus(http.StatusNoContent)
			return
		}
		c.Next()
	}
}

func slogMiddleware(logger *slog.Logger) gin.HandlerFunc {
	return func(c *gin.Context) {
		reqID := c.GetHeader("X-Request-Id")
		if reqID == "" {
			reqID = genRequestID()
		}
		c.Header("X-Request-Id", reqID)
		c.Set("request_id", reqID)
		// 注入标准 context.Context，供下游 service/repo 日志与链路使用
		c.Request = c.Request.WithContext(context.WithValue(c.Request.Context(), requestIDKey, reqID))

		start := time.Now()
		path := c.Request.URL.Path
		query := c.Request.URL.RawQuery

		c.Next()

		attrs := []any{
			"request_id", reqID,
			"status", c.Writer.Status(),
			"method", c.Request.Method,
			"path", path,
			"query", query,
			"ip", c.ClientIP(),
			"bytes", c.Writer.Size(),
			"latency_ms", float64(time.Since(start).Microseconds()) / 1000.0,
		}
		if errs := c.Errors.ByType(gin.ErrorTypePrivate).String(); errs != "" {
			attrs = append(attrs, "err", errs)
			logger.Error("http_request", attrs...)
			return
		}
		logger.Info("http_request", attrs...)
	}
}

func main() {
	logger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{Level: slog.LevelInfo}))

	r := gin.New()
	if err := r.SetTrustedProxies([]string{"127.0.0.1"}); err != nil {
		log.Fatal(err)
	}
	r.Use(
		gin.Recovery(),
		slogMiddleware(logger),
		corsMiddleware([]string{"http://localhost:5173", "https://app.example.com"}),
	)

	r.GET("/hello", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{"message": "hello cors"})
	})

	if err := r.Run(":8080"); err != nil {
		log.Fatal(err)
	}
}
```

> 中间件顺序：`corsMiddleware` 位于 `slogMiddleware` 之后，故 `OPTIONS` 预检同样会被记录；若需保证 Recovery 返回的 500 也带 CORS 头，可将 `corsMiddleware` 移至 `Recovery()` 之前（更外层）。

## 4. `curl` 验证

```bash
curl -i -X OPTIONS http://localhost:8080/hello \
  -H "Origin: http://localhost:5173" \
  -H "Access-Control-Request-Method: GET"

curl -i http://localhost:8080/hello -H "Origin: https://evil.example.com"
```

第 1 条返回 `204 No Content` 且带完整 `Access-Control-Allow-*` + `Vary: Origin`；第 2 条无 `Access-Control-Allow-Origin` 响应头。

## 常见坑

| 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| 带 Cookie 时浏览器拒绝 `*` | `Allow-Origin: *` 与 `Allow-Credentials: true` 冲突 | 使用白名单回传具体 `Origin` 并加 `Vary: Origin` |
| 前端 JS 读取不到 `X-Request-Id` | 未设置 `Access-Control-Expose-Headers` | 显式列出自定义响应头 |
| 攻击者伪造 `X-Forwarded-For` 绕过限流 | 未配置 `SetTrustedProxies` | 无代理设 `nil`，有代理设精确 CIDR |
| 日志中遗漏查询参数或出现敏感 token | 记录了完整 `Authorization` 头或未脱敏 query | 仅记录必要字段，严禁将 token/密码写入日志 |

## 本节小结

- CORS 动态白名单必须附带 `Vary: Origin`，预检 `OPTIONS` 直接 `AbortWithStatus(204)`。
- 生产日志优先使用 Go 标准库 `log/slog` JSON 输出，关联 `request_id`、`status`、`bytes`、`latency_ms` 与 `ClientIP()`。
- 启动时显式调用 `SetTrustedProxies`（无代理传 `nil`，有代理传 CIDR）。
