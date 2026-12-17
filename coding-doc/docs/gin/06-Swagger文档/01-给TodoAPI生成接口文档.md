# 6.1 Swagger 接口文档生成

接口写好后，可以通过**注释自动生成在线接口文档（OpenAPI）**，前端同事打开网页就能看参数、看返回字段、甚至直接发请求调试。

本节直接对接第 5 章的 **Todo API**（`/api/v1/todos`），使用青峰 Swag（`github.com/buyfakett/qingfeng`）：它在服务启动时自动扫描注释并生成文档，不用额外装命令行工具。

## 1. 安装依赖

在 5.1 的 `gin-todo` 项目目录执行：

```bash
go get github.com/buyfakett/qingfeng@latest
```

## 2. 全局注释与文档路由

在 `main()` 正上方写全局注释，并在 `setupRouter()` 里注册 `/doc/*any` 路由：

```go
package main

import (
	"github.com/buyfakett/qingfeng"
	"github.com/gin-gonic/gin"
)

// @title Todo API
// @version 1.0.0
// @description 第 5 章 Todo RESTful 接口示例：注释自动生成文档并支持在线调试
func main() {
	// ... 与 5.1 相同的启动逻辑 ...
}
```

在 `setupRouter(store *TodoStore)` 中注册文档路由：

```go
r.GET("/doc/*any", qingfeng.Handler(qingfeng.Config{
	Title:         "Todo API",
	Description:   "第 5 章 Todo RESTful 接口文档",
	Version:       "1.0.0",
	BasePath:      "/doc",
	AutoGenerate:  true,     // 启动时自动扫描注释并生成 OpenAPI 文档
	SwagSearchDir: ".",      // 扫描注释的目录（多目录项目按需调整）
	SwagOutputDir: "./docs", // 生成的 swagger.json 输出目录
	EnableDebug:   true,     // 允许在文档页直接发送真实请求调试（默认 false）
}))
```

| 配置项 | 作用 |
| --- | --- |
| `BasePath` | 文档访问前缀，与路由 `/doc/*any` 保持一致 |
| `AutoGenerate` | 设为 `true` 时，每次启动服务自动重新解析注释 |
| `SwagSearchDir` | 搜索注解的目录，必须能扫描到带全局注释的 `main.go` |
| `SwagOutputDir` | 文档数据输出目录 |
| `EnableDebug` | 是否开启页面内“发送请求”调试；零值默认 `false`，必须显式开启 |

> 路由必须写成 **`/doc/*any`** 而不是 `/doc`，因为文档首页、静态资源和 JSON 数据都挂在 `/doc/` 下。

## 3. 给第 5 章 Todo 接口加上注解

把 5.1 中 `todos` 路由组的匿名函数提取成具名函数，并在每个函数上方写注解：

