# 2.3 Session 会话详解

`Session` 是 SQLAlchemy ORM 中最核心也最容易踩坑的对象。弄懂 **`flush`、`commit`、`rollback`** 和 **对象生命周期**，`DetachedInstanceError` 这类报错基本就能彻底告别。

## 1. ORM 对象的 5 种生命周期状态

```mermaid
stateDiagram-v2
    [*] --> Transient: "User(name=...)"
    Transient --> Pending: "session.add(u)"
    Pending --> Persistent: "flush() / commit()"
    Persistent --> Expired: "commit() 默认过期属性"
    Expired --> Persistent: "再次访问属性时自动查库"
    Persistent --> Deleted: "session.delete(u) + flush()"
    Persistent --> Detached: "关闭 Session"
    Detached --> [*]
```

- **Transient（瞬态）**：刚 `new` 出来的 Python 对象，跟数据库和 Session 都没关系。
- **Pending（待定）**：调用 `session.add(u)` 后被 Session 追踪，但还没发 `INSERT`。
- **Persistent（持久）**：已和数据库某一行绑定，在 `Session` 内修改属性会被自动追踪。
- **Expired（过期）**：`commit()` 默认会清空对象缓存的属性，下次在 Session 内读取时会重新 `SELECT`。
- **Detached（游离）**：`with Session()` 退出后对象脱离 Session；此时如果它处于**过期**状态又去读 `u.name`，就会触发 **`DetachedInstanceError`**！

## 2. `flush` vs `commit` vs `rollback` 与 `expire_on_commit`

| 方法 | 发 SQL 吗？ | 事务提交了吗？ | 典型用途 |
| --- | --- | --- | --- |
| `session.add(obj)` | 否 | 否 | 登记到会话，等待统一刷新 |
| `session.flush()` | **是** | 否（仍可回滚） | 提交前提前拿自增 `id`，好给子表填外键 |
| `session.commit()` | 是（内部先 flush） | **是** | 正式落盘；默认会让对象属性进入过期状态 |
| `session.rollback()` | 撤销未提交改动 | 否（开启干净状态） | 捕获异常后**必须调用**，恢复会话可用状态 |
| `session.refresh(obj)` | **是** | — | 重新从数据库拉最新值（如 `server_default` 字段） |

```python
from sqlalchemy import String, create_engine
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, sessionmaker


class Base(DeclarativeBase):
    pass


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(30))
    age: Mapped[int]


engine = create_engine("sqlite:///:memory:")
Base.metadata.create_all(engine)
SessionLocal = sessionmaker(bind=engine)

with SessionLocal() as s:
    u = User(name="王五", age=30)
    print("add 前 id:", u.id)
    s.add(u)
    s.flush()
    print("flush 后 id:", u.id)
    s.commit()
    print("commit 后 id:", u.id)

# 回滚演示
with SessionLocal() as s:
    u3 = s.get(User, 1)
    u3.age = 999
    s.rollback()
    print("rollback 后:", s.get(User, 1).age)

# 会话关闭后仍想读取属性，设 expire_on_commit=False
SessionNoExpire = sessionmaker(bind=engine, expire_on_commit=False)
with SessionNoExpire() as s:
    u2 = s.get(User, 1)
    u2.age = 31
    s.commit()
print("expire_on_commit=False:", u2.name, u2.age)
```

输出：

```text
add 前 id: None
flush 后 id: 1
commit 后 id: 1
rollback 后: 30
expire_on_commit=False: 王五 31
```

## 3. 亲眼看看 `DetachedInstanceError`

```python
from sqlalchemy import String, create_engine
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, sessionmaker
from sqlalchemy.orm.exc import DetachedInstanceError


class Base(DeclarativeBase):
    pass


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(30))


engine = create_engine("sqlite:///:memory:")
Base.metadata.create_all(engine)

with sessionmaker(bind=engine)() as s:
    u = User(name="王五")
    s.add(u)
    s.commit()  # commit 后默认过期

try:
    print(u.name)
except DetachedInstanceError as e:
    print("DetachedInstanceError:", str(e).splitlines()[0])
```

运行后会抛出类似下面异常（内存地址每次不同）：

```text
DetachedInstanceError: Instance <User at 0x...> is not bound to a Session; attribute refresh operation cannot proceed
```

:::tip 什么时候用 `expire_on_commit=False`？
- 在 Web 接口里先把 ORM 对象转换成 Pydantic/DTO 再关 Session，可以保持默认 `True`。
- 在**异步 SQLAlchemy**、或者需要在 `commit()` 后直接返回对象给调用方读字段时，推荐配置 **`expire_on_commit=False`**。
:::

## 常见错误

| 报错 / 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| 退出 `with Session` 后访问 `u.name` 报 `DetachedInstanceError` | `commit()` 让对象属性过期，离开 Session 无法再刷新 | 在 `with` 块内读完所需字段（或转为 dict/DTO），或设置 `expire_on_commit=False` |
| 捕获 `IntegrityError` 后继续查询报 `PendingRollbackError` | 出错后没有调用 `session.rollback()` | 在 `except` 分支里先 `session.rollback()` |
| 把同一个 `Session` 放进全局变量跨线程共用 | `Session` **不是线程安全**的 | 每个请求/任务用 `with SessionLocal() as s:` 独立创建和关闭 |

## 本节小结

- `flush` 发 SQL 拿主键但不提交；`commit` 落盘并默认过期属性；`rollback` 撤销当前事务。
- 始终用 `with SessionLocal() as s:` 管理会话生命周期，确保连接归还连接池。
- 记住 `Engine` 全局单例，而 `Session` 按请求/任务短生命周期创建。

## 练习

1. 在 `session.add(u)` 后、分别在 `flush()` 前后打印 `u.id`，然后调用 `s.rollback()` 而不是 `s.commit()`，验证重新查询时表里有没有这条记录。

<details>
<summary>参考答案</summary>

`add()` 后 `u.id` 为 `None`，`flush()` 后拿到数据库分配的 `id`（如 `1`），但因为随后执行了 `rollback()`，表里不会留下这条记录。

</details>
