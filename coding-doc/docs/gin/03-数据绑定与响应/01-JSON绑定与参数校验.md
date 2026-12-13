# 3.1 JSON 绑定与参数校验

> 本节目标：把客户端发来的 JSON 请求体一步读成结构体，并自动校验必填、长度等规则。

## 一、没有绑定时，读 JSON 有多麻烦？

客户端 POST 过来 `{"name":"apple","price":5}`。标准库要先读请求体、再用 `encoding/json` 反序列化、再逐个字段检查——代码要写一长串。Gin 的绑定把这件事收成一行。

## 二、ShouldBindJSON：读成结构体

```go
package main

import "github.com/gin-gonic/gin"

type CreateItem struct {
	Name  string `json:"name" binding:"required,min=2"`
	Price int    `json:"price" binding:"required,gt=0"`
}

func main() {
	r := gin.Default()
	r.POST("/items", func(c *gin.Context) {
		var in CreateItem
		if err := c.ShouldBindJSON(&in); err != nil {
			c.JSON(400, gin.H{"error": err.Error()})
			return
		}
		c.JSON(201, gin.H{"name": in.Name, "price": in.Price})
	})
	r.Run(":8080")
}
```

拆解技巧——结构体头上挂了两种标签，各管一件事：

| 标签 | 谁读的 | 干什么 |
|------|--------|--------|
| `json:"name"` | `encoding/json` | 告诉解析器"JSON 的 `name` 字段对应 Go 的 `Name`" |
| `binding:"required,min=2"` | 校验器 | 校验规则：必填（required），且长度至少 2（min=2） |

校验规则的常用写法：

| 规则 | 含义 | 适用字段 |
|------|------|---------|
| `required` | 必填（零值也算缺：空字符串、0、false 都判未填） | 所有字段 |
| `min=K` | 字符串长度/数值/切片长度至少 K | string、int、切片 |
| `max=K` | 至多 K | 同上 |
| `gt=K` / `gte=K` | 大于 K / 大于等于 K | 数字 |
| `email` | 必须是邮箱格式 | string |
| `oneof=a b c` | 只能取其中一个值 | string（如状态枚举） |

## 三、跑三个请求验证

合法请求：

```bash
curl -X POST http://localhost:8080/items -H "Content-Type: application/json" -d '{"name":"apple","price":5}'
```

返回状态码 201，内容：`{"name":"apple","price":5}`。

违规请求 1——名字太短：

```bash
curl -X POST http://localhost:8080/items -H "Content-Type: application/json" -d '{"name":"a","price":5}'
```

返回 400，内容：`{"error":"Key: 'CreateItem.Name' Error:Field validation for 'Name' failed on the 'min' tag"}`——报错信息直接告诉你：字段 `Name` 没通过 `min` 规则。

违规请求 2——缺了价格：

```bash
curl -X POST http://localhost:8080/items -H "Content-Type: application/json" -d '{"name":"apple"}'
```

返回 400，内容：`{"error":"Key: 'CreateItem.Price' Error:Field validation for 'Price' failed on the 'required' tag"}`。

> 校验失败回 400 是约定：**客户端传错参数 → 400**。报错原文偏"给程序员看"，真实项目常把它翻译成统一的错误格式（下一节讲）再返回。

## 四、ShouldBindJSON 与 BindJSON 选哪个？

| 方法 | 绑定失败时 | 建议 |
|------|-----------|------|
| `c.ShouldBindJSON(&v)` | 只返回 err，由你决定回什么 | ✅ 新手用这个，控制权在自己手里 |
| `c.BindJSON(&v)` | 自动回 400 并 Abort 掉**后续 handler**；但**当前函数**里它后面的代码仍会继续执行，必须自己 `return` | 简单场景可用，但回什么格式由框架定，不灵活 |

除了 JSON，一套绑定方法还覆盖其他来源：`ShouldBindQuery` 读查询参数、`ShouldBindWith` 用你指定的方式。原理一样：**传结构体指针进去，Gin 填充+校验，出错返回 err**。

## 新手常见坑

| 现象 | 原因 | 解决 |
|------|------|------|
| 字段永远是零值（读不到数据） | `json:"name"` 与客户端发的 JSON key 对不上，或 binding 结构体忘了 `&` | key 逐字对齐；`ShouldBindJSON(&in)` 别漏 `&` |
| 校验不生效 | 规则写错位置（写进了 `json` 标签）或用了 `ShouldBind` 前没有 `binding` 标签 | 规则写在 `binding:"..."` 标签里 |
| `required` 对数字 0 报错疑惑 | 0 是 int 的零值，"必填"判断为未填 | 需要允许 0 时改用指针字段或调整规则 |
| 请求体不是合法 JSON 直接 400 | 客户端发的格式坏了（少了引号等） | 400 是正确行为；回的 err 会说明解析错误 |

## 练习

**1. 动手**：跑本节的三个请求，亲眼看到 201 与两种 400 的返回。

**2. 动手**：给 `CreateItem` 加一个 `Email` 字段，规则 `binding:"required,email"`，再跑本节生成邮箱测试请求。

**3. 思考**：为什么绑定校验适合放在接口入口、第一时间做？校验若放进业务逻辑深处会出什么问题？

<details>
<summary>点击查看练习 3 答案</summary>

接口入口先校验，参数不对当场以 400 拒绝，脏数据进不了后面的业务代码（查库、扣库存等）。若校验放深处，错误处理会散落各处，容易漏检，且业务代码要反复防御同一组参数。

</details>

## 本节小结

- `c.ShouldBindJSON(&结构体)` 一行完成"读 JSON + 填字段 + 跑校验"，失败返回 err
- `json` 标签管字段对应、`binding` 标签管校验规则，两者别混
- 校验失败回 400，err 信息会指出哪个字段、哪条规则没通过

下一节：[3.2 响应、状态码与统一响应格式](02-响应状态码与统一响应格式.md)