# 青峰Swag快速接入

[青峰Swag](https://github.com/buyfakett/qingfeng)（`github.com/buyfakett/qingfeng`）是一个 Swagger UI 的替代方案。

跟传统的 `swag init + gin-swagger` 相比，它有两个好处：

- 内置生成器：不用安装 `swag` CLI，服务启动时自动解析注释生成 OpenAPI 文档。
- UI 更现代：支持三种主题、深浅色、在线调试、全局请求头和多环境切换。

这个章节参考 gin-app 项目的配置方式，从最小接入讲到工程化配置。

## 一、安装依赖

```bash
go get github.com/buyfakett/qingfeng@latest
```

当前示例使用 `v1.7.0`，它内部依赖 `swag v2`，会随 `go get` 一起装上。

## 二、给 main.go 写全局注释

Swag 的注释就是文档元信息，写在 `main` 函数上方：

```go
package main

import (
	"github.com/gin-gonic/gin"
	qingfeng "github.com/buyfakett/qingfeng"
)

// @title gin-app API
// @version 1.0.0
// @description 基于 Gin 的企业级 Go Web 脚手架
// @securityDefinitions.apikey BearerAuth
// @in header
// @name Authorization
// @description 登录后携带：Bearer Token
func main() {
	r := gin.Default()
	// ...
}
```

几个关键点：

| 注释 | 作用 |
|------|------|
| `@title` | 文档标题 |
| `@version` | 文档版本 |
| `@description` | 文档描述 |
| `@securityDefinitions.apikey` | 声明一个 API Key 鉴权方案 |
| `@in header` + `@name Authorization` | 告诉文档在请求头里携带 `Authorization` |

有了 `BearerAuth` 之后，接口只要加一行 `@Security BearerAuth`，文档里就会标出该接口需要鉴权；调试时再配合全局请求头带上 Token。

## 三、注册文档路由

在 `main` 里加一行：

```go
// AutoGenerate 开启后，启动时自动解析注释生成 OpenAPI 3.0 文档
r.GET("/doc/*any", qingfeng.Handler(qingfeng.Config{
	Title:         "gin-app API",
	Description:   "基于 Gin 的企业级 Go Web 脚手架",
	Version:       "1.0.0",
	BasePath:      "/doc",
	AutoGenerate:  true,
	SwagSearchDir: "cmd/server,internal/handler",
	SwagOutputDir: "./docs",
	EnableDebug:   true,
}))
```

注意这里是 `GET /doc/*any`，不是 `/doc`。`*any` 用来同时承载首页、`swagger.json` 和主题静态资源。

如果你的项目是单文件结构（`main.go` 在根目录），把目录配置改成：

```go
SwagSearchDir: ".",
SwagOutputDir: "./docs",
```

## 四、给接口写注解

以查询示例详情为例：

```go
// Get GET /api/v1/examples/:id
// @Summary 获取示例详情
// @Tags 示例
// @Param id path int true "示例 ID"
// @Router /api/v1/examples/{id} [get]
func (h *ExampleHandler) Get(c *gin.Context) {
	// ...
}
```

需要登录的接口再加一行：

```go
// @Summary 获取当前登录用户
// @Tags 示例
// @Security BearerAuth
// @Router /api/v1/me [get]
func (h *ExampleHandler) Me(c *gin.Context) {
	// ...
}
```

最容易出错的是 `@Router`：

- 路径必须写完整的 URL，**包含路由组前缀**。Gin 分组注册的 `/examples/:id` 在文档里要写成 `/api/v1/examples/{id}`。
- 路径参数用 `{id}`，不是 `:id`。
- 方法写在最后，用方括号包起来，例如 `[get]`、`[post]`。

## 五、启动并访问

```bash
go run ./cmd/server
```

然后打开：

```text
http://localhost:8080/doc/
```

首次启动时终端会打印 `[QingFeng] 正在生成 API 文档...`，说明内置生成器在工作。

## 六、主题和在线调试

`qingfeng.Config` 支持这些常用项：

| 配置 | 说明 |
|------|------|
| `UITheme` | `qingfeng.ThemeDefault` / `ThemeMinimal` / `ThemeModern` |
| `EnableDebug` | 是否开启在线调试，默认值在结构体零值下是 `false`，要显式打开 |
| `DarkMode` | 是否默认深色模式 |
| `GlobalHeaders` | 所有请求自动带的请求头 |
| `Environments` | 多环境 baseURL 切换 |

主题也可以在地址栏临时切：

```text
http://localhost:8080/doc/?theme=modern
```

全局请求头示例：

```go
GlobalHeaders: []qingfeng.Header{
	{Key: "Authorization", Value: "Bearer your-token"},
	{Key: "X-API-Key", Value: "your-api-key"},
},
```

`EnableDebug` 有个坑：直接构造 `qingfeng.Config{}` 时它是 `false`，如果希望文档页能发请求，必须显式写 `EnableDebug: true`。下一节会有更完整的工程化写法。
