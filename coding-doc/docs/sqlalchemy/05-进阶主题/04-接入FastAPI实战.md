# 5.4 接入 FastAPI 实战

本节将 [FastAPI 5.1 分层版 Todo API 实战](../../fastapi/05-实战测试与部署/01-TodoAPI实战.md) 的内存 `TodoStore` 替换为 **SQLAlchemy 2.0 Repository**，保持 HTTP 契约、状态码与 Pydantic Schema 结构不变，并说明连接池与测试隔离做法。

## 1. 请求级 `Session` 生命周期

```mermaid
flowchart LR
    Req["HTTP 请求"] --> Dep["Depends(get_db)<br/>创建 SessionLocal()"]
    Dep --> Repo["TodoRepository(db)"]
    Repo --> Exit{"请求完成状态"}
    Exit -->|"正常"| Close["finally: db.close()<br/>归还连接池"]
    Exit -->|"未捕获异常"| Rb["db.rollback() + raise"] --> Close
```

- **`engine` 与 `SessionLocal`**：模块级单例（共享连接池）。
- **`Session`**：由 `Depends(get_db)` 按请求创建，在同一请求内因 FastAPI 依赖缓存只创建一次，并在响应结束前于 `finally` 中必关归还连接。

## 2. 目录结构

```text
fastapi-todo/
├── app/
│   ├── main.py              # lifespan 与路由挂载
│   ├── db.py                # Engine、SessionLocal、Base、get_db
│   ├── models/
│   │   └── todo.py          # SQLAlchemy ORM 表模型
│   ├── schemas/
│   │   └── todo.py          # Pydantic v2 Schema（from_attributes=True）
│   ├── repositories/
│   │   └── todo_repo.py     # 纯 SQLAlchemy 数据访问层（不导入 FastAPI）
│   └── routers/
│       └── todos.py         # HTTP 路由层（映射领域异常 -> 404 / 409）
└── tests/
    └── test_todos_db.py     # 基于 dependency_overrides 的隔离测试
```

## 3. 各层实现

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
# autoflush=False：避免在只读 SELECT 前意外触发尚未准备好提交的 INSERT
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

输出模型开启 `ConfigDict(from_attributes=True)` 后，Pydantic v2 可直接读取 ORM 实例属性（代替 v1 的 `orm_mode = True`）：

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

Repository 层**不导入 FastAPI**，通过自定义领域异常屏蔽 `sqlalchemy.exc.IntegrityError` 与 `None`：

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
            stmt = stmt.where(Todo.title.contains(keyword.strip(), autoescape=True))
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

由于注入的是**同步 `Session`**，路由函数统一声明为普通 **`def`**（交由 AnyIO 线程池并发执行，默认并发上限 40；因此同步连接池 `pool_size + max_overflow` 不宜远低于实际活跃并发度，或需根据压测调整）：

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
from app.models import todo as _todo_model  # noqa: F401 - 确保注册至 Base.metadata
from app.routers import todos


@asynccontextmanager
async def lifespan(_app: FastAPI):
    # 仅限本地开发；生产环境改为 Alembic 迁移（见第 6 章）
    Base.metadata.create_all(engine)
    yield


app = FastAPI(title="Todo API (SQLAlchemy)", version="1.0.0", lifespan=lifespan)
app.include_router(todos.router, prefix="/api/v1")
```

## 4. `pytest` 数据库隔离夹具写法

通过 `tmp_path` 为每条测试提供独立 SQLite 文件并覆盖 `get_db`，可避免污染开发库且支持正常测试 `commit()` 与 `IntegrityError`：

```python
# tests/test_todos_db.py
import pytest
from fastapi.testclient import TestClient
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

from app.db import Base, get_db
from app.main import app


@pytest.fixture
def client(tmp_path):
    test_engine = create_engine(
        f"sqlite:///{tmp_path / 'test.db'}",
        connect_args={"check_same_thread": False},
    )
    TestingSession = sessionmaker(bind=test_engine, autoflush=False)
    Base.metadata.create_all(test_engine)

    def override_get_db():
        db = TestingSession()
        try:
            yield db
        finally:
            db.close()

    app.dependency_overrides[get_db] = override_get_db
    with TestClient(app) as c:
        yield c
    app.dependency_overrides.clear()
    test_engine.dispose()
```

> 生产上若使用多约束表，捕获 `IntegrityError` 时应核对底层 constraint 名称再映射为 `409 DuplicateTitleError`，避免将 `NOT NULL`/`FOREIGN KEY` 误报为标题重复。

## 常见错误

| 报错 / 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `ResponseValidationError`（无法读取 ORM 属性） | 输出模型未配置 `from_attributes=True` | 在 `TodoOut` 添加 `model_config = ConfigDict(from_attributes=True)` |
| SQLite `ProgrammingError: objects created in a thread...` | 缺 `check_same_thread=False` | 传入 `connect_args={"check_same_thread": False}` |
| `no such table: todos` | `create_all()` 前未导入 `app.models.todo` | 在 `main.py` 或 `models/__init__.py` 提前导入模型 |
| 同步 `Session` 放入 `async def` 路由导致吞吐崩溃 | 阻塞主事件循环 | 同步 `Session` 仅配普通 `def` 路由 |
| 高并发下 Pool `TimeoutError` | `yield` 依赖未 `close()` 或 `pool_size + max_overflow` 过小 | 确认 `finally: db.close()` 且合理匹配线程池/并发上限 |

## 本节小结

- `Engine` 单例 + `Depends(get_db)` 管请求级 `Session`（异常回滚、`finally` 必关）。
- Repository 层屏蔽 SQLAlchemy 细节与 `IntegrityError`；Schema 输出开启 `ConfigDict(from_attributes=True)`。
- 同步 `Session` 配普通 `def` 路由；测试通过 `app.dependency_overrides[get_db]` 注入隔离库并记得 `dispose()`。