```go
// listTodos 获取待办列表
// @Summary 获取待办列表（支持筛选与分页）
// @Tags 待办
// @Produce json
// @Param completed query bool false "是否已完成"
// @Param keyword query string false "标题关键字"
// @Param page query int false "页码（默认 1）"
// @Param page_size query int false "每页条数（默认 10）"
// @Success 200 {object} Response[PageData[Todo]] "成功"
// @Router /api/v1/todos [get]
func listTodos(store *TodoStore) gin.HandlerFunc {
	return func(c *gin.Context) {
		var q ListTodoQuery
		if err := c.ShouldBindQuery(&q); err != nil {
			Fail(c, http.StatusBadRequest, 40001, "查询参数不合法")
			return
		}
		OK(c, store.List(q))
	}
}

// getTodo 获取单条待办
// @Summary 获取单条待办详情
// @Tags 待办
// @Produce json
// @Param id path int true "待办 ID"
// @Success 200 {object} Response[Todo] "成功"
// @Failure 404 {object} Response[any] "待办不存在"
// @Router /api/v1/todos/{id} [get]
func getTodo(store *TodoStore) gin.HandlerFunc {
	return func(c *gin.Context) {
		id, ok := parseID(c)
		if !ok {
			return
		}
		todo, found := store.Get(id)
		if !found {
			Fail(c, http.StatusNotFound, 40401, "待办不存在")
			return
		}
		OK(c, todo)
	}
}

// createTodo 新建待办
// @Summary 新建一条待办
// @Tags 待办
// @Accept json
// @Produce json
// @Param request body CreateTodoReq true "创建待办请求体"
// @Success 201 {object} Response[Todo] "创建成功"
// @Failure 400 {object} Response[any] "参数不合法"
// @Router /api/v1/todos [post]
func createTodo(store *TodoStore) gin.HandlerFunc {
	return func(c *gin.Context) {
		var req CreateTodoReq
		if err := c.ShouldBindJSON(&req); err != nil {
			Fail(c, http.StatusBadRequest, 40001, "title 必填且长度为 1~100 字符")
			return
		}
		if strings.TrimSpace(req.Title) == "" {
			Fail(c, http.StatusBadRequest, 40001, "title 不能全是空格")
			return
		}
		Created(c, store.Create(req.Title))
	}
}

// updateTodo 更新待办
// @Summary 更新待办（支持局部更新）
// @Tags 待办
// @Accept json
// @Produce json
// @Param id path int true "待办 ID"
// @Param request body UpdateTodoReq true "更新待办请求体"
// @Success 200 {object} Response[Todo] "更新成功"
// @Failure 400 {object} Response[any] "参数不合法"
// @Failure 404 {object} Response[any] "待办不存在"
// @Router /api/v1/todos/{id} [put]
func updateTodo(store *TodoStore) gin.HandlerFunc {
	return func(c *gin.Context) {
		id, ok := parseID(c)
		if !ok {
			return
		}
		var req UpdateTodoReq
		if err := c.ShouldBindJSON(&req); err != nil {
			Fail(c, http.StatusBadRequest, 40001, "更新参数不合法")
			return
		}
		if req.Title == nil && req.Completed == nil {
			Fail(c, http.StatusBadRequest, 40001, "至少提供 title 或 completed 之一")
			return
		}
		if req.Title != nil && strings.TrimSpace(*req.Title) == "" {
			Fail(c, http.StatusBadRequest, 40001, "title 不能全是空格")
			return
		}
		todo, found := store.Update(id, req)
		if !found {
			Fail(c, http.StatusNotFound, 40401, "待办不存在")
			return
		}
		OK(c, todo)
	}
}

// deleteTodo 删除待办
// @Summary 删除待办
// @Tags 待办
// @Produce json
// @Param id path int true "待办 ID"
// @Success 200 {object} Response[map[string]int] "删除成功"
// @Failure 404 {object} Response[any] "待办不存在"
// @Router /api/v1/todos/{id} [delete]
func deleteTodo(store *TodoStore) gin.HandlerFunc {
	return func(c *gin.Context) {
		id, ok := parseID(c)
		if !ok {
			return
		}
		if !store.Delete(id) {
			Fail(c, http.StatusNotFound, 40401, "待办不存在")
			return
		}
		OK(c, map[string]int{"deleted_id": id})
	}
}
```

路由注册处相应改成：

```go
todos.GET("", listTodos(store))
todos.GET("/:id", getTodo(store))
todos.POST("", createTodo(store))
todos.PUT("/:id", updateTodo(store))
todos.DELETE("/:id", deleteTodo(store))
```

常用注解速查：

| 注解 | 格式 | 说明 |
| --- | --- | --- |
| `@Summary` | `@Summary 简短标题` | 接口列表中显示的标题 |
| `@Tags` | `@Tags 分组名` | 接口归类分组 |
| `@Param` | `@Param 名称 位置 类型 是否必填 "说明"` | 位置常用 `path` / `query` / `body` / `header` |
| `@Success` / `@Failure` | `@Success 200 {object} 类型 "说明"` | 响应状态码与结构体 |
| `@Router` | `@Router /api/v1/todos/{id} [put]` | **必须写完整路径**，路径参数用 `{id}` |

