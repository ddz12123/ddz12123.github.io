# 1.3 第一个 SQLAlchemy 程序

本节用最小可运行程序跑通 SQLAlchemy 2.0 的完整闭环：**定义模型 → 创建 Engine 与表 → Session 内执行 CRUD → 观察生成的 SQL**。

## 1. 三大核心对象及其职责

```mermaid
flowchart LR
    Base["DeclarativeBase + 模型类<br/>在 MetaData 中注册表结构"] --> Engine["Engine<br/>管理方言与连接池（全局单例）"]
    Engine --> Session["Session<br/>维护工作单元、身份映射与事务"]
```

- **模型类（继承 `DeclarativeBase`）**：定义表名、列类型与约束，定义时自动将对应的 `Table` 对象注册到 `Base.metadata`。
- **`Engine`**：持有数据库 URL、SQL 方言（Dialect）与连接池。整个进程通常只创建一次。
- **`Session`**：管理一次逻辑工作单元（Unit of Work）与数据库事务，追踪已加载/新增/修改/删除的对象，并在 `flush()`/`commit()` 时批量生成 SQL。

## 2. 完整示例

保存为 `hello_sa.py`：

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


engine = create_engine("sqlite:///:memory:", echo=False)
Base.metadata.create_all(engine)

with Session(engine) as session:
    # Create
    session.add_all([User(name="张三", age=20), User(name="李四", age=25)])
    session.commit()

    # Read
    users = session.scalars(select(User)).all()
    print("查询:", users)

    # Update（脏检查追踪属性修改）
    u = session.scalars(select(User).where(User.name == "张三")).one()
    u.age = 21
    session.commit()
    print("更新后:", session.get(User, u.id))

    # Delete
    session.delete(u)
    session.commit()
    print("删除后:", session.scalars(select(User)).all())
```

运行 `python hello_sa.py` 输出：

```text
查询: [User(id=1, name='张三', age=20), User(id=2, name='李四', age=25)]
更新后: User(id=1, name='张三', age=21)
删除后: [User(id=2, name='李四', age=25)]
```

## 3. 执行过程与生成的 SQL

若将 `echo=True`，SQLAlchemy 依次发出的核心 SQL 为：

1. **建表（`create_all`）**：
   ```sql
   CREATE TABLE users (
       id INTEGER NOT NULL,
       name VARCHAR(30) NOT NULL,
       age INTEGER NOT NULL,
       PRIMARY KEY (id)
   )
   ```
   `create_all()` 会先检查表是否已存在（SQLite 中查询 `sqlite_master`），仅创建缺失的表。
2. **新增（`add_all` + `commit`）**：
   ```sql
   INSERT INTO users (name, age) VALUES (?, ?)
   ```
   数据库生成自增 `id` 后，SQLAlchemy 将 `id=1`、`2` 回填至对应实例（SQLite 通过 `RETURNING` 或 `lastrowid` 获取）。
3. **查询（`scalars(select(User)).all()`）**：
   ```sql
   SELECT users.id, users.name, users.age FROM users
   ```
4. **修改（`u.age = 21` + `commit`）**：
   `u` 已处于当前 `Session` 追踪中（Persistent 状态）。修改属性会触发内部历史记录（dirty tracking），`commit()` 自动生成：
   ```sql
   UPDATE users SET age=? WHERE users.id = ?
   ```
5. **删除（`session.delete(u)` + `commit`）**：
   ```sql
   DELETE FROM users WHERE users.id = ?
   ```

> **注意**：`u.id` 在第 4 步 `commit()` 后属性已被标记过期（expired）；`print("更新后:", session.get(User, u.id))` 访问 `u.id` 时，Session 会先发一次 `SELECT` 刷新 `u`，再因 `get()` 命中 Identity Map 直接返回同一对象（详见 2.3）。

## 常见错误

| 现象 | 原因 | 解决方法 |
| --- | --- | --- |
| 增删改后数据未持久化 | 未调用 `session.commit()`，`with` 退出时自动回滚 | 在写操作结束处显式调用 `session.commit()` |
| 打印对象显示 `<User object at 0x...>` | 未重写 `__repr__` | 定义 `__repr__` 返回关键字段 |
| 下次运行脚本找不到表 | `sqlite:///:memory:` 为进程内临时内存库 | 需要落盘时改用 `sqlite:///./app.db` |

## 本节小结

- 核心组件：`DeclarativeBase` 模型（注册表元数据）、`Engine`（方言与连接池）、`Session`（工作单元与事务）。
- 所有 SQL 使用占位符参数化绑定，开启 `echo=True` 可直接核对实际生成的 SQL 与参数。
- 写操作在 `commit()` 前仅暂存于会话/未提交事务中，离开 `with Session` 未提交则自动回滚。

## 练习

1. 开启 `echo=True` 重新运行 `hello_sa.py`，观察 `u = ...; u.age = 21; session.commit()` 后执行 `session.get(User, u.id)` 之前多发出的 `SELECT` 语句。
2. 新增 `User(name="王五", age=30)`，并用 `select(User).where(User.age > 22)` 查出年龄大于 22 的记录。

<details>
<summary>参考答案（第 2 题）</summary>

```python
with Session(engine) as s:
    s.add_all([User(name="张三", age=20), User(name="李四", age=25), User(name="王五", age=30)])
    s.commit()
    print(s.scalars(select(User).where(User.age > 22)).all())
```

输出：`[User(id=2, name='李四', age=25), User(id=3, name='王五', age=30)]`

</details>
