# 3.1 数据库与 ORM 入门

数据库负责持久化数据：内存中的字典在服务重启后丢失，数据库则长期保存并提供高效查询、并发安全与事务保证。ORM（Object Relational Mapping，对象关系映射）把表映射为类、行映射为对象，使 Python 代码以对象方式操作数据库。

## 1. 关系型数据库

关系型数据库以表组织数据：

**users 表**

| id | username | email | created_at |
|----|----------|-------|------------|
| 1 | xiaoming | xm@qq.com | 2026-01-01 |
| 2 | xiaohong | xh@qq.com | 2026-01-02 |

**posts 表**

| id | title | author_id |
|----|-------|-----------|
| 1 | 我的第一篇文章 | 1 |
| 2 | Python 学习笔记 | 1 |

术语对照：

- **表（table）**：一类数据的集合，如用户表、文章表。
- **行（row）/ 记录**：一条数据，如一个用户。
- **列（column）/ 字段**：一个属性，如 username。
- **主键（primary key）**：唯一标识一行的字段，通常是自增的 `id`。
- **外键（foreign key）**：指向另一张表主键的字段，如 `posts.author_id = 1` 表示作者是 users 表中 id 为 1 的用户，即关系型数据库的「关系」。

| 数据库 | 特点 | 本教程 |
|--------|------|--------|
| SQLite | 零安装、一个文件就是一个数据库 | 教学用 |
| MySQL | 流行的开源数据库 | 讲连接方法 |
| PostgreSQL | 功能强的开源数据库 | 讲连接方法 |

教学使用 SQLite：无需安装数据库软件，同一套 SQLAlchemy 代码可切换到 MySQL/PostgreSQL，通常只需改连接字符串。

## 2. SQL 与 CRUD

数据库只懂 **SQL**（Structured Query Language）。四个基本操作合称 CRUD（Create、Read、Update、Delete）：

```sql
-- 查询（Read）
SELECT * FROM users WHERE age > 18;

-- 插入（Create）
INSERT INTO users (username, email) VALUES ('xiaoming', 'xm@qq.com');

-- 更新（Update）
UPDATE users SET email = 'new@qq.com' WHERE id = 1;

-- 删除（Delete）
DELETE FROM users WHERE id = 1;
```

ORM 会生成 SQL，但调试时仍需看懂基本语法以核对生成的 SQL。

## 3. ORM：用对象操作数据库

| 数据库世界 | Python 世界 |
|-----------|-------------|
| 表 users | 类 `User` |
| 一行记录 | 一个对象 `user` |
| 一个字段 | 一个属性 `user.username` |

插入对比：

```python
# 不用 ORM：手写 SQL
cursor.execute(
    "INSERT INTO users (username, email) VALUES (?, ?)",
    ("xiaoming", "xm@qq.com"),
)

# 用 ORM（SQLAlchemy）
user = User(username="xiaoming", email="xm@qq.com")
db.add(user)
db.commit()
```

查询对比：

```python
# 不用 ORM
rows = cursor.execute("SELECT * FROM users WHERE age > ?", (18,)).fetchall()
name = rows[0][1]          # 用下标取字段，极易出错

# 用 ORM
users = db.scalars(select(User).where(User.age > 18)).all()
name = users[0].username   # 对象属性，编辑器有补全
```

ORM 的价值：

1. 不拼 SQL 字符串，天然防注入。
2. 面向对象，代码可读、编辑器可补全。
3. 跨数据库：同一套代码用于 SQLite/MySQL/PostgreSQL。
4. 管理关系：`post.author.username` 直接访问关联数据，不用手写 JOIN。

## 4. SQLAlchemy 的两层

- **Core**：底层，负责连接管理与 SQL 表达式构建。
- **ORM**：高层，「类 ↔ 表」映射，构建在 Core 之上；本教程主要学 ORM 层。

版本：本教程全部使用 SQLAlchemy 2.0 风格（`Mapped` / `mapped_column` / `select()`）。旧教程中的 `Column(...)`、`db.query(User)` 是 1.x 风格，新项目用 2.0 风格。

## 本章小结

- 数据库持久化数据；关系型数据库以表存储，靠外键建立关联。
- SQL 是数据库的操作语言，核心是 CRUD 四类操作。
- ORM 把表映射成类、行映射成对象，用 Python 风格操作数据库。
- 本教程用 SQLAlchemy 2.0 语法 + SQLite 教学。
