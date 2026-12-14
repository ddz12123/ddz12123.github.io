# 2.3 Session：与数据库对话的窗口

Session 是增删改查的入口：新增对象或修改属性只是登记，`commit()` 才一次性写入数据库。

```python
from sqlalchemy.orm import Session

with Session(engine) as session:
    user = User(name="张三", email="zs@example.com", age=25)
    session.add(user)      # 放入购物车（数据库还没变）
    session.commit()       # 结算（此刻才真正执行 INSERT）
```

（假定已定义 `User` 模型与 `engine`，见 2.1、2.2。）

## 两种创建方式

直接创建，适合脚本和简单场景：

```python
from sqlalchemy.orm import Session

with Session(engine) as session:
    ...
```

用 `sessionmaker` 工厂：

```python
from sqlalchemy.orm import sessionmaker

# 程序启动时创建一次"会话工厂"
SessionLocal = sessionmaker(bind=engine)

# 之后随处使用工厂生产会话
with SessionLocal() as session:
    ...
```

`sessionmaker` 把配置（绑定哪个 engine 等）集中在一处，FastAPI 项目使用这种方式（见第 6 章）。

与 Engine 相反：Engine 全局只有一个，Session 用完即关。每个请求或任务单元创建一个新 Session，不要用全局 Session（并发下会互相干扰）。

## 核心方法

| 方法 | 作用 |
|------|------|
| `session.add(obj)` | 登记一个新对象（待插入） |
| `session.add_all([obj, ...])` | 批量登记 |
| `session.get(User, 主键)` | 按主键查一个对象 |
| `session.execute(stmt)` | 执行查询/更新语句，返回 Result |
| `session.scalars(stmt)` | 执行查询，直接返回对象序列（最常用） |
| `session.delete(obj)` | 登记删除 |
| `session.commit()` | 提交：把所有待办真正写入数据库 |
| `session.rollback()` | 回滚：撤销本次事务的所有未提交改动 |
| `session.refresh(obj)` | 从数据库重新加载该对象的最新数据 |
| `session.flush()` | 把待办 SQL 发给数据库执行，但**不提交**事务 |
| `session.close()` | 关闭会话（with 语法会自动调用） |

## 修改属性自动追踪（dirty tracking）

从 Session 查出的对象直接改属性，commit 时自动生成 UPDATE：

```python
with Session(engine) as session:
    user = session.get(User, 1)     # 查出 id=1 的用户
    user.age = 26                   # 直接改属性，Session 已记下这笔账
    session.commit()                # 自动执行 UPDATE users SET age=26 WHERE id=1
```

没有 `session.update(user)` 方法，这个机制叫脏数据追踪（dirty tracking）。

## 对象的四种状态

```mermaid
flowchart LR
    t["Transient（游离态）<br/>刚创建，和数据库无关"]
    p["Pending（待定态）<br/>已 add 登记，未写入数据库"]
    per["Persistent（持久态）<br/>数据库里有对应行，且被 session 跟踪"]
    d["Detached（脱管态）<br/>数据库里有行，但没有 session 跟踪它了"]
    t -->|"session.add()"| p
    p -->|"session.commit() / flush()"| per
    per -->|"session.close()"| d
```

```python
user = User(name="张三", age=25)   # Transient：纯内存对象
print(user.id)                     # None

with Session(engine) as session:
    session.add(user)              # Pending：已登记，未入库
    session.commit()               # Persistent：已入库
    print(user.id)                 # 1  ← commit 后自动拿到数据库分配的主键

# with 结束，session 关闭
print(user.name)                   # Detached：仍可读到已加载的属性
```

Detached 对象注意：

```python
with Session(engine) as session:
    user = session.get(User, 1)

# session 已关闭
print(user.posts)   # ❌ 可能报错 DetachedInstanceError
```

`user.posts` 这类关系属性是懒加载，访问时才查数据库，Session 关闭后无法加载（解决办法见 4.4）。因此应在 Session 存活期间用完对象。

## commit / rollback / flush

`commit()` 做三件事：① 把所有待办 SQL 发给数据库（即 flush）；② 提交事务，改动永久生效；③ 让所有对象过期，下次访问属性时自动重新查询，保证拿到最新值。

```python
session.commit()
```

出错时回滚：

```python
with Session(engine) as session:
    try:
        session.add(user1)
        session.add(user2)          # 假设这条违反唯一约束
        session.commit()
    except Exception:
        session.rollback()          # user1、user2 都不会入库——要么全成，要么全不成
        raise
```

这组操作作为整体成败，即**事务（Transaction）**（见 5.2）。

也可以让 Session 自己管理事务块：

```python
with Session(engine) as session:
    with session.begin():       # 块结束自动 commit；有异常自动 rollback
        session.add(user1)
        session.add(user2)
```

`flush()` 把 SQL 发到数据库执行（比如让新对象拿到自增 id），但事务没提交，随时可回滚：

```python
with Session(engine) as session:
    user = User(name="张三", email="zs@example.com", age=25)
    session.add(user)
    session.flush()          # 执行 INSERT，但未提交
    print(user.id)           # 1 ← 已经拿到 id 了
    session.rollback()       # 撤销这条 INSERT
```

典型用途：先拿到主对象的 id，再用这个 id 创建关联对象，最后一起 commit。

## session.get()：按主键查询

```python
user = session.get(User, 1)       # 按主键查，查不到返回 None
if user is None:
    print("用户不存在")
```

同一 Session 内已加载过的对象，`get` 直接返回内存中的对象，不再查库。这层缓存叫 **Identity Map**：同一 Session 内，同一行数据永远只对应同一个 Python 对象。

## 标准使用模式

脚本模式（本教程前几章使用）：

```python
with Session(engine) as session:
    # ...增删改查...
    session.commit()
```

事务块模式（推荐，异常自动回滚）：

```python
with Session(engine) as session, session.begin():
    ...   # 结束自动 commit，异常自动 rollback
```

Web 应用模式（第 6 章用依赖注入实现）：

```text
请求到达 → 创建 session → 处理业务 → commit → 关闭 session → 返回响应
                                └── 出异常 → rollback → 关闭 session
```

## 小结

- `add` 与属性修改只是登记，`commit` 才写入数据库。
- Engine 全局一个；Session 短命多个，用完即关。
- 查出来的对象改属性会被自动追踪，commit 时自动 UPDATE。
- 四种状态：Transient → Pending → Persistent → Detached。
- `commit` 提交事务，`rollback` 回滚，`flush` 发送 SQL 但不提交。
- `session.get(User, id)` 是按主键查询的最快方式。