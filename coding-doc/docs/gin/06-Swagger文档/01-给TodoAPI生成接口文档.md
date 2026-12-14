# 5.1 Swagger 接口文档生成

从处理函数上方注释自动生成接口文档页（OpenAPI），并可在页面内发送真实请求调试。本节用青峰 Swag（`github.com/buyfakett/qingfeng`）：内置生成器，启动时解析注释生成文档，不需要单独安装 `swag` 命令行，也不需要每次改注释后手动重新生成。常见另一种组合是 `swag` 命令行 + `gin-swagger`（文档页在 `/swagger/index.html`），原理相同。

示例为单 `package main` 的 Gin 服务（路由组 `/api/v1`、端口 8080），处理函数与路由如下。

## 一、安装

```bash
go get github.com/buyfakett/qingfeng@latest
```

解析器依赖随 `go get` 一并安装。

## 二、全局注释

标题、版本等元信息写在 `main` 函数正上方：

```go
// @title Todo API
// @version 1.0.0
// @description 示例接口的文档：从注释自动生成，可在线调试
func main() {
```

| 注释 | 说明 |
| --- | --- |
| `@title` | 文档页标题 |
| `@version` | 接口版本号 |
| `@description` | 文档说明 |

导入区添加 `qingfeng "github.com/buyfakett/qingfeng"`。

## 三、注册文档路由

```go
r.GET("/doc/*any", qingfeng.Handler(qingfeng.Config{
	Title:         "Todo API",
	Description:   "示例接口的文档",
	Version:       "1.0.0",
	BasePath:      "/doc",
	AutoGenerate:  true,   // 启动时扫描注释，生成 OpenAPI 3.0 文档
	SwagSearchDir: ".",    // 搜索注解的目录，单文件项目为根目录
	SwagOutputDir: "./docs",
	EnableDebug:   true,   // 允许文档页发请求调试；零值构造默认为 false，须显式开启
}))
```

`SwagSearchDir` 为注解搜索目录，`SwagOutputDir` 为 `swagger.json` 输出目录。多目录项目须按实际结构调整，第一个搜索目录下要有 `main.go` 以读取全局注释。路由写 `/doc/*any` 而非 `/doc`：`*any` 同时承载文档首页、文档数据与页面静态资源。

## 四、接口注解

注解写在处理函数正上方。示例（函数名与路由与第 5 章一致）：

```go
// ListTodos 获取待办列表
// @Summary 获取全部待办列表
// @Tags 待办
// @Router /api/v1/todos [get]
func listTodos(c *gin.Context) {

// CreateTodo 新建待办
// @Summary 新建一条待办
// @Tags 待办
// @Param request body createReq true "请求体（title 必填，1~100 字）"
// @Router /api/v1/todos [post]
func createTodo(c *gin.Context) {
```

```go
// UpdateTodo 标记完成状态
// @Summary 更新一条待办
// @Tags 待办
// @Param id path int true "待办 ID"
// @Router /api/v1/todos/{id} [put]
func updateTodo(c *gin.Context) {

// DeleteTodo 删除待办
// @Summary 删除一条待办
// @Tags 待办
// @Param id path int true "待办 ID"
// @Router /api/v1/todos/{id} [delete]
func deleteTodo(c *gin.Context) {
```

## 五、访问文档

```bash
go run .
```

终端打印正在生成文档的日志（`[QingFeng] 正在生成 API 文档...`）后访问 `http://localhost:8080/doc/`。页面内发送请求走真实接口；`EnableDebug` 关闭时只能查看、不能发送。

## 注意事项

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 访问 `/doc` 返回 404 | 注册路由是 `/doc/*any` | 访问 `/doc/` |
| 文档中路径缺分组前缀或参数不显示 | `@Router` 写相对路径或 `:id` | 写完整路径（含分组前缀），参数用 `{id}`，方法用方括号 `[put]` |
| 修改注释后页面无变化 | 自动生成在启动时执行一次 | 重启服务 |
| 文档页无法发送请求 | `EnableDebug` 未开启（零值默认 `false`） | 配置中显式设置 `EnableDebug: true` |
| 文档为空 | `SwagSearchDir` 与实际目录不符 | 按项目结构改搜索目录，确保能找到含全局注释的 `main.go` |