> 注意：部分早期 Swag 解析器对泛型语法 `Response[Todo]` 支持有限；如果生成的文档未正确展开泛型字段，可定义一个非泛型包装结构体（如 `type TodoResp struct { Code int; Message string; Data Todo }`）用于 `@Success` 注解。

## 4. 启动与访问

```bash
go run .
```

看到终端打印 `[QingFeng] 正在生成 API 文档...` 后，打开浏览器访问：

```text
http://localhost:8080/doc/
```

即可看到 `Todo API` 的全部 5 个接口，展开任意一条点击调试即可向本机服务发真实请求。

## 5. 行业主流方案：`swaggo/swag` + `gin-swagger` 快速上手

| 方案 | 优点 | 缺点 |
| --- | --- | --- |
| `qingfeng`（上文） | 启动即自动生成，不用额外装 CLI | 相对小众 |
| **`swaggo/swag` + `gin-swagger`** | **社区最主流、资料最多**（默认访问 `/swagger/index.html`） | 需装 `swag` CLI，改注释后执行 `swag init` |

两者的 `@Summary`、`@Tags`、`@Param`、`@Router` 注释语法**完全一致**，切到主流方案只需 3 步：

```bash
# 1. 安装 CLI 与 Gin 适配包
go install github.com/swaggo/swag/cmd/swag@latest
go get github.com/swaggo/gin-swagger
go get github.com/swaggo/files

# 2. 扫描注释生成 docs/ 目录
swag init
```

```go
// 3. 导入生成的 docs 包并注册路由
import (
	swaggerFiles "github.com/swaggo/files"
	ginSwagger "github.com/swaggo/gin-swagger"

	_ "gin-todo/docs" // 执行 init() 注册生成的 OpenAPI 文档
)

r.GET("/swagger/*any", ginSwagger.WrapHandler(swaggerFiles.Handler))
```

启动后访问 `http://localhost:8080/swagger/index.html` 即可调试。

### 补充：声明 Bearer JWT 鉴权头（OpenAPI Authorize 按钮）

在 `main()` 上方全局注释增加：

```go
// @securityDefinitions.apikey BearerAuth
// @in header
// @name Authorization
// @description 输入格式：Bearer <JWT>
```

在需要鉴权的 Handler 注释上追加：

```go
// @Security BearerAuth
```

> 若接口涉及 `gorm.DeletedAt` 或自定义时间字段，建议在 Swagger 注解中引用独立 DTO（Response struct）而非直接暴露数据库模型。

## 常见坑

| 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| 访问 `/doc` 返回 404 | 注册的是 `/doc/*any` | 末尾加斜杠，访问 `/doc/` |
| 文档页面打不开或列表为空 | `SwagSearchDir` 没包含带全局注释的 `main.go` | 检查目录路径并确保 `main()` 上方写了 `@title`/`@version` |
| 改了注释但文档没变 | 生成只在服务启动时执行一次 | 重启 `go run .` |
| 调试按钮发不出请求 | `EnableDebug` 默认为 `false` | 显式设置 `EnableDebug: true`（线上建议按需关闭） |
| 路径少了 `/api/v1` 或参数显示异常 | `@Router` 没写分组前缀，或把 `{id}` 写成了 `:id` | 写成 `@Router /api/v1/todos/{id} [put]` |

## 本节小结

- 文档流程：装依赖 → `main()` 写全局注释 → 注册 `/doc/*any` → 接口函数上方写 `@Summary`/`@Tags`/`@Param`/`@Success`/`@Router`。
- `@Router` 一定要带完整分组前缀，参数用 `{id}`，方法用 `[get]`/`[post]`/`[put]`/`[delete]`。
- 上线生产环境建议关闭在线调试 `EnableDebug: false`，或给 `/doc` 分组挂鉴权中间件。
