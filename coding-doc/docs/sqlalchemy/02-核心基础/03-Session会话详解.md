# 2.3 Session 会话、身份映射与生命周期

`Session` 是 SQLAlchemy ORM 的核心运行时对象，实现**工作单元（Unit of Work）**与**身份映射（Identity Map）**两种模式，并管理数据库事务边界。

## 1. `sessionmaker` 与线程安全边界

```python
from sqlalchemy.orm import sessionmaker

SessionLocal = sessionmaker(
    bind=engine,
    autoflush=True,         # 默认 True：执行 SELECT 前自动 flush 待写入对象，保证查询能看到本会话未提交改动
    expire_on_commit=True,  # 默认 True：commit() 后将所有已加载实例属性标记为过期
)
```

- **`Engine`**：线程安全，全局单例。
- **`Session`**：**非线程安全、非协程安全**。不可在模块级共享一个全局 `session`；每个请求、后台任务或事务单元必须独立创建并用 `with SessionLocal() as s:` 关闭（归还连接池）。
- `autoflush=True` 时，若在 `s.add(invalid_obj)` 后紧接着执行一次 `SELECT`，会提前触发 `INSERT` 并在查询行抛出 `IntegrityError`；在 Web 层手动控制 `flush`/`commit` 时，常显式设为 `autoflush=False`。

## 2. 身份映射（Identity Map）

同一个 `Session` 内部按 `(映射类, 主键元组)` 维护一张弱引用字典。同一主键在同一会话中只会存在**唯一一个 Python 实例**：

```python
with SessionLocal() as s:
    u1 = s.get(User, 1)
    u2 = s.get(User, 1)
    u3 = s.scalars(select(User).where(User.id == 1)).one()
    print(u1 is u2, u1 is u3)  # True True
```

结果：
- 修改 `u1.age = 40` 会直接反映到 `u2.age` 与 `u3.age`；
- 第二次 `s.get(User, 1)` 命中 Identity Map，**不发 SQL**；
- `select()` 查询仍会发 SQL 到数据库，但 SQLAlchemy 默认保留内存里尚未刷新的实例属性，除非传入 `execution_options={"populate_existing": True}` 强制覆盖刷新。

## 3. 核心方法语义对照

| 方法 | 发出 SQL | 事务状态变化 | 对象状态/属性影响 |
| --- | --- | --- | --- |
| `s.add(obj)` / `s.add_all([...])` | 否 | 无 | `transient` → `pending`（递归处理 `save-update` 级联） |
| `s.flush()` | **是**（按外键拓扑排序批量发 `INSERT`/`UPDATE`/`DELETE`） | 保持当前未提交事务 | `pending` → `persistent`，回填自增主键与数据库默认值 |
| `s.commit()` | 先隐式 `flush()`，再发 `COMMIT` | 结束当前事务（下次操作触发 autobegin） | 若 `expire_on_commit=True`，所有属性标记 expired |
| `s.rollback()` | 发 `ROLLBACK` | 清空失败状态，开启干净会话 | `pending` 移除，已加载对象全部标记 expired |
| `s.refresh(obj, attribute_names=...)` | **是**（立即发 `SELECT`） | 无 | 重新从数据库读取指定或全部列覆盖内存属性 |
| `s.expire(obj)` / `s.expire_all()` | 否 | 无 | 立即清空内存属性值，下次访问时重新 `SELECT` |
| `s.expunge(obj)` / `s.expunge_all()` | 否 | 无 | 从当前 Session 移出（`persistent` → `detached`） |
| `s.merge(obj)` | 可能发 `SELECT` | 无 | 按主键合并外部/游离对象状态到当前 Session 的托管实例，返回托管实例 |

## 4. `flush` / `commit` / `rollback` 行为验证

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
    print("add 前 id:", u.id)       # None
    s.add(u)
    print("add 后 id:", u.id)       # None（尚未 flush）
    s.flush()
    print("flush 后 id:", u.id)     # 1（事务未提交，主子表已可引用 u.id）
    s.commit()
    print("commit 后 id:", u.id)    # 1

with SessionLocal() as s:
    u3 = s.get(User, 1)
    u3.age = 999
    s.rollback()
    print("rollback 后 age:", s.get(User, 1).age)  # 30

