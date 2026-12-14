# 3.1 JSON 绑定与参数校验

`c.ShouldBindJSON(&v)` 把 JSON 请求体读入结构体并按 `binding` 标签校验，失败时返回 err，由处理函数决定回什么响应。

## 一、ShouldBindJSON：读成结构体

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

结构体标签分工：

| 标签 | 谁读的 | 干什么 |
|------|--------|--------|
| `json:"name"` | `encoding/json` | JSON 的 `name` 字段对应 Go 的 `Name` |
| `binding:"required,min=2"` | 校验器 | 必填（required），且长度至少 2（min=2） |

校验规则常用写法：

| 规则 | 含义 | 适用字段 |
|------|------|---------|
| `required` | 必填（零值也算缺：空字符串、0、false 都判未填） | 所有字段 |
| `min=K` | 字符串长度/数值/切片长度至少 K | string、int、切片 |
| `max=K` | 至多 K | 同上 |
| `gt=K` / `gte=K` | 大于 K / 大于等于 K | 数字 |
| `email` | 必须是邮箱格式 | string |
| `oneof=a b c` | 只能取其中一个值 | string（如状态枚举） |

## 二、三个请求验证

合法请求：

```bash
curl -X POST http://localhost:8080/items -H "Content-Type: application/json" -d '{"name":"apple","price":5}'
```

返回 201，内容：`{"name":"apple","price":5}`。

名字太短：

```bash
curl -X POST http://localhost:8080/items -H "Content-Type: application/json" -d '{"name":"a","price":5}'
```

返回 400，内容：`{"error":"Key: 'CreateItem.Name' Error:Field validation for 'Name' failed on the 'min' tag"}`，指明字段 `Name` 没通过 `min` 规则。

缺价格：

```bash
curl -X POST http://localhost:8080/items -H "Content-Type: application/json" -d '{"name":"apple"}'
```

返回 400，内容：`{"error":"Key: 'CreateItem.Price' Error:Field validation for 'Price' failed on the 'required' tag"}`。

校验失败回 400：客户端传错参数回 400。报错原文适合记日志，真实项目翻译成统一错误格式（见 3.2）再返回。

## 三、ShouldBindJSON 与 BindJSON

| 方法 | 绑定失败时 | 建议 |
|------|-----------|------|
| `c.ShouldBindJSON(&v)` | 只返回 err，由你决定回什么 | 控制权在自己手里 |
| `c.BindJSON(&v)` | 自动回 400 并 Abort 后续 handler；当前函数里它后面的代码仍继续执行，必须自己 `return` | 简单场景可用，但响应格式由框架定，不灵活 |

其他来源用对应绑定方法：`ShouldBindQuery` 读查询参数，`ShouldBindWith` 用指定方式。原理相同：传结构体指针，Gin 填充并校验，出错返回 err。

## 新手常见坑

| 现象 | 原因 | 解决 |
|------|------|------|
| 字段永远是零值（读不到数据） | `json:"name"` 与客户端 JSON key 对不上，或 binding 少了 `&` | key 逐字对齐；`ShouldBindJSON(&in)` 别漏 `&` |
| 校验不生效 | 规则写进了 `json` 标签，或结构体没有 `binding` 标签 | 规则写在 `binding:"..."` 标签里 |
| `required` 对数字 0 报错 | 0 是 int 零值，判为未填 | 需要允许 0 时改用指针字段或调整规则 |
| 请求体不是合法 JSON 直接 400 | 客户端格式坏了（少了引号等） | 400 是正确行为；err 说明解析错误 |

## 本节小结

- `c.ShouldBindJSON(&结构体)` 完成读 JSON、填字段、跑校验，失败返回 err。
- `json` 标签管字段对应，`binding` 标签管校验规则。
- 校验失败回 400，err 指出哪个字段、哪条规则没通过。
