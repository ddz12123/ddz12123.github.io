# 5.4 异步 SQLAlchemy

在基于 `asyncio` 的高并发服务（例如纯异步 FastAPI / 爬虫采集器）中，可以使用异步引擎与 `AsyncSession` 避免数据库 I/O 阻塞事件循环。

> 前置提醒：**并不是所有项目都需要异步**。如果用普通同步 FastAPI `def` 路由 + 同步 SQLAlchemy（见下一节 [5.5 接入 FastAPI 实战](05-接入FastAPI实战.md)），FastAPI 会自动放到线程池运行，代码更简单、踩坑少得多。

## 1. 安装异步驱动

SQLite 用 `aiosqlite`，MySQL 用 `aiomysql`，PostgreSQL 用 `asyncpg`，同时需要 `greenlet`：

```bash
python -m pip install aiosqlite greenlet
```

## 2. 和同步版相比，只有四处变化

| 对比项 | 同步 SQLAlchemy | 异步 SQLAlchemy |
| --- | --- | --- |
| 连接 URL | `sqlite:///./app.db` | `sqlite+aiosqlite:///./app.db` |
| 工厂函数 | `create_engine` / `sessionmaker` | `create_async_engine` / `async_sessionmaker` |
| 建表 | `Base.metadata.create_all(engine)` | `await conn.run_sync(Base.metadata.create_all)` |
| 关联加载 | 默认懒加载可用（但不推荐） | **禁止隐式懒加载**，必须显式 `selectinload(...)` |

```python
import asyncio

from sqlalchemy import ForeignKey, String, select
from sqlalchemy.ext.asyncio import async_sessionmaker, create_async_engine
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship, selectinload


class Base(DeclarativeBase):
    pass


class AUser(Base):
    __tablename__ = "a_users"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(30))
    notes: Mapped[list["ANote"]] = relationship(back_populates="user")


class ANote(Base):
    __tablename__ = "a_notes"

    id: Mapped[int] = mapped_column(primary_key=True)
    text: Mapped[str] = mapped_column(String(100))
    user_id: Mapped[int] = mapped_column(ForeignKey("a_users.id"))
    user: Mapped[AUser] = relationship(back_populates="notes")


async def main() -> None:
    engine = create_async_engine("sqlite+aiosqlite:///:memory:")
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)

    SessionLocal = async_sessionmaker(engine, expire_on_commit=False)
    async with SessionLocal() as s:
        s.add(AUser(name="小明", notes=[ANote(text="异步第一条")]))
        await s.commit()

    async with SessionLocal() as s:
        u = await s.scalar(select(AUser).options(selectinload(AUser.notes)))
        print("异步预加载:", u.name, [n.text for n in u.notes])

    await engine.dispose()


asyncio.run(main())
```

输出：

```text
异步预加载: 小明 ['异步第一条']
```

## 3. 头号天坑：`MissingGreenlet`

下面两种操作在异步模式下**都会**试图在非协程上下文里悄悄发同步 I/O，直接炸出 `MissingGreenlet`：

```text
sqlalchemy.exc.StatementError: (sqlalchemy.exc.MissingGreenlet) greenlet_spawn has not been called; can't call await_() here. Was IO attempted in an unexpected place?
```

1. **访问未预加载的关联属性**（如查询时没加 `selectinload(AUser.notes)`，却读了 `u.notes`）→ 一律在 `select()` 中加 `.options(selectinload(...))` 或 `.options(joinedload(...))`。
2. **`await s.commit()` 后直接读取对象属性，但没设 `expire_on_commit=False`** → `async_sessionmaker(engine, expire_on_commit=False)` 是异步标配。

## 常见错误

| 报错 / 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `StatementError: (MissingGreenlet)` | 隐式懒加载，或 `commit()` 后访问过期属性 | 查关联显式加 `selectinload(...)`，工厂加 `expire_on_commit=False` |
| `ValueError: the greenlet library is required` | 没装 `greenlet` | `python -m pip install greenlet` |
| 在 `async def` 里误用同步 `create_engine` / `Session` | 阻塞事件循环 | 异步代码统一配异步驱动和 `AsyncSession` |

## 本节小结

- 异步四件套：`create_async_engine`、`async_sessionmaker(expire_on_commit=False)`、`await conn.run_sync(...)`、`await engine.dispose()`。
- **异步模式下永远禁止隐式懒加载**，查询关联一律显式 `selectinload(...)`。
- 如果项目不是极高并发 I/O 密集场景，同步 SQLAlchemy 往往更简单稳健。

## 练习

1. 在上面示例最后再加一个 `async with SessionLocal() as s:` 块，查询并打印所有 `AUser` 的 `name`（不加载 `notes`）。

<details>
<summary>参考答案</summary>

```python
async with SessionLocal() as s:
    names = (await s.scalars(select(AUser.name))).all()
    print(names)
```

</details>