SessionNoExpire = sessionmaker(bind=engine, expire_on_commit=False)
with SessionNoExpire() as s:
    u2 = s.get(User, 1)
    u2.age = 31
    s.commit()
print("expire_on_commit=False:", u2.name, u2.age)  # 王五 31
```

输出：

```text
add 前 id: None
add 后 id: None
flush 后 id: 1
commit 后 id: 1
rollback 后 age: 30
expire_on_commit=False: 王五 31
```

## 5. ORM 对象 5 种生命周期状态

可通过 `sqlalchemy.inspect(obj)` 在运行时查看实例状态（如 `inspect(u).pending`、`inspect(u).persistent`、`inspect(u).detached`）：

```mermaid
stateDiagram-v2
    [*] --> Transient: "User(name='王五')"
    Transient --> Pending: "s.add(u)"
    Pending --> Persistent: "s.flush() / s.commit()"
    Persistent --> Expired: "commit() (expire_on_commit=True)"
    Expired --> Persistent: "Session 内访问属性触发 SELECT"
    Persistent --> Deleted: "s.delete(u) + s.flush()"
    Deleted --> Detached: "s.commit()"
    Persistent --> Detached: "s.expunge(u) / 关闭 Session"
    Detached --> [*]
```

| 状态 | 有主键 Identity？ | 已绑定 Session？ | 特征 |
| --- | --- | --- | --- |
| `transient` | 否 | 否 | 纯内存新实例 |
| `pending` | 否 | 是 | 已加入 Session 等待 `flush()` |
| `persistent` | 是 | 是 | 对应数据库行；属性修改会被脏检查追踪 |
| `deleted` | 是 | 是 | 已 `flush()` 执行 `DELETE`，待 `commit()` |
| `detached` | 是 | 否 | 曾入库但已脱离 Session（访问未加载/过期属性抛 `DetachedInstanceError`） |

## 6. `DetachedInstanceError` 触发条件与处理方案

触发链：`commit()` 默认将实例所有列标为 expired → 退出 `with Session` 使实例变为 `detached` → 外部代码读取 `u.name` → ORM 试图按主键重查刷新，但实例已无绑定 Session → 抛出 `DetachedInstanceError`。

```python
from sqlalchemy.orm.exc import DetachedInstanceError

with sessionmaker(bind=engine)() as s:
    u = User(name="赵六", age=25)
    s.add(u)
    s.commit()

try:
    print(u.name)
except DetachedInstanceError as e:
    print(str(e).splitlines()[0])
```

处理方案：

1. **会话内提取 DTO / 字典**（同步 Web 层推荐）：在 `Session` 关闭前完成 Pydantic `model_validate(obj)` 或字段读取。
2. **设置 `expire_on_commit=False`**：异步 SQLAlchemy 必选；同步层若需在 `commit()` 后继续读取标量列也可用。**注意**：该选项**无法**解决访问**从未加载过的懒加载关联属性**（如 `u.posts`）引发的 `DetachedInstanceError`，关联属性必须在会话内通过 `selectinload`/`joinedload` 预加载。

## 常见错误

| 报错 / 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `DetachedInstanceError` | 会话关闭后访问了过期属性或未加载的关联属性 | 会话内转换为 DTO；或设 `expire_on_commit=False` + 显式预加载关联 |
| `PendingRollbackError` | 前一操作异常（如 `IntegrityError`）后未执行 `rollback()` | 在 `except` 分支第一时间调用 `s.rollback()` |
| `InvalidRequestError: Instance ... is already persistent` | 把已绑定 `s1` 的对象 `add` 进 `s2` | 先 `s1.expunge(obj)`，或使用 `s2.merge(obj)` |
| 并发下数据串乱或报连接状态异常 | 多线程共用全局 `Session` 实例 | 改为每次请求/任务独立 `with SessionLocal() as s:` |

## 本节小结

- `Session` 实现 Unit of Work 与 Identity Map，同一主键在单会话内始终映射同一 Python 对象。
- `flush()` 发 SQL 拿主键但不提交；`commit()` 隐式 flush 并提交事务，默认过期全部属性。
- `Session` 非线程安全，按请求/任务生命周期创建并确保关闭。
- `DetachedInstanceError` 根源是离开会话后触发了属性刷新或懒加载。
