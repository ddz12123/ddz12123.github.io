# 4.1 内存版 Todo API 实战

> 一句话：不接数据库，用纯 FastAPI 写出一个带增删改查、筛选、分页、局部更新和状态码处理的完整 RESTful Todo API。

## 知识点 1：完整代码

| 方法 | 路径 | 功能 | 状态码 |
|------|------|------|--------|
| `POST` | `/todos` | 新增（标题重复返回 `409`） | `201` |
| `GET` | `/todos` | 列表（`done` 筛选、`keyword` 搜索、`page`/`size` 分页） | `200` |
| `GET` | `/todos/{todo_id}` | 详情（不存在返回 `404`） | `200` |
| `PATCH` | `/todos/{todo_id}` | 局部更新（`exclude_unset=True`） | `200` |
| `DELETE` | `/todos/{todo_id}` | 删除 | `204` |

```python
from typing import Annotated

from fastapi import FastAPI, HTTPException, Query, status
from fastapi.testclient import TestClient
from pydantic import BaseModel, Field


class TodoCreate(BaseModel):
    title: str = Field(min_length=1, max_length=100)
    done: bool = False


class TodoPatch(BaseModel):
    title: str | None = Field(default=None, min_length=1, max_length=100)
    done: bool | None = None


class TodoOut(BaseModel):
    id: int
    title: str
    done: bool


app = FastAPI(title="Todo API")
todos: dict[int, dict] = {}
next_id = 1


@app.post("/todos", response_model=TodoOut, status_code=status.HTTP_201_CREATED)
def create_todo(body: TodoCreate):
    global next_id
    if any(t["title"] == body.title for t in todos.values()):
        raise HTTPException(status_code=409, detail="标题已存在")
    item = {"id": next_id, "title": body.title, "done": body.done}
    todos[next_id] = item
    next_id += 1
    return item


@app.get("/todos")
def list_todos(
    done: bool | None = None,
    keyword: str | None = None,
    page: Annotated[int, Query(ge=1)] = 1,
    size: Annotated[int, Query(ge=1, le=50)] = 10,
):
    rows = list(todos.values())
    if done is not None:
        rows = [t for t in rows if t["done"] == done]
    if keyword:
        rows = [t for t in rows if keyword in t["title"]]
    start = (page - 1) * size
    return {"total": len(rows), "items": rows[start : start + size]}


@app.get("/todos/{todo_id}", response_model=TodoOut)
def get_todo(todo_id: int):
    item = todos.get(todo_id)
    if not item:
        raise HTTPException(status_code=404, detail="Todo 不存在")
    return item


@app.patch("/todos/{todo_id}", response_model=TodoOut)
def patch_todo(todo_id: int, body: TodoPatch):
    item = todos.get(todo_id)
    if not item:
        raise HTTPException(status_code=404, detail="Todo 不存在")
    data = body.model_dump(exclude_unset=True)
    if "title" in data and any(k != todo_id and v["title"] == data["title"] for k, v in todos.items()):
        raise HTTPException(status_code=409, detail="标题已存在")
    item.update(data)
    return item


@app.delete("/todos/{todo_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_todo(todo_id: int):
    if todo_id not in todos:
        raise HTTPException(status_code=404, detail="Todo 不存在")
    del todos[todo_id]


if __name__ == "__main__":
    c = TestClient(app)
    print("create 1:", c.post("/todos", json={"title": "学 FastAPI"}).status_code, c.post("/todos", json={"title": "写测试"}).json())
    print("dup:", c.post("/todos", json={"title": "学 FastAPI"}).status_code)
    print("list:", c.get("/todos?page=1&size=10").json())
    print("patch:", c.patch("/todos/1", json={"done": True}).json())
    print("filter:", c.get("/todos?done=true").json())
    print("del:", c.delete("/todos/2").status_code)
    print("get 404:", c.get("/todos/2").status_code, c.get("/todos/2").json())
```

运行结果：

```text
create 1: 201 {'id': 2, 'title': '写测试', 'done': False}
dup: 409
list: {'total': 2, 'items': [{'id': 1, 'title': '学 FastAPI', 'done': False}, {'id': 2, 'title': '写测试', 'done': False}]}
patch: {'id': 1, 'title': '学 FastAPI', 'done': True}
filter: {'total': 1, 'items': [{'id': 1, 'title': '学 FastAPI', 'done': True}]}
del: 204
get 404: 404 {'detail': 'Todo 不存在'}
```

## 知识点 2：接下来怎么升级

- 把接口按功能拆到 `app/routers/todos.py`（见 3.2）。
- 加上 JWT 登录鉴权（见 3.4）。
- 写 `pytest` 自动化测试（见 4.2）。
- 需要真正持久化存库？独立学习 [SQLAlchemy 2.0 教程](../../sqlalchemy/)，把本节的 `todos` 字典替换成数据库 Session 操作即可。

## 常见错误

### 1. 修改标题时把自己也判成重复

判断标题冲突时必须排除当前记录：`k != todo_id and v["title"] == data["title"]`。

### 2. 分页前没先算 `total`

`total` 应该是筛选后、切片前的总数 `len(rows)`，而不是当前页条数。

## 小结

- 输入模型、局部更新模型、输出模型分开定义（`TodoCreate` / `TodoPatch` / `TodoOut`）。
- 查不到统一抛 `404`，唯一性冲突抛 `409`，创建返回 `201`，删除返回 `204`。
- 用 `model_dump(exclude_unset=True)` 实现安全的局部更新。

## 练习

1. 给 `DELETE /todos` 新增“清空已完成”接口（提示：批量删除 `done=True` 的条目，返回删除数量）。

<details>
<summary>参考答案</summary>

```python
@app.delete("/todos")
def clear_done():
    done_ids = [k for k, v in todos.items() if v["done"]]
    for k in done_ids:
        del todos[k]
    return {"deleted": len(done_ids)}
```

</details>
