# 5.5 接入 FastAPI 实战

在 [FastAPI 5.1 分层版 Todo API 实战](../../fastapi/05-实战测试与部署/01-TodoAPI实战.md) 里，我们把数据存在线程安全的内存字典 `TodoStore` 中。这一节演示如何**不动路由语义和 Pydantic 接口契约**，只把存储层替换成 **SQLAlchemy 2.0 + SQLite**（换 MySQL/PG 只需改连接 URL）。

## 1. 请求级 `Session` 生命周期

在 Web 服务里，**`Engine` 全局单例，而 `Session` 必须一请求一创建、一结束就关闭**：

```mermaid
flowchart LR
    Req["HTTP 请求"] --> Dep["Depends(get_db)<br/>创建 Session"]
    Dep --> Router["router / TodoRepository<br/>读写数据库"]
    Router --> Ok{"正常返回？"}
    Ok -->|"是"| Close["finally: db.close()<br/>归还连接池"]
    Ok -->|"抛异常"| Rb["db.rollback()"] --> Close
```

## 2. 目录结构

```text
fastapi-todo/
├── app/
│   ├── main.py              # 启动建表（生产改用 Alembic）+ 挂载路由
│   ├── db.py                # Engine、SessionLocal、Base、get_db
│   ├── models/
│   │   └── todo.py          # SQLAlchemy ORM 模型
│   ├── schemas/
│   │   └── todo.py          # Pydantic 请求/响应模型（from_attributes=True）
│   ├── repositories/
│   │   └── todo_repo.py     # 数据访问层（不导入 FastAPI）
│   └── routers/
│       └── todos.py         # HTTP 路由层（映射业务异常 -> 404/409）
```

## 3. 各层核心代码

### `app/db.py`

```python
import os
from collections.abc import Generator

from sqlalchemy import create_engine
from sqlalchemy.orm import DeclarativeBase, Session, sessionmaker

DATABASE_URL = os.getenv("DATABASE_URL", "sqlite:///./todos.db")
connect_args = {"check_same_thread": False} if DATABASE_URL.startswith("sqlite") else {}

engine = create_engine(
    DATABASE_URL,
    connect_args=connect_args,
    pool_pre_ping=True,
)
SessionLocal = sessionmaker(bind=engine, autoflush=False)


class Base(DeclarativeBase):
    pass


def get_db() -> Generator[Session, None, None]:
    db = SessionLocal()
    try:
        yield db
    except Exception:
        db.rollback()
        raise
    finally:
        db.close()
```

### `app/models/todo.py`

```python
from sqlalchemy import Boolean, String
from sqlalchemy.orm import Mapped, mapped_column

from app.db import Base


class Todo(Base):
    __tablename__ = "todos"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(100), unique=True, index=True)
    done: Mapped[bool] = mapped_column(Boolean, default=False)
```

### `app/schemas/todo.py`

只需给 `TodoOut` 加上 `model_config = ConfigDict(from_attributes=True)`，Pydantic v2 就能直接把 ORM `Todo` 对象序列化成 JSON：

```python
from pydantic import BaseModel, ConfigDict, Field


class TodoCreate(BaseModel):
    title: str = Field(min_length=1, max_length=100)
    done: bool = False


class TodoPatch(BaseModel):
    title: str | None = Field(default=None, min_length=1, max_length=100)
    done: bool | None = None


class TodoOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    title: str
    done: bool


class TodoListOut(BaseModel):
    total: int
    items: list[TodoOut]
```

### `app/repositories/todo_repo.py`

保持和 FastAPI 5.1 完全一致的领域异常（`DuplicateTitleError`、`TodoNotFoundError`），**不导入 FastAPI**：

```python
from sqlalchemy import func, select
from sqlalchemy.exc import IntegrityError
from sqlalchemy.orm import Session

from app.models.todo import Todo


class DuplicateTitleError(Exception):
    pass


class TodoNotFoundError(Exception):
    pass


class TodoRepository:
    def __init__(self, db: Session) -> None:
        self._db = db

    def create(self, title: str, done: bool = False) -> Todo:
        item = Todo(title=title.strip(), done=done)
        self._db.add(item)
        try:
            self._db.commit()
        except IntegrityError as exc:
            self._db.rollback()
            raise DuplicateTitleError(title) from exc
        self._db.refresh(item)
        return item

    def list(
        self,
        *,
        done: bool | None = None,
        keyword: str | None = None,
        page: int = 1,
        size: int = 10,
    ) -> dict:
        stmt = select(Todo)
        if done is not None:
            stmt = stmt.where(Todo.done.is_(done))
        if keyword:
            stmt = stmt.where(Todo.title.contains(keyword.strip()))
        total = self._db.scalar(select(func.count()).select_from(stmt.subquery())) or 0
        items = self._db.scalars(
            stmt.order_by(Todo.id.desc()).offset((page - 1) * size).limit(size)
        ).all()
        return {"total": total, "items": items}

    def get(self, todo_id: int) -> Todo:
        item = self._db.get(Todo, todo_id)
        if item is None:
            raise TodoNotFoundError(todo_id)
        return item

    def patch(self, todo_id: int, updates: dict) -> Todo:
        item = self.get(todo_id)
        if "title" in updates and updates["title"] is not None:
            item.title = updates["title"].strip()
        if "done" in updates and updates["done"] is not None:
            item.done = updates["done"]
        try:
            self._db.commit()
        except IntegrityError as exc:
            self._db.rollback()
            raise DuplicateTitleError(item.title) from exc
        self._db.refresh(item)
        return item

    def delete(self, todo_id: int) -> None:
        item = self.get(todo_id)
        self._db.delete(item)
        self._db.commit()
```

