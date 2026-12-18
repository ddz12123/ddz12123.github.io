# 5.1 分层版 Todo API 实战

本节组合 `APIRouter`、Pydantic v2、`Depends`、`exclude_unset=True` 与领域异常映射，实现无 `global` 可变状态泄漏的三层 Todo API。持久化版本见 [SQLAlchemy 5.4 接入 FastAPI 实战](../../sqlalchemy/05-进阶主题/04-接入FastAPI实战.md)。

## 1. 请求流与目录结构

```mermaid
flowchart LR
    C["HTTP 客户端"] --> R["routers/todos.py<br/>参数校验 / 领域异常 -> 404/409"]
    R --> S["services/todo_store.py<br/>Lock 并发安全 + 业务规则<br/>（零 FastAPI 依赖）"]
    S -.->|"替换存储层"| DB["SQLAlchemy TodoRepository"]
```

```text
fastapi-todo/
├── app/
│   ├── __init__.py
│   ├── main.py              # 应用装配与 /health
│   ├── schemas/
│   │   ├── __init__.py
│   │   └── todo.py          # 请求/响应 Schema
│   ├── services/
│   │   ├── __init__.py
│   │   └── todo_store.py    # 线程安全内存存储与领域异常
│   └── routers/
│       ├── __init__.py
│       └── todos.py         # HTTP 路由层
└── tests/
    └── test_todos.py        # 5.2 节编写自动化测试
```

## 2. 接口契约

| 方法 | 路径 | 说明 | 状态码 |
| --- | --- | --- | --- |
| `GET` | `/health` | 存活探针 | `200` |
| `POST` | `/api/v1/todos` | 创建（重名返回 `409`，纯空白返回 `400`） | `201` |
| `GET` | `/api/v1/todos` | 分页查询（`done`、`keyword`、`page`、`size`） | `200` |
| `GET` | `/api/v1/todos/{todo_id}` | 详情（不存在返回 `404`） | `200` |
| `PATCH` | `/api/v1/todos/{todo_id}` | 局部更新（`exclude_unset=True`） | `200` |
| `DELETE` | `/api/v1/todos/{todo_id}` | 删除（无响应体） | `204` |

## 3. 各层实现

### `app/schemas/todo.py`

```python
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


class TodoListOut(BaseModel):
    total: int
    items: list[TodoOut]
```

### `app/services/todo_store.py`

设计要点：
- **临界区加锁**：路由为普通 `def`（在 AnyIO 多线程中并发执行），`self._lock` 保护 `_items` 与自增 `_next_id` 的原子读写；`list()` 先在锁内快照 `list(self._items.values())`，随后在锁外执行过滤与切片以缩短持锁时间。
- **返回副本**：每次返回 `dict(item)`，防止调用方在锁外修改内部状态字典。
- **异常解耦**：抛出领域异常 `DuplicateTitleError` / `TodoNotFoundError`，不导入 `fastapi.HTTPException`。

```python
import threading


class DuplicateTitleError(Exception):
    pass


class TodoNotFoundError(Exception):
    pass


class TodoStore:
    def __init__(self) -> None:
        self._lock = threading.Lock()
        self._items: dict[int, dict] = {}
        self._next_id = 1

    def create(self, title: str, done: bool = False) -> dict:
        clean_title = title.strip()
        with self._lock:
            if any(t["title"] == clean_title for t in self._items.values()):
                raise DuplicateTitleError(clean_title)
            item = {"id": self._next_id, "title": clean_title, "done": done}
            self._items[self._next_id] = item
            self._next_id += 1
            return dict(item)

    def list(
        self,
        done: bool | None = None,
        keyword: str | None = None,
        page: int = 1,
        size: int = 10,
    ) -> dict:
        with self._lock:
            rows = list(self._items.values())
        if done is not None:
            rows = [t for t in rows if t["done"] == done]
        if keyword:
            kw = keyword.lower().strip()
            rows = [t for t in rows if kw in t["title"].lower()]
        total = len(rows)  # 先计算过滤后总数，再做分页切片
        start = (page - 1) * size
        return {"total": total, "items": rows[start : start + size]}

    def get(self, todo_id: int) -> dict:
        with self._lock:
            item = self._items.get(todo_id)
            if not item:
                raise TodoNotFoundError(todo_id)
            return dict(item)

    def patch(self, todo_id: int, updates: dict) -> dict:
        with self._lock:
            item = self._items.get(todo_id)
            if not item:
                raise TodoNotFoundError(todo_id)
            if "title" in updates and updates["title"] is not None:
                clean_title = updates["title"].strip()
                if any(k != todo_id and v["title"] == clean_title for k, v in self._items.items()):
                    raise DuplicateTitleError(clean_title)
                updates["title"] = clean_title
            item.update(updates)
            return dict(item)

    def delete(self, todo_id: int) -> None:
        with self._lock:
            if todo_id not in self._items:
                raise TodoNotFoundError(todo_id)
            del self._items[todo_id]


_default_store = TodoStore()


def get_store() -> TodoStore:
    return _default_store
```

