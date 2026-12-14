# 3.1 JSON 绑定与参数校验

`c.ShouldBindJSON(&req)` 一步完成三件事：**读取请求体 → 解析 JSON 填入结构体 → 按 `binding` 标签自动校验**。本节把零值陷阱、嵌套校验、可读中文报错和重复读取一次讲透。

## 1. 常用绑定标签速查

`json:"..."` 管字段映射，`binding:"..."` 管校验规则（逗号分隔）：

| 规则 | 含义 | 适用类型 |
| --- | --- | --- |
| `required` | 必填（**零值也算没填**：`""`、`0`、`false`、`nil`） | 全部类型 |
| `min=K` / `max=K` | 字符数 / 数值 / 切片元素数的下限与上限 | `string`、数字、切片 |
| `gt=K` / `gte=K` / `lt=K` / `lte=K` | 大于 / 大于等于 / 小于 / 小于等于 | 数字 |
| `email` / `url` | 邮箱 / URL 格式 | `string` |
| `oneof=a b c` | 只能取枚举中的一个值 | `string`、数字 |
| `omitempty` | 字段为空值时跳过后面的校验（如可选邮箱 `omitempty,email`） | 全部类型 |
| `dive` | 深入校验切片或 map 里的每一个元素（如 `dive,min=1`） | 切片、数组、map |

## 2. 指针字段：区分“没传”和“传了 0 / false”

普通字段 `Stock int` 不传时是 `0`，传了 `0` 也是 `0`，加 `required` 会把合法的 `0` 也拒掉。

**解法**：把需要允许零值但又区分是否传入的字段写成指针（如 `*int`、`*bool`）：

- 客户端没传 `"stock"` → `req.Stock == nil`（`required` 报错）；
- 客户端传 `"stock": 0` → `req.Stock != nil` 且 `*req.Stock == 0`（`required` 通过，再按 `gte=0` 校验）。

## 3. 把校验错误翻译成可读提示

直接把 `err.Error()` 返回给前端既难读又会暴露结构体名。用 `errors.As` 匹配 `validator.ValidationErrors`，按字段和标签转成用户能懂的中文提示（记得在项目目录跑一次 `go mod tidy` 把 `validator/v10` 记为直接依赖）。

## 4. 完整可运行示例

```go
package main

import (
	"encoding/json"
	"errors"
	"fmt"
	"log"
	"net/http"

	"github.com/gin-gonic/gin"
	"github.com/go-playground/validator/v10"
)

type Address struct {
	City string `json:"city" binding:"required"`
	Zip  string `json:"zip" binding:"omitempty,len=6"`
}

type CreateOrderReq struct {
	Title   string   `json:"title" binding:"required,min=2,max=50"`
	Price   int      `json:"price" binding:"required,gt=0"`
	Stock   *int     `json:"stock" binding:"required,gte=0"` // 指针：允许传 0，但不能漏传
	Email   string   `json:"email" binding:"omitempty,email"`
	PayType string   `json:"pay_type" binding:"required,oneof=alipay wechat card"`
	Tags    []string `json:"tags" binding:"omitempty,max=5,dive,min=1,max=20"`
	Address Address  `json:"address" binding:"required"`
}

// 把校验报错转换成可读文案
func formatBindError(err error) string {
	var ve validator.ValidationErrors
	if errors.As(err, &ve) {
		fe := ve[0]
		switch fe.Tag() {
		case "required":
			return fmt.Sprintf("字段 %s 为必填项", fe.Field())
		case "min":
			return fmt.Sprintf("字段 %s 长度或值不能小于 %s", fe.Field(), fe.Param())
		case "max":
			return fmt.Sprintf("字段 %s 长度或值不能大于 %s", fe.Field(), fe.Param())
		case "gt":
			return fmt.Sprintf("字段 %s 必须大于 %s", fe.Field(), fe.Param())
		case "gte":
			return fmt.Sprintf("字段 %s 必须大于或等于 %s", fe.Field(), fe.Param())
		case "len":
			return fmt.Sprintf("字段 %s 长度必须为 %s", fe.Field(), fe.Param())
		case "email":
			return fmt.Sprintf("字段 %s 邮箱格式不正确", fe.Field())
		case "oneof":
			return fmt.Sprintf("字段 %s 只能是以下值之一: %s", fe.Field(), fe.Param())
		default:
			return fmt.Sprintf("字段 %s 校验未通过 (%s)", fe.Field(), fe.Tag())
		}
	}

	var typeErr *json.UnmarshalTypeError
	if errors.As(err, &typeErr) {
		return fmt.Sprintf("字段 %s 类型错误，期望 %s", typeErr.Field, typeErr.Type.String())
	}

	return "请求体不是合法的 JSON"
}

func main() {
	r := gin.Default()

	r.POST("/orders", func(c *gin.Context) {
		var req CreateOrderReq
		if err := c.ShouldBindJSON(&req); err != nil {
			log.Printf("绑定失败: %v", err) // 原始错误写日志，方便排查
			c.JSON(http.StatusBadRequest, gin.H{"error": formatBindError(err)})
			return
		}
		c.JSON(http.StatusCreated, gin.H{
			"title":    req.Title,
			"price":    req.Price,
			"stock":    *req.Stock,
			"pay_type": req.PayType,
			"city":     req.Address.City,
			"tags":     req.Tags,
		})
	})

	if err := r.Run(":8080"); err != nil {
		log.Fatal(err)
	}
}
```

