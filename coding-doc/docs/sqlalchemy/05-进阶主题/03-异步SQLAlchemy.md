# 5.3 异步 SQLAlchemy

在 `asyncio` 事件循环（如纯异步 FastAPI、`aiohttp`、高并发采集器）中调用同步 DBAPI 会阻塞事件循环。SQLAlchemy 2.0 异步扩展通过 `AsyncEngine` / `AsyncSession` 与 **`greenlet`** 桥接层实现非阻塞 I/O。

## 1. 原理与依赖

- **适用判断**：仅当整个服务链路均为异步（`async def` 路由 + 异步 Redis/HTTP 客户端）时采用异步 SQLAlchemy；若使用 FastAPI 普通 `def` 路由（线程池执行），同步 SQLAlchemy 更简洁且避免 `MissingGreenlet`。
- **底层机制**：SQLAlchemy ORM 核心内部保持同步调用栈；异步驱动通过 `greenlet` 协程在真正发生 socket 读写时挂起当前协程并交出控制权给事件循环。

| 数据库 | 依赖安装 | URL 协议 |
| --- | --- | --- |
| SQLite | `python -m pip install aiosqlite greenlet` | `sqlite+aiosqlite:///./app.db` |
| MySQL | `python -m pip install aiomysql greenlet` | `mysql+aiomysql://user:pwd@127.0.0.1:3306/db` |
| PostgreSQL | `python -m pip install asyncpg greenlet` | `postgresql+asyncpg://user:pwd@127.0.0.1:5432/db` |

## 2. 同步 vs 异步 API 对照

| 操作 | 同步 | 异步 |
| --- | --- | --- |
| 创建引擎 | `create_engine(url)` | `create_async_engine(url)` |
| 会话工厂 | `sessionmaker(engine)` | `async_sessionmaker(engine, expire_on_commit=False)` |
| 上下文管理 | `with SessionLocal() as s:` | `async with SessionLocal() as s:` |
| DDL `create_all` | `Base.metadata.create_all(engine)` | `async with engine.begin() as conn: await conn.run_sync(Base.metadata.create_all)` |
| 查询 / 提交 / 刷新 | `s.scalars(stmt)` / `s.commit()` / `s.refresh(u)` | `await s.scalars(stmt)` / `await s.commit()` / `await s.refresh(u)` |
| 登记/标记删除 | `s.add(u)` / `s.delete(u)` | **`s.add(u)`（无 `await`）** / **`await s.delete(u)`** |
| 流式查询 | `s.scalars(stmt).partitions(n)` | `async for x in await s.stream_scalars(stmt):` |
| 释放连接池 | `engine.dispose()` | `await engine.dispose()` |

> **关键区别**：`s.add()` 仅修改内存状态，**不加 `await`**；`await s.delete(obj)` 因可能触发同步级联/外键加载而定义为协程方法，**必须加 `await`**。模型定义与 `select()` 语句语法与同步版完全一致。

## 3. 完整示例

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

    # 异步场景必设 expire_on_commit=False
    SessionLocal = async_sessionmaker(engine, expire_on_commit=False)

    async with SessionLocal() as s:
        u = AUser(name="小明", notes=[ANote(text="异步第一条")])
        s.add(u)
        await s.commit()
        print("提交后直接读标量:", u.name)

    async with SessionLocal() as s:
        # 显式预加载关联，防止触发隐式懒加载
        stmt = select(AUser).options(selectinload(AUser.notes))
        user = await s.scalar(stmt)
        assert user is not None
        print("异步预加载:", user.name, [n.text for n in user.notes])

    # 流式遍历示例
    async with SessionLocal() as s:
        stream = await s.stream_scalars(select(AUser).order_by(AUser.id))
        async for row in stream:
            print("stream:", row.name)

    await engine.dispose()


asyncio.run(main())
```

输出：

```text
提交后直接读标量: 小明
异步预加载: 小明 ['异步第一条']
stream: 小明
```

## 4. `MissingGreenlet` 根因与全部规避措施

```text
sqlalchemy.exc.StatementError: (sqlalchemy.exc.MissingGreenlet) greenlet_spawn has not been called; can't call await_() here. Was IO attempted in an unexpected place?
```

**触发原理**：在异步上下文中直接访问普通的 Python 属性（非 `await` 表达式），若该属性处于未加载/过期状态，ORM 会尝试在当前栈帧内同步触发 I/O，而此处不在 SQLAlchemy 的 `greenlet_spawn` 托管桥接中，于是抛 `MissingGreenlet`。

四类常见触发源及对应解法：

1. **访问未预加载的关联属性（`u.notes`）**：查询统一加 `.options(selectinload(...))`（集合首选）或 `.options(joinedload(...))`（标量，集合需 `.unique()`）。可在模型上设 `lazy="raise"` 在开发阶段暴露遗漏。
2. **`await s.commit()` 后访问过期标量列（`u.name`）**：`async_sessionmaker(engine, expire_on_commit=False)`。
3. **访问含 `server_default` / `onupdate` 的新列**：`commit()` 后显式执行 `await s.refresh(u, attribute_names=["updated_at"])`（或在模型/列上配置 `eager_defaults=True` 配合 PG `RETURNING`）。
4. **访问 `deferred=True` 延迟加载列**：查询时用 `.options(undefer(Model.col))`。

## 5. `pytest-asyncio` 与跨事件循环陷阱

`pytest-asyncio` 中每条测试默认创建独立事件循环；若模块级 `engine` 的连接池（`QueuePool`）保留了上一条测试事件循环创建的连接，下一条测试会报 `RuntimeError: Task ... attached to a different loop`。解法：
- 测试引擎使用 `poolclass=NullPool`；或在与 `loop_scope="function"` 绑定的 fixture 中创建并在 teardown 中 `await engine.dispose()`。

## 常见错误

| 报错 / 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `MissingGreenlet` | 触发了隐式懒加载或读取过期/未刷新属性 | `selectinload` + `expire_on_commit=False` + 必要时 `await s.refresh()` |
| `TypeError: object NoneType can't be used in 'await'` | 对 `s.add(u)` 使用了 `await` | 去掉 `await`，写 `s.add(u)` |
| `RuntimeWarning: coroutine 'AsyncSession.delete' was never awaited` | `s.delete(u)` 漏写 `await` | 改成 `await s.delete(u)` |
| `Task ... attached to a different loop` | 连接池跨事件循环复用连接 | 测试环境传 `poolclass=NullPool` 并每测 `dispose()` |

## 本节小结

- 异步关键组合：`create_async_engine` + `async_sessionmaker(expire_on_commit=False)` + `await conn.run_sync(...)` + `await engine.dispose()`。
- 注意 `s.add()` 同步无 `await`，`await s.delete()` 异步须 `await`。
- 禁止隐式懒加载：所有关系均需 `selectinload`/`joinedload` 预加载；配合 `lazy="raise"` 及早暴露缺陷。
