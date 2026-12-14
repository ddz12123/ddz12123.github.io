# 5.4 异步 SQLAlchemy

> 一句话：学会用 `create_async_engine` + `AsyncSession` 写异步数据库操作，并避开最常见的 `MissingGreenlet` 报错。

先安装异步依赖（SQLite 用 `aiosqlite`；MySQL 用 `aiomysql`；PostgreSQL 用 `asyncpg`）：

```bash
pip install aiosqlite greenlet
```

## 知识点 1：异步建表、写入与预加载查询

与同步版相比，只有四处不同：

- 连接串加上异步驱动：`sqlite+aiosqlite:///:memory:`。
- 用 `create_async_engine` 和 `async_sessionmaker`。
- 建表在异步连接里用 `await conn.run_sync(Base.metadata.create_all)`。
- **异步下禁止隐式懒加载**：访问关联关系必须显式用 `selectinload(...)` 预加载，否则触发 `MissingGreenlet`！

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


async def main():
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

运行结果：

```text
异步预加载: 小明 ['异步第一条']
```

## 常见错误

### 1. 异步下直接访问未预加载的关系报 `MissingGreenlet`

查询时不加 `selectinload(AUser.notes)`，直接读 `u.notes` 会触发异常（外层包在 `StatementError` 里）：

```text
sqlalchemy.exc.StatementError: (sqlalchemy.exc.MissingGreenlet) greenlet_spawn has not been called; can't call await_() here. Was IO attempted in an unexpected place?
```

✅ 一律在 `select(...)` 里加上 `.options(selectinload(...))`（或 `joinedload(...)`）。

### 2. 忘了给 `async_sessionmaker` 设 `expire_on_commit=False`

`await s.commit()` 后如果直接读 `u.name`，同样会因尝试隐式刷新而触发 `MissingGreenlet`。

## 小结

- 异步核心件：`create_async_engine` + `async_sessionmaker(expire_on_commit=False)` + `await conn.run_sync(...)`。
- 关联关系必须显式 `selectinload` 预加载，程序结束前 `await engine.dispose()`。
- 并非所有项目都需要异步；普通业务同步 SQLAlchemy 更简单、更不易踩坑。

## 练习

1. 在上面异步代码中再调用一次 `await s.scalar(select(AUser))` 查出 `u.name` 并打印。

<details>
<summary>参考答案</summary>

```python
async with SessionLocal() as s:
    u = await s.scalar(select(AUser))
    print(u.name)
```

</details>
