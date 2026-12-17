# 3.1 JSON 绑定与参数校验（validator/v10）

Gin 默认将 `go-playground/validator/v10` 注册为 `binding.Validator`。调用 `c.ShouldBindJSON(&req)` 依次执行：**读取 `Request.Body` → `encoding/json` 反序列化 → `validator/v10` 结构体标签校验**。

## 1. 绑定标签与跨字段校验

| 标签 | 语义 | 示例 |
| --- | --- | --- |
| `required` | 非零值（`""`、`0`、`false`、`nil` 均判失败） | `binding:"required"` |
| `omitempty` | 值为零值时跳过后续校验 | `binding:"omitempty,email"` |
| `min=K` / `max=K` / `len=K` | 字符数 / 数值 / 切片元素数限制 | `binding:"min=2,max=50"` |
| `gt=K` / `gte=K` / `lt=K` / `lte=K` | 数值比较边界 | `binding:"gte=0"` |
| `oneof=a b c` | 枚举集合 | `binding:"oneof=alipay wechat card"` |
| `dive` | 递归校验切片或 map 元素（及 map keys） | `binding:"omitempty,max=5,dive,min=1,max=20"` |
| `eqfield=Field` / `gtfield=Field` | **跨字段对比**（如确认密码、结束时间大于开始时间） | `binding:"required,eqfield=Password"` |
| `email` / `url` / `uuid` / `e164` | 常用格式校验 | `binding:"omitempty,uuid"` |

### 指针字段区分“未传”与“传零值”

- 非指针 `Stock int` + `binding:"required"` 会把合法的 `{"stock": 0}` 拒绝；
- 改用 **`Stock *int` + `binding:"required,gte=0"`**：
  - 未传 `"stock"` → `req.Stock == nil`（`required` 拦截）；
  - 传入 `"stock": 0` → `req.Stock != nil && *req.Stock == 0`（通过 `required` 并接受 `gte=0`）。

## 2. 定制 `validator`：显示 JSON 字段名与自定义规则

默认 `fe.Field()` 输出的是 Go 结构体字段名（如 `PayType`），而非 JSON 键名（`pay_type`）。启动时通过 `binding.Validator.Engine()` 即可注册 `TagNameFunc` 与自定义校验标签：

