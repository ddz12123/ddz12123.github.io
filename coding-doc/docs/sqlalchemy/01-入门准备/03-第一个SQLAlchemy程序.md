# 1.3 第一个 SQLAlchemy 程序

一个最小的 SQLAlchemy 程序只做五步：建引擎、定义模型、建表、插入数据、查询数据。各步细节在第 2 章展开。

## 完整代码

在项目目录下新建 `first_demo.py`：

```python
"""我的第一个 SQLAlchemy 程序：一个极简用户管理"""
from sqlalchemy import create_engine, String, select
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, Session

# ========== 第 1 步：创建引擎（告诉 SQLAlchemy 数据库在哪） ==========
# sqlite:///first.db 表示使用当前目录下的 first.db 文件
# echo=True 会把生成的 SQL 打印出来，学习期间强烈建议开着
engine = create_engine("sqlite:///first.db", echo=True)


# ========== 第 2 步：定义模型（用 Python 类描述数据表长什么样） ==========
class Base(DeclarativeBase):
    """所有模型的基类，整个项目只需要定义一次"""
    pass


class User(Base):
    """User 类 ←→ users 表"""
    __tablename__ = "users"          # 对应的表名

    id: Mapped[int] = mapped_column(primary_key=True)       # 主键，自动递增
    name: Mapped[str] = mapped_column(String(50))           # 名字，最长50字符
    email: Mapped[str] = mapped_column(String(100))         # 邮箱
    age: Mapped[int]                                        # 年龄

    def __repr__(self) -> str:
        return f"User(id={self.id}, name={self.name!r}, age={self.age})"


# ========== 第 3 步：建表（根据模型在数据库里创建真实的表） ==========
Base.metadata.create_all(engine)


# ========== 第 4 步：插入数据 ==========
with Session(engine) as session:
    zhangsan = User(name="张三", email="zhangsan@example.com", age=25)
    lisi = User(name="李四", email="lisi@example.com", age=30)
    wangwu = User(name="王五", email="wangwu@example.com", age=17)

    session.add_all([zhangsan, lisi, wangwu])   # 放进会话
    session.commit()                            # 提交，真正写入数据库


# ========== 第 5 步：查询数据 ==========
with Session(engine) as session:
    # 查询所有成年用户（age >= 18），按年龄排序
    stmt = select(User).where(User.age >= 18).order_by(User.age)
    users = session.scalars(stmt).all()

    print("\n========== 查询结果 ==========")
    for user in users:
        print(f"  {user.name}，{user.age}岁，邮箱 {user.email}")
```

## 运行

```bash
python first_demo.py
```

`echo=True` 会先打印每步执行的 SQL，末尾是查询结果：

```text
========== 查询结果 ==========
  张三，25岁，邮箱 zhangsan@example.com
  李四，30岁，邮箱 lisi@example.com
```

17 岁的王五被 `where(User.age >= 18)` 过滤。数据存在项目目录的 `first.db` 文件里，可用 DB Browser for SQLite 查看 `users` 表。

再次运行会再插入 3 条数据：`create_all` 跳过已存在的表，插入代码每次都执行。要重新开始就删掉 `first.db`。

## 第 1 步：create_engine

```python
engine = create_engine("sqlite:///first.db", echo=True)
```

Engine 代表到某个数据库的连接方式，整个程序只创建一次。`echo=True` 打印实际执行的 SQL。

## 第 2 步：定义模型

```python
class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(50))
```

- 继承 `Base` 的类会被 SQLAlchemy 登记注册；
- `Mapped[int]` 声明该列在 Python 中是 `int`；
- `mapped_column(...)` 补充主键、长度等数据库层面的细节。

## 第 3 步：create_all 建表

```python
Base.metadata.create_all(engine)
```

`create_all` 扫描所有继承 `Base` 的模型类并执行 `CREATE TABLE`，已存在的表跳过。生成的 SQL：

```sql
CREATE TABLE users (
    id INTEGER NOT NULL,
    name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL,
    age INTEGER NOT NULL,
    PRIMARY KEY (id)
)
```

## 第 4 步：Session 与 commit

```python
with Session(engine) as session:
    session.add_all([zhangsan, lisi, wangwu])
    session.commit()
```

Session（会话）是所有增删改查的入口：`add` 只登记对象，`commit` 才写入数据库；`with` 保证会话用完自动关闭。

## 第 5 步：select 查询

```python
stmt = select(User).where(User.age >= 18).order_by(User.age)
users = session.scalars(stmt).all()
```

先用 `select()` **构建**查询语句（此时还没碰数据库），再交给 `session.scalars()` **执行**并拿回 `User` 对象列表。生成的 SQL：

```sql
SELECT users.id, users.name, users.email, users.age
FROM users
WHERE users.age >= ?
ORDER BY users.age
```

`User.age >= 18` 不是普通布尔比较：SQLAlchemy 重载了运算符，该表达式生成 SQL 中的 `WHERE age >= 18`。

## 小结

- 五步流程：**Engine → 模型 → 建表 → Session 写入 → select 查询**；
- `echo=True` 打印每步生成的 SQL；
- `add` 只登记、`commit` 才写入数据库；
- `User.age >= 18` 是查询表达式，不是布尔值。