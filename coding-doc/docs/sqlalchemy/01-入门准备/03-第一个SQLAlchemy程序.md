# 1.3 第一个 SQLAlchemy 程序

用一个不到 45 行的内存 SQLite 程序，一次性跑通**定义模型 → 建表 → 增 → 查 → 改 → 删**全流程。

## 1. 完整可运行示例

保存为 `hello_sa.py` 并运行 `python hello_sa.py`：

```python
from sqlalchemy import String, create_engine, select
from sqlalchemy.orm import DeclarativeBase, Mapped, Session, mapped_column


class Base(DeclarativeBase):
    pass


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(30))
    age: Mapped[int]

    def __repr__(self) -> str:
        return f"User(id={self.id}, name={self.name!r}, age={self.age})"


engine = create_engine("sqlite:///:memory:")
Base.metadata.create_all(engine)

with Session(engine) as session:
    # 增
    session.add_all([User(name="张三", age=20), User(name="李四", age=25)])
    session.commit()

    # 查
    users = session.scalars(select(User)).all()
    print("查询:", users)

    # 改
    u = session.scalars(select(User).where(User.name == "张三")).one()
    u.age = 21
    session.commit()
    print("更新后:", session.get(User, u.id))

    # 删
    session.delete(u)
    session.commit()
    print("删除后:", session.scalars(select(User)).all())
```

运行输出：

```text
查询: [User(id=1, name='张三', age=20), User(id=2, name='李四', age=25)]
更新后: User(id=1, name='张三', age=21)
删除后: [User(id=2, name='李四', age=25)]
```

## 2. 拆解三大核心对象

以后写再大的项目，都绕不开这三个角色：

| 对象 | 代码 | 职责 |
| --- | --- | --- |
| **`Engine`** | `create_engine("sqlite:///:memory:")` | 数据库连接的入口，内部维护连接池与方言（SQLite/MySQL/PG） |
| **`Base` / 模型类** | `class User(Base):` | 用 Python 类描述表结构；`Base.metadata.create_all(engine)` 按模型创建**还不存在**的表 |
| **`Session`** | `with Session(engine) as session:` | 一次工作单元（Unit of Work）：追踪对象增删改，统一 `commit()` 提交或 `rollback()` 回滚 |

留意两个细节：

- 内存库 `sqlite:///:memory:` 只在当前进程存在，程序退出数据就清空，非常适合练手和快速实验。
- SQLAlchemy 会自动追踪 `u.age = 21` 这种属性赋值（脏检查），所以不需要再调用 `session.add(u)`，直接 `session.commit()` 就能生成 `UPDATE` SQL。

## 常见错误

| 报错 / 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| 增/改/删后重新查询数据没变化 | 忘了调用 `session.commit()` | 退出 `with Session` 时未提交的改动会自动回滚，写操作后务必 `commit()` |
| 直接 `print(u)` 输出 `<User object at 0x...>` | 模型没定义 `__repr__` | 加上 `__repr__` 方便日志和调试 |
| 运行完再开另一个进程看不到表 | 用了 `sqlite:///:memory:` | 想持久化到本地文件改成 `sqlite:///./app.db` |

## 本节小结

- 记住三个核心角色：`Engine`（连接）、`Base` 模型（表结构）、`Session`（对话与事务）。
- SQLAlchemy 2.0 查询统一使用 `select(Model)` + `session.scalars(...)`。
- 写操作（`add` / 改属性 / `delete`）暂存在会话里，调用 `session.commit()` 才会真正落库。

## 练习

1. 在上面示例里再新增一个用户 `User(name="王五", age=30)`，并用 `select(User).where(User.age > 22)` 查出年龄大于 22 的用户。

<details>
<summary>参考答案</summary>

```python
from sqlalchemy import String, create_engine, select
from sqlalchemy.orm import DeclarativeBase, Mapped, Session, mapped_column


class Base(DeclarativeBase):
    pass


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(30))
    age: Mapped[int]

    def __repr__(self) -> str:
        return f"User(id={self.id}, name={self.name!r}, age={self.age})"


engine = create_engine("sqlite:///:memory:")
Base.metadata.create_all(engine)

with Session(engine) as s:
    s.add_all([User(name="张三", age=20), User(name="李四", age=25), User(name="王五", age=30)])
    s.commit()
    print(s.scalars(select(User).where(User.age > 22)).all())
```

输出：

```text
[User(id=2, name='李四', age=25), User(id=3, name='王五', age=30)]
```

</details>