```go
package main

import (
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"log"
	"net/http"
	"reflect"
	"strings"

	"github.com/gin-gonic/gin"
	"github.com/gin-gonic/gin/binding"
	"github.com/go-playground/validator/v10"
)

func initValidator() {
	if v, ok := binding.Validator.Engine().(*validator.Validate); ok {
		// 让 fe.Field() 返回 json 标签名（如 pay_type），而不是 PayType
		v.RegisterTagNameFunc(func(fld reflect.StructField) string {
			name := strings.SplitN(fld.Tag.Get("json"), ",", 2)[0]
			if name == "-" {
				return ""
			}
			return name
		})
		// 注册自定义规则：禁止纯空白字符串
		_ = v.RegisterValidation("notblank", func(fl validator.FieldLevel) bool {
			return strings.TrimSpace(fl.Field().String()) != ""
		})
	}
}

type Address struct {
	City string `json:"city" binding:"required,notblank"`
	Zip  string `json:"zip" binding:"omitempty,len=6"`
}

type CreateOrderReq struct {
	Title   string   `json:"title" binding:"required,notblank,min=2,max=50"`
	Price   int      `json:"price" binding:"required,gt=0"`
	Stock   *int     `json:"stock" binding:"required,gte=0"`
	Email   string   `json:"email" binding:"omitempty,email"`
	PayType string   `json:"pay_type" binding:"required,oneof=alipay wechat card"`
	Tags    []string `json:"tags" binding:"omitempty,max=5,dive,min=1,max=20"`
	Address Address  `json:"address" binding:"required"`
}

func formatBindError(err error) string {
	if errors.Is(err, io.EOF) {
		return "请求体不能为空"
	}
	var ve validator.ValidationErrors
	if errors.As(err, &ve) {
		fe := ve[0]
		switch fe.Tag() {
		case "required":
			return fmt.Sprintf("字段 %s 为必填项", fe.Field())
		case "notblank":
			return fmt.Sprintf("字段 %s 不能为空白字符", fe.Field())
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
	return "请求体 JSON 格式错误"
}

func main() {
	initValidator()
	r := gin.Default()

	r.POST("/orders", func(c *gin.Context) {
		var req CreateOrderReq
		if err := c.ShouldBindJSON(&req); err != nil {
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

> 启用自定义 `validator` 需执行 `go mod tidy` 确保 `github.com/go-playground/validator/v10` 为 `go.mod` 直接依赖。

## 3. 绑定方法与严格模式对比

| 方法 | 行为差异 | 适用场景 |
| --- | --- | --- |
| `c.ShouldBindJSON(&v)` | 仅返回 `error`，不自动写响应 | **推荐**（完全掌控响应结构） |
| `c.BindJSON(&v)` / `c.MustBindWith` | 失败时自动回 HTTP 400 + `text/plain` 并调用 `c.Abort()` | 仅快速原型 |
| `c.ShouldBindBodyWith(&v, binding.JSON)` | 将原始 body 字节缓存在 `c.Keys` 中，允许**多次绑定** | 先读公共 `type` 字段再按类型二次反序列化（有内存拷贝开销） |
| `c.ShouldBindQuery` / `ShouldBindUri` / `ShouldBindHeader` | 分别对应 `form` / `uri` / `header` 标签 | URL 查询、路径参数、请求头 |

### 严格拒绝未知 JSON 字段

`encoding/json` 默认忽略未声明的多余字段。若接口要求严格契约，可在全局开启 `binding.EnableDecoderDisallowUnknownFields = true`（或在单接口手动 `dec := json.NewDecoder(c.Request.Body); dec.DisallowUnknownFields()`）。注意开启 `DisallowUnknownFields` 后，前端多传任何未定义字段都会报错。

## 4. `curl` 验证

```bash
curl -X POST http://localhost:8080/orders \
  -H "Content-Type: application/json" \
  -d '{"title":"机械键盘","price":399,"stock":0,"pay_type":"alipay","tags":["数码"],"address":{"city":"上海","zip":"200000"}}'

curl -X POST http://localhost:8080/orders -H "Content-Type: application/json" -d '{"title":"   ","price":10,"stock":1,"pay_type":"alipay","address":{"city":"上海"}}'
```

第 2 条输出：`{"error":"字段 title 不能为空白字符"}`（返回的是 JSON 键名 `title`）。

## 常见坑

| 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| 同一请求二次调用 `ShouldBindJSON` 报 `EOF` | `Request.Body` 为一次性读取流 | 改用 `c.ShouldBindBodyWith(&v, binding.JSON)` |
| `required` 拒绝了 `0` / `false` | Go 零值被视为未填写 | 改用 `*int` / `*bool` 指针字段 |
| 可选字段未传却触发 `email`/`len` 报错 | 漏加 `omitempty` | 写成 `binding:"omitempty,email"` |
| `binding:"required"` 后跟自定义错误提示暴露 `PayType` | 未注册 `RegisterTagNameFunc` | 在启动初始化时映射 `json` 标签名 |

## 本节小结

- 优先 `ShouldBindJSON(&req)`，用 `errors.As` 识别 `io.EOF`、`*json.UnmarshalTypeError` 与 `validator.ValidationErrors`。
- 通过 `binding.Validator.Engine()` 注册 `TagNameFunc` 与自定义 `notblank` 校验器；允许零值的必填项使用指针字段。
- 多次读取 JSON body 使用 `ShouldBindBodyWith`；严禁未知字段可开启 `EnableDecoderDisallowUnknownFields`。
