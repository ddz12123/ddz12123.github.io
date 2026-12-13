# 1.3 Context 对象与运行模式

> 本节目标：理解每个接口里的 `c *gin.Context` 到底装了什么，知道三种运行模式怎么切换。

## 一、Context 是什么：一个接口的"全能工具箱"

你写的每个处理函数都收到一个 `c`。别被名字吓到，它就是 Gin 给每个请求准备的**工具箱**，请求要的一切都在里面：

| 需求 | 找 c 的哪个方法 |
|------|----------------|
| 取 URL 路径参数（如 `/users/42` 里的 42） | `c.Param("id")` |
| 取查询参数（`?q=go`） | `c.Query("q")`、`c.DefaultQuery("q", "默认值")` |
| 读 JSON 请求体 | `c.ShouldBindJSON(&v)` |
| 回 JSON 响应 | `c.JSON(状态码, 数据)` |
| 设响应头 | `c.Header("X-Name", "value")` |
| 中间件之间传递数据 | `c.Set("key", 值)` / `c.Get("key")` |

一句话记住：**读参数靠 c，回响应靠 c，中间件传数据也靠 c。** 后面每一章，接口函数这行签名永远不变：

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

上面五行都是工具箱里最常用的调用：前三个是取参数（下一章展开），后两个是回响应、设响应头。

## 二、gin.Default() 与 gin.New()

```go
r1 := gin.Default()  // 带日志中间件 + 崩溃恢复中间件
r2 := gin.New()      // 什么中间件都不带，干净的空引擎
```

`Default()` 帮你预装了两件最常用的事：

- **日志中间件**：每条请求打印一行日志（方法、路径、状态码、耗时），排查问题时很有用。
- **恢复中间件（Recovery）**：某个接口代码 panic 时，它接住并回 500，**整个服务不会因为一个接口崩溃而停掉**。

`New()` 则什么都不预装，适合你想自己控制中间件顺序的场合（第 4 章会自己写中间件，到时再换）。**新手项目先用 `Default()`**，别一上来就给自己加活。

## 三、三种运行模式

Gin 有三种模式，决定日志打印的详细程度：

| 模式 | 常量 | 什么时候用 |
|------|------|-----------|
| 调试模式（默认） | `gin.DebugMode` | 本地开发：打印详细日志 |
| 发布模式 | `gin.ReleaseMode` | 正式上线：关掉调试日志，清爽又省资源 |
| 测试模式 | `gin.TestMode` | 写自动化测试时用（第 5 章会用到） |

切换方法（必须在创建引擎**之前**执行）：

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

也可以用环境变量控制：`GIN_MODE=release go run .`。开发时不写这行就是默认 Debug 模式，不影响学习。

## 新手常见坑

| 现象 | 原因 | 解决 |
|------|------|------|
| 改了模式“看起来”不生效 | `SetMode` 写在建引擎之后：之后注册的路由日志会按新模式走，只是建引擎那一刻已经打出的警告改不回来 | 养成在建引擎前调 `gin.SetMode(...)` 的习惯 |
| 某个接口报错后整个服务停了 | 用了 `gin.New()` 且没加 Recovery 中间件 | 改用 `gin.Default()`，或自己加 `r.Use(gin.Recovery())` |
| 发布后日志刷屏 | 还在 Debug 模式 | 上线前 `gin.SetMode(gin.ReleaseMode)` |

## 练习

**1. 动手**：用 `gin.New()` 建一个引擎，什么接口都不写，直接打开首页路径看会发生什么（预期：404，下一章会讲 404 是怎么回事）。

**2. 思考**：为什么不建议新手一上来就用 `gin.New()`？

<details>
<summary>点击查看练习 2 答案</summary>

因为 `New()` 不带 Recovery 中间件，任何一个接口 panic 都会拖死整个服务——新手阶段接口代码出 bug 的概率不低，先用 `Default()` 把兜底做好，等会写中间件了再自己组装。

</details>

## 本节小结

- `c *gin.Context` 是每个接口的工具箱：读参数、回响应、传数据全靠它
- `gin.Default()` = 引擎 + 日志 + 崩溃恢复，新手直接用
- 调试/发布/测试三种模式由 `gin.SetMode()` 切换，建引擎之前执行

下一节：[2.1 路由基础与路由分组]../02-路由与参数/01-路由基础与路由分组.md