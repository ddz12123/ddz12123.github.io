# 2.3 Session 会话详解

> 一句话：搞懂 `sessionmaker`、`flush` vs `commit`、`rollback`，以及新手最常遇到的 `DetachedInstanceError`。

## 知识点 1：`flush`、`commit`、`rollback` 与 `expire_on_commit`

- `session.add(obj)`：加入会话追踪（暂未发 SQL）。
- `session.flush()`：立刻把 SQL 发给数据库（可提前拿到自增 `id`），但**尚未提交事务**，可随时回滚。
- `session.commit()`：提交事务，持久化保存；默认提交后会**过期（expire）**对象上的所有属性。
- `session.rollback()`：撤销当前事务里未提交的所有改动（出错时必须调用）。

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

运行结果：

```text
add 前 id: None
flush 后 id: 1
commit 后 id: 1
rollback 后: 30
expire_on_commit=False: 王五 31
```

## 知识点 2：对象生命周期与 `DetachedInstanceError`

当 `commit()` 后退出 `with Session` 块（且没有在块内重新读取属性），对象处于**已脱离（Detached）且已过期**状态。此时在外面读 `u.name` 会报错：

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

运行结果：

```text
DetachedInstanceError: Instance <User at 0x22126881eb0> is not bound to a Session; attribute refresh operation cannot proceed (Background on this error at: https://sqlalche.me/e/21/bhk3)
```

（`0x...` 内存地址每次运行不同。）

## 常见错误

### 1. 在 `with Session()` 外访问 ORM 属性报 `DetachedInstanceError`

✅ 方案一：在 `with` 块内取完所需数据。方案二：给 `sessionmaker` 加 `expire_on_commit=False`（异步和 DTO 转换场景很常用）。

### 2. 捕获异常后忘了 `session.rollback()`

一次 `IntegrityError` 后，如果不 `rollback()`，该 Session 会处于失效状态，后续查询全部失败。

## 小结

- `flush` 发 SQL 不提交，`commit` 真正落盘，`rollback` 撤销改动。
- 一律用 `with SessionLocal() as s:` 管理会话，确保连接归还连接池。
- 避免 `DetachedInstanceError`：在会话内读取完数据，或配置 `expire_on_commit=False`。

## 练习

1. 用 `session.add(u)` 后分别在 `flush()` 前后打印 `u.id`，观察区别。

<details>
<summary>参考答案</summary>

见知识点 1 代码：`add` 后 `u.id` 为 `None`，`flush()` 后即可拿到数据库分配的自增 `id`（如 `1`），此时若 `rollback()` 该记录不会留在库里。

</details>