## 5. `curl` 验证与预期输出

```bash
# 1. 合法请求（stock 为 0 也能通过！）
curl -X POST http://localhost:8080/orders \
  -H "Content-Type: application/json" \
  -d '{"title":"机械键盘","price":399,"stock":0,"pay_type":"alipay","tags":["数码","办公"],"address":{"city":"上海","zip":"200000"}}'

# 2. 缺必填字段 stock
curl -X POST http://localhost:8080/orders \
  -H "Content-Type: application/json" \
  -d '{"title":"机械键盘","price":399,"pay_type":"alipay","address":{"city":"上海"}}'

# 3. 枚举值非法
curl -X POST http://localhost:8080/orders \
  -H "Content-Type: application/json" \
  -d '{"title":"机械键盘","price":399,"stock":5,"pay_type":"cash","address":{"city":"上海"}}'

# 4. 字段类型错误（price 传成了字符串）
curl -X POST http://localhost:8080/orders \
  -H "Content-Type: application/json" \
  -d '{"title":"机械键盘","price":"399","stock":5,"pay_type":"card","address":{"city":"上海"}}'
```

依次返回：

```json
{"city":"上海","pay_type":"alipay","price":399,"stock":0,"tags":["数码","办公"],"title":"机械键盘"}
{"error":"字段 Stock 为必填项"}
{"error":"字段 PayType 只能是以下值之一: alipay wechat card"}
{"error":"字段 price 类型错误，期望 int"}
```

## 6. 其他常用绑定方法对比

| 方法 | 数据来源 / 行为 | 建议 |
| --- | --- | --- |
| `c.ShouldBindJSON(&v)` | JSON 请求体；失败只返回 `err` | **推荐**，响应格式完全自己控制 |
| `c.BindJSON(&v)` | JSON 请求体；失败自动回 400 并 `Abort`（仍需自己 `return`） | 不够灵活，少用 |
| `c.ShouldBindBodyWith(&v, binding.JSON)` | 会把请求体缓存一份，允许**多次绑定**（如先按公共字段绑定再按类型绑定） | 需要读两次 body 时才用，性能略低 |
| `c.ShouldBindQuery(&v)` | URL 查询参数（标签用 `form:"..."`） | 分页、筛选 |
| `c.ShouldBindUri(&v)` | 路径参数（标签用 `uri:"..."`） | `/users/:id` |
| `c.ShouldBindHeader(&v)` | 请求头（标签用 `header:"..."`） | 提取自定义请求头 |

## 常见坑

| 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| 绑定后结构体字段全是零值 | `json` 标签名对不上、结构体字段首字母没大写、或漏了 `&` | 字段导出（大写开头）、核对 key、传指针 `&req` |
| 同一请求调了两次 `ShouldBindJSON`，第二次报 `EOF` | `Request.Body` 是一次性流，读完就没了 | 改用 `c.ShouldBindBodyWith(&v, binding.JSON)` |
| `required` 把 `0` / `false` 拒绝了 | Go 零值被视为未填写 | 改用 `*int` / `*bool` 指针字段 |
| 可选邮箱不传却报错 | 写成 `binding:"email"` 而没加 `omitempty` | 写成 `binding:"omitempty,email"` |
| `fe.Field()` 显示的是 Go 字段名 `PayType` 而非 JSON 名 `pay_type` | `validator` 默认返回结构体字段名 | 需要 JSON 名时用 `v.RegisterTagNameFunc` 从 `json` 标签读取 |

## 本节小结

- `c.ShouldBindJSON(&req)` 负责解析 + 校验，原始 `err` 记日志，给前端返回可读中文提示。
- 允许零值但又必填的字段用指针 `*int` / `*bool`；可选字段加 `omitempty`；切片元素校验加 `dive`。
- 请求体默认只能读一次，多处绑定改用 `ShouldBindBodyWith`。
