# 1.1 认识 Gin

Gin 是基于 Go 标准库 `net/http` 的 Web 框架，封装路由、参数读取、响应与校验。处理函数只写业务逻辑，公共处理由框架完成。

## 一、手写 HTTP 服务要处理的事

用标准库写 `GET /hello` 返回 JSON：

```go
package main

import (
	"fmt"
	"net/http"
)

func main() {
	http.HandleFunc("/hello", func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(http.StatusOK)
		fmt.Fprint(w, `{"message":"hello"}`)
	})
	http.ListenAndServe(":8080", nil)
}
```

| 要做的事 | 手写要处理的事 |
|-----------|--------------|
| 路由 | 每个路径对应哪个函数？`/users/42` 这种带参数的路径怎么匹配？ |
| 读参数 | URL 查询参数、POST 表单、JSON 请求体，格式各不相同，要逐个解析 |
| 回响应 | 每次都要设 `Content-Type`、写状态码、把数据转成 JSON 字符串 |
| 校验参数 | 参数缺了、类型错了，要自己判断并回错误 |
| 公共逻辑 | 登录鉴权、记日志、跨域头，每个接口都要重复写 |

## 二、Gin 是什么

- 开源 Go Web 框架，官网与源码：<https://github.com/gin-gonic/gin>
- 基于 `net/http`，是在标准库之上的一层封装。
- 特点：**快**（路由性能是它出名的原因之一）、**简单**（核心 API 不多）、**生态熟**（大量中文教程和开源项目使用）。

## 三、Gin 帮你做的事

1. **路由**：`r.GET("/users/:id", ...)` 注册路由，`:id` 自动匹配路径参数。
2. **读参数**：`c.Param("id")` 取路径参数，`c.Query("q")` 取查询参数，`c.ShouldBindJSON(&v)` 把 JSON 请求体读成结构体。
3. **回响应**：`c.JSON(200, gin.H{"message": "hi"})` 完成状态码、Content-Type 与 JSON 序列化。
4. **参数校验**：结构体标签 `binding:"required,min=2"` 自动校验，并指出出错字段。
5. **中间件**：鉴权、日志、CORS 写一次、多处生效（见 4.1）。

注意：Gin 不处理数据库与业务逻辑，数据库访问另行实现（如 GORM），业务正确性由处理函数保证。

## 四、什么时候用 Gin，什么时候用标准库

| 场景 | 建议 |
|------|------|
| 简单接口服务、要快速上线、团队小 | Gin 很合适，本教程走的就是这条线 |
| 只写一个极小的转发/健康检查服务 | 标准库也够，少一个依赖 |
| 需要服务端渲染页面、template 功能多 | 可以用 Gin（它支持模板），但新手先学 JSON 接口 |

## 本节小结

- Gin 是建在标准库之上的 Web 框架，处理路由、参数、响应、校验。
- 框架不写业务，也不连数据库。
- 前置：Go 基础与 HTTP 基础，不足时先看 [Go 教程](../../go/)。
