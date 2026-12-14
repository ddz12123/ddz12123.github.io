# 4.2 CORS 跨域与请求日志

同源策略要求：网页所在源（协议+域名+端口）与接口所在源不同，浏览器不许网页 JS 读取接口响应。服务器在响应中加 CORS 允许头，浏览器才放行读取。

## 一、跨域与预检

前端跑在 `http://localhost:5173`（Vite 开发服务器）、接口在 `http://localhost:8080/api/...` 时，端口不同即跨域。浏览器先发 `OPTIONS` 预检请求询问是否允许该来源访问；服务器不允许时前端报错（控制台常见 `Access to XMLHttpRequest ... has been blocked by CORS policy`）。

服务器响应加三个头表明允许：

| 响应头 | 含义 |
|--------|------|
| `Access-Control-Allow-Origin` | 允许哪个来源访问（如 `http://localhost:5173`，或开发期临时用 `*`） |
| `Access-Control-Allow-Methods` | 允许哪些方法（GET、POST、PUT、DELETE、OPTIONS） |
| `Access-Control-Allow-Headers` | 允许请求带哪些头（如 `Content-Type`、`X-Token`） |

## 二、CORS 中间件

```go
package main

import "github.com/gin-gonic/gin"

func corsMiddleware() gin.HandlerFunc {
	return func(c *gin.Context) {
		c.Writer.Header().Set("Access-Control-Allow-Origin", "*")
		c.Writer.Header().Set("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE, OPTIONS")
		c.Writer.Header().Set("Access-Control-Allow-Headers", "Content-Type, X-Token")

		// 浏览器的预检请求是 OPTIONS：直接回 204 放行结束、不走业务接口（这会拦下所有 OPTIONS 请求——本教程没有真正的 OPTIONS 接口，所以这样最简单）
		if c.Request.Method == "OPTIONS" {
			c.AbortWithStatus(204)
			return
		}
		c.Next()
	}
}

func main() {
	r := gin.Default()
	r.Use(corsMiddleware())
	r.GET("/hello", func(c *gin.Context) {
		c.JSON(200, gin.H{"message": "hello gin"})
	})
	r.Run(":8080")
}
```

验证：

```bash
curl -i http://localhost:8080/hello -H "Origin: http://localhost:5173"
```

响应头出现 `Access-Control-Allow-Origin: *` 即生效。

`*` 允许任意来源，**只适合本地开发**。正式项目写具体前端域名（如 `https://your-frontend.com`），并按需限制方法与请求头，不要把 `*` 带去生产。

## 三、请求日志中间件

`gin.Default()` 自带日志（每请求一行）。需多记字段（如用户 id、耗时）时按中间件骨架（见 4.1）写后段：

```go
func requestLogMiddleware() gin.HandlerFunc {
	return func(c *gin.Context) {
		// 请求进来前什么都不做
		c.Next()
		// 处理完、响应已决定后记一行：方法 路径 状态码
		println("[log]", c.Request.Method, c.Request.URL.Path, c.Writer.Status())
	}
}
```

挂载：`r.Use(requestLogMiddleware())`。正式项目建议换成结构化日志库，骨架不变。

## 新手常见坑

| 现象 | 原因 | 解决 |
|------|------|------|
| 前端报 CORS 错误，本机 curl 一切正常 | curl 不受浏览器同源策略限制，不会报跨域 | 用浏览器验证；给接口加 CORS 中间件 |
| 预检 OPTIONS 请求返回 404 | 没有处理 OPTIONS，Gin 按未注册路径回 404 | CORS 中间件里拦截 OPTIONS 直接回 204 |
| 生产环境用了 `*` 被安全检查拦下 | `*` 允许任意站点调用接口 | 改成具体前端域名白名单 |

## 本节小结

- 跨域 = 前后端不同源；浏览器先发 OPTIONS 预检，服务器回允许头才放行读取。
- CORS 中间件统一加三个响应头，并拦截 OPTIONS 回 204。
- 开发期可用 `*`，生产收紧为具体域名。
