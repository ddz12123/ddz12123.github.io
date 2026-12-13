# 5.2 Todo API：接口测试

> 本节目标：学会用 Go 自带的测试工具自动验证接口对不对，不再每次靠手打 curl。

## 一、为什么要写接口测试

手工 curl 能验证"这一次没问题"，但改了代码之后呢？接口测试把验证写成代码：每次改完代码，一条 `go test ./...` 就把所有接口重新验一遍，错了立刻报错。项目接口一多，这是唯一可持续的做法。

原理一句话：**用测试代码假装成客户端去调你的接口，再检查返回对不对。**

## 二、先把路由抽出来：setupRouter

测试要调接口，可服务现在只有 `main` 里的一套启动代码，不好复用。把"建引擎 + 注册路由"抽成一个函数：

```go
func setupRouter() *gin.Engine {
	r := gin.Default()
	api := r.Group("/api/v1")
	api.GET("/todos", listTodos)
	api.POST("/todos", createTodo)
	api.PUT("/todos/:id", updateTodo)
	api.DELETE("/todos/:id", deleteTodo)
	return r
}

func main() {
	setupRouter().Run(":8080")
}
```

注意同为一个包（`package main`），测试文件能直接调到这些函数。

## 三、写测试文件 main_test.go

```go
package main

import (
	"bytes"
	"encoding/json"
	"net/http"
	"net/http/httptest"
	"testing"

	"github.com/gin-gonic/gin"
)

func TestCreateAndList(t *testing.T) {
	gin.SetMode(gin.TestMode)
	r := setupRouter()

	// 造一个 POST 请求：body 是 JSON，Content-Type 写清是 application/json
	body, _ := json.Marshal(map[string]string{"title": "学 Gin"})
	req := httptest.NewRequest(http.MethodPost, "/api/v1/todos", bytes.NewReader(body))
	req.Header.Set("Content-Type", "application/json")

	w := httptest.NewRecorder()
	r.ServeHTTP(w, req)

	if w.Code != http.StatusCreated {
		t.Fatalf("新建期望 201，实际 %d，body=%s", w.Code, w.Body.String())
	}

	// 再用 GET 列表验证能查到刚建的那条
	req2 := httptest.NewRequest(http.MethodGet, "/api/v1/todos", nil)
	w2 := httptest.NewRecorder()
	r.ServeHTTP(w2, req2)
	if w2.Code != http.StatusOK {
		t.Fatalf("列表期望 200，实际 %d", w2.Code)
	}
}
```

逐句看：

- `httptest.NewRequest(...)`：在代码里伪造一个请求对象，第一个参数是方法常量 `http.MethodPost`。
- `httptest.NewRecorder()`：假"响应记录器"，接口回什么都记在这里，测试读取它的 `Code`（状态码）和 `Body`。
- `r.ServeHTTP(w, req)`：把假请求喂给路由引擎，一分钱服务器端口都不用开。
- 断言失败用 `t.Fatalf`：带上下文地报错停住这个用例，信息里同时打出期望与实际，方便定位。

## 四、运行测试

```bash
go test ./...
```

预期输出类似（包名`todoapi`按你的模块名）：

```text
ok  	todoapi	0.0xxs
```

`-run` 可以只跑一个用例：`go test -run TestCreateAndList`。

## 五、再补两个关键用例

```go
func TestCreateInvalid(t *testing.T) {
	gin.SetMode(gin.TestMode)
	r := setupRouter()
	// title 给空字符串，应触发校验回 400
	body, _ := json.Marshal(map[string]string{"title": ""})
	req := httptest.NewRequest(http.MethodPost, "/api/v1/todos", bytes.NewReader(body))
	req.Header.Set("Content-Type", "application/json")
	w := httptest.NewRecorder()
	r.ServeHTTP(w, req)
	if w.Code != http.StatusBadRequest {
		t.Fatalf("参数非法期望 400，实际 %d，body=%s", w.Code, w.Body.String())
	}
}

func TestDeleteNotFound(t *testing.T) {
	gin.SetMode(gin.TestMode)
	r := setupRouter()
	req := httptest.NewRequest(http.MethodDelete, "/api/v1/todos/999", nil)
	w := httptest.NewRecorder()
	r.ServeHTTP(w, req)
	if w.Code != http.StatusNotFound {
		t.Fatalf("删不存在期望 404，实际 %d，body=%s", w.Code, w.Body.String())
	}
}
```

Tips：每个用例都自己 `setupRouter()` 一套新的引擎是好的，但注意数据是**包级变量**（`todos`、`nextID`），换引擎并不会清空数据——第二个用例依然看得见第一个用例写入的待办。所以用例之间不要假设列表为空：要么每个用例用唯一数据并只断言自己那条，要么在用例开头把 `todos` 重置为空切片、`nextID` 重置为 1（这两个变量都在同一个包里，测试文件能直接写到）。

## 新手常见坑

| 现象 | 原因 | 解决 |
|------|------|------|
| 测试里请求返回 404 | 路径写错，或 `setupRouter` 里某条路由没注册 | 对照 5.1 的路由表逐条核对 |
| 测试里状态码不对，先别怀疑 Content-Type | `ShouldBindJSON` 根本不看请求头里的 Content-Type（不设也能正常绑定）；状态码不对多半是路径写错或校验规则没过 | 对照路由表核对路径，再看响应体里的业务 code |
| `go test` 报 no test files | 测试文件命名不对 | 文件名必须以 `_test.go` 结尾，函数名为 `TestXxx` |
| 测试能跑但服务起不来 | `setupRouter` 抽取时把 `r.Run` 也搬错位置 | `main` 只负责调 `setupRouter().Run(...)` |

## 练习

**1. 动手**：把本节三个用例都加进 `main_test.go`，运行 `go test ./...` 全绿。

**2. 动手**：给更新接口写一用例：先新建一条，再 PUT 把 done 改 true，最后 GET 列表核对。（提示：PUT 的 body 是 `{"done":true}`。）

**3. 思考**：为什么接口测试要检查状态码（如 201/400/404），只看响应体不行吗？

<details>
<summary>点击查看练习 3 答案</summary>

状态码是接口契约的一部分，客户端（尤其前端）会先按状态码分支：201 才算新建成功、400 才提示参数问题。响应体对但状态码错，前端流程照样会错；测试把两者都锁住，改任何一处都会立刻报错。

</details>

## 本节小结

- 接口测试 = `httptest` 伪造请求 + `ServeHTTP` 喂给路由 + 断言状态码/响应体
- `setupRouter()` 把路由抽成可复用函数，`main` 与测试共用同一套注册
- `go test ./...` 一条命令全量回归，手测只留作冒烟

下一节：[附录：常见问题速查](../附录/01-常见问题速查.md)