### `app/routers/todos.py` 与 `app/main.py`

```python
# app/routers/todos.py
from typing import Annotated

from fastapi import APIRouter, Depends, HTTPException, Query, status
from sqlalchemy.orm import Session

from app.db import get_db
from app.repositories.todo_repo import DuplicateTitleError, TodoNotFoundError, TodoRepository
from app.schemas.todo import TodoCreate, TodoListOut, TodoOut, TodoPatch

router = APIRouter(prefix="/todos", tags=["todos"])


def get_repo(db: Annotated[Session, Depends(get_db)]) -> TodoRepository:
    return TodoRepository(db)


RepoDep = Annotated[TodoRepository, Depends(get_repo)]


@router.post("", response_model=TodoOut, status_code=status.HTTP_201_CREATED)
def create_todo(body: TodoCreate, repo: RepoDep):
    if not body.title.strip():
        raise HTTPException(status_code=400, detail="标题不能为空白")
    try:
        return repo.create(body.title, body.done)
    except DuplicateTitleError:
        raise HTTPException(status_code=409, detail="标题已存在")


@router.get("", response_model=TodoListOut)
def list_todos(
    repo: RepoDep,
    done: bool | None = None,
    keyword: str | None = None,
    page: Annotated[int, Query(ge=1)] = 1,
    size: Annotated[int, Query(ge=1, le=50)] = 10,
):
    return repo.list(done=done, keyword=keyword, page=page, size=size)


@router.get("/{todo_id}", response_model=TodoOut)
def get_todo(todo_id: int, repo: RepoDep):
    try:
        return repo.get(todo_id)
    except TodoNotFoundError:
        raise HTTPException(status_code=404, detail="Todo 不存在")


@router.patch("/{todo_id}", response_model=TodoOut)
def patch_todo(todo_id: int, body: TodoPatch, repo: RepoDep):
    data = body.model_dump(exclude_unset=True)
    if "title" in data and (data["title"] is None or not data["title"].strip()):
        raise HTTPException(status_code=400, detail="标题不能为空白")
    try:
        return repo.patch(todo_id, data)
    except TodoNotFoundError:
        raise HTTPException(status_code=404, detail="Todo 不存在")
    except DuplicateTitleError:
        raise HTTPException(status_code=409, detail="标题已存在")


@router.delete("/{todo_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_todo(todo_id: int, repo: RepoDep):
    try:
        repo.delete(todo_id)
    except TodoNotFoundError:
        raise HTTPException(status_code=404, detail="Todo 不存在")
    return None
```

```python
# app/main.py
from contextlib import asynccontextmanager

from fastapi import FastAPI

from app.db import Base, engine
from app.models import todo as _todo_model  # noqa: F401 - 确保模型注册到 Base.metadata
from app.routers import todos


@asynccontextmanager
async def lifespan(_app: FastAPI):
    # 仅开发/演示使用 create_all；生产环境请用 Alembic（见 5.3）
    Base.metadata.create_all(engine)
    yield


app = FastAPI(title="Todo API (SQLAlchemy)", version="1.0.0", lifespan=lifespan)
app.include_router(todos.router, prefix="/api/v1")
```

:::tip 路由函数用 `def` 而不是 `async def`
上面所有路由都用的是普通 **`def`**！因为这里注入的是**同步 `Session`**——FastAPI 会自动把 `def` 路由丢进线程池并发执行，不会堵住主事件循环。只有搭配 5.4 的 `AsyncSession` 时才把路由改成 `async def`。
:::

:::tip 测试时怎么隔离数据库？
借助 `app.dependency_overrides[get_db]` 注入独立的测试库 `SessionLocal`（配合事务回滚或临时 SQLite 文件），就能零污染跑完整套 `pytest` 接口测试。
:::

## 本节小结

- `Engine` 全局单例，`Session` 通过 `Depends(get_db)` 做到**一请求一会话、`finally` 必关闭**。
- `repositories/` 层把 `IntegrityError`、`None` 翻译成领域异常，路由层只管转成 `409` / `404`。
- Pydantic v2 输出模型加上 `ConfigDict(from_attributes=True)` 即可直接返回 ORM 对象。
- 同步 `Session` 配普通 `def` 路由；`AsyncSession` 配 `async def` 路由，绝不混用。
