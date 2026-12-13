# 4.2 CORS 跨域与请求日志

> 本节目标：搞懂浏览器报"跨域错误"的原因，亲手给接口加上 CORS 响应头，并学会用中间件统一记请求日志。

## 一、先弄懂：什么是跨域

浏览器同源策略要求：网页所在源（协议+域名+端口）和接口所在源不同，就不许网页的 JS 读取接口响应。

典型场景：前端页面跑在 `http://localhost:5173`（Vite 开发服务器），调你的接口 `http://localhost:8080/api/...`——端口不同，就算跨域。浏览器会先发一个 `OPTIONS` 预检请求，问服务器"允不允许这个来源访问"，服务器不点头，前端就报错（控制台里常见的 `Access to XMLHttpRequest ... has been blocked by CORS policy`）。

解决办法：服务器响应时带上这几个头，明确告诉浏览器"这个来源可以访问"：

| 响应头 | 含义 |
|--------|------|
| `Access-Control-Allow-Origin` | 允许哪个来源访问（如 `http://localhost:5173`，或开发期临时用 `*`） |
| `Access-Control-Allow-Methods` | 允许哪些方法（GET、POST、PUT、DELETE、OPTIONS） |
| `Access-Control-Allow-Headers` | 允许请求带哪些头（如 `Content-Type`、`X-Token`） |

## 二、手写一个 CORS 中间件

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

验证：带上 `Origin` 头请求，响应里应能看到 `Access-Control-Allow-Origin`：

```bash
curl -i http://localhost:8080/hello -H "Origin: http://localhost:5173"
```

响应头中会出现 `Access-Control-Allow-Origin: *` 就说明生效。

> ⚠️ `*` 表示允许任意来源，**只适合本地开发**。正式项目必须写具体的前端域名（如 `https://your-frontend.com`），并按需限制方法与请求头。千万别把 `*` 带去生产。

## 三、请求日志：自己记一份可控的日志

`gin.Default()` 自带的日志已经够用了（每请求一行）。但有时你想多记点东西（比如用户 id、耗时），照 4.1 的骨架自己写即可：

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

挂载：`r.Use(requestLogMiddleware())`。正式项目建议换成结构化日志库，但骨架不变。

## 新手常见坑

| 现象 | 原因 | 解决 |
|------|------|------|
| 前端报 CORS 错误，本机 curl 一切正常 | curl 不受浏览器同源策略限制，不会报跨域 | 用浏览器验证；给接口加上本节 CORS 中间件 |
| 预检 OPTIONS 请求返回 404 | 没有处理 OPTIONS，Gin 按未注册路径回 404 | CORS 中间件里拦截 OPTIONS 直接回 204 |
| 生产环境用了 `*` 被安全检查拦下 | `*` 允许任意站点调用你的接口 | 改成具体前端域名白名单 |

## 练习

**1. 动手**：跑本节代码，用带 `Origin` 头的 curl 确认响应头里有跨域三件套。

**2. 思考**：为什么只有浏览器环境会遇到跨域，curl 和 Postman 不会？

<details>
<summary>点击查看练习 2 答案</summary>

同源策略是浏览器自己实行的安全规则，curl/Postman 这类工具没有这条限制，它们想请求哪个源都行。所以接口调试时 curl 正常，不代表浏览器里正常——跨域问题只能在浏览器里复现和验证。

</details>

## 本节小结

- 跨域 = 前后端不同源；浏览器先发 OPTIONS 预检，服务器回允许头才放行读取
- CORS 中间件统一加三个响应头，并拦截 OPTIONS 回 204
- 开发期可用 `*`，生产必须收紧为具体域名

下一节：[4.3 配置读取与程序退出处理](03-配置读取与程序退出处理.md)