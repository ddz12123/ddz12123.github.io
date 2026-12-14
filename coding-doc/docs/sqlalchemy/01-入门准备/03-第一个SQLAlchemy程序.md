# 1.3 第一个 SQLAlchemy 程序

> 一句话：用一个不到 35 行的内存 SQLite 程序，一次性跑通建表、插入、查询、更新、删除全流程。

## 知识点 1：完整可运行例子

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

运行结果：

```text
查询: [User(id=1, name='张三', age=20), User(id=2, name='李四', age=25)]
更新后: User(id=1, name='张三', age=21)
删除后: [User(id=2, name='李四', age=25)]
```

## 知识点 2：逐行理解三大核心对象

- **`Engine`**（`create_engine(...)`）：数据库连接的起点，负责管理连接池与执行 SQL。
- **`Base` / 模型类**（`DeclarativeBase`）：用 Python 类描述表结构；`Base.metadata.create_all(engine)` 按模型创建不存在的表。
- **`Session`**（`with Session(engine) as session:`）：一次业务对话窗口，负责追踪改动、提交事务（`commit`）和关闭连接。

## 常见错误

### 1. 改了数据忘了 `session.commit()`

`add()`、`delete()` 或修改对象属性只是暂存在会话中，**不调用 `commit()` 不会真正写入数据库**。

### 2. 直接打印对象只看到内存地址

没写 `__repr__` 时打印结果是 `<User object at 0x...>`。加上 `__repr__` 调试方便很多。

## 小结

- 三大核心：`Engine`（连接）、模型类（表结构）、`Session`（操作与事务）。
- SQLAlchemy 2.0 统一用 `select(User)` + `session.scalars(...)` 查询。
- 写操作（增、改、删）结束后记得 `session.commit()`。

## 练习

1. 在上面例子中新增一个用户 `"王五", 30`，并打印年龄大于 22 的用户。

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