### `app/routers/todos.py`

```python
from typing import Annotated

from fastapi import APIRouter, Depends, HTTPException, Query, status

from app.schemas.todo import TodoCreate, TodoListOut, TodoOut, TodoPatch
from app.services.todo_store import (
    DuplicateTitleError,
    TodoNotFoundError,
    TodoStore,
    get_store,
)

router = APIRouter(prefix="/todos", tags=["todos"])
StoreDep = Annotated[TodoStore, Depends(get_store)]


@router.post("", response_model=TodoOut, status_code=status.HTTP_201_CREATED)
def create_todo(body: TodoCreate, store: StoreDep):
    if not body.title.strip():
        raise HTTPException(status_code=400, detail="标题不能为空白")
    try:
        return store.create(body.title, body.done)
    except DuplicateTitleError:
        raise HTTPException(status_code=409, detail="标题已存在")


@router.get("", response_model=TodoListOut)
def list_todos(
    store: StoreDep,
    done: bool | None = None,
    keyword: str | None = None,
    page: Annotated[int, Query(ge=1)] = 1,
    size: Annotated[int, Query(ge=1, le=50)] = 10,
):
    return store.list(done=done, keyword=keyword, page=page, size=size)


@router.get("/{todo_id}", response_model=TodoOut)
def get_todo(todo_id: int, store: StoreDep):
    try:
        return store.get(todo_id)
    except TodoNotFoundError:
        raise HTTPException(status_code=404, detail="Todo 不存在")


@router.patch("/{todo_id}", response_model=TodoOut)
def patch_todo(todo_id: int, body: TodoPatch, store: StoreDep):
    data = body.model_dump(exclude_unset=True)
    if "title" in data and (data["title"] is None or not data["title"].strip()):
        raise HTTPException(status_code=400, detail="标题不能为空白")
    try:
        return store.patch(todo_id, data)
    except TodoNotFoundError:
        raise HTTPException(status_code=404, detail="Todo 不存在")
    except DuplicateTitleError:
        raise HTTPException(status_code=409, detail="标题已存在")


@router.delete("/{todo_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_todo(todo_id: int, store: StoreDep):
    try:
        store.delete(todo_id)
    except TodoNotFoundError:
        raise HTTPException(status_code=404, detail="Todo 不存在")
    return None
```

### `app/main.py`

```python
from fastapi import FastAPI

from app.routers import todos

app = FastAPI(title="Todo API", version="1.0.0")
app.include_router(todos.router, prefix="/api/v1")


@app.get("/health", tags=["system"])
def health():
    return {"status": "ok"}
```

## 4. 启动与 `curl` 验证

```bash
uvicorn app.main:app --reload

curl -X POST http://127.0.0.1:8000/api/v1/todos -H "Content-Type: application/json" -d '{"title":"学习 FastAPI"}'
curl "http://127.0.0.1:8000/api/v1/todos?page=1&size=10"
curl -X PATCH http://127.0.0.1:8000/api/v1/todos/1 -H "Content-Type: application/json" -d '{"done":true}'
curl -i -X DELETE http://127.0.0.1:8000/api/v1/todos/1
```

## 本节小结

- 三层职责：`schemas`（契约）、`services`（线程安全存储与领域异常，零 HTTP 依赖）、`routers`（参数校验与状态码映射）。
- `get_store` 经由 `Depends` 注入，便于 5.2 测试覆盖及后续替换为 SQLAlchemy 2.0 Repository。
