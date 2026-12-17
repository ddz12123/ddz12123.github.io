# 附录 A：常见错误与解决

纯 SQLAlchemy 2.0 高频报错速查，按报错关键词直接定位原因与改法。

| 报错 / 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `DetachedInstanceError: Instance ... is not bound to a Session` | 退出 `with Session` 后访问了已过期的属性 | 在会话内读完数据/转 DTO，或设 `expire_on_commit=False`（见 2.3） |
| `PendingRollbackError` / 后续查询全报错 | 捕获 `IntegrityError` 等异常后没回滚 | 在 `except` 分支里立刻调用 `session.rollback()`（见 2.3 / 3.1） |
| `IntegrityError: UNIQUE constraint failed` | 违反了唯一约束 | 回滚后返回业务冲突提示或 HTTP `409` |
| 改了对象属性但数据库没变 | 忘了调用 `session.commit()` | 写入操作后显式 `commit()`，或用 `with s.begin():` |
| 查询拿到 `[(User(...),)]` 元组而非对象 | 单表查询误用了 `session.execute()` | 改用 `session.scalars(select(User)).all()`（见 3.2） |
| `User.email is None` 查不出空值 | Python 提前把 `is None` 求值为 `False` | 改成 `User.email.is_(None)`（见 3.3） |
| `stmt.where(...)` 过滤条件没生效 | `select()` 不可变，漏了接返回值 | 写成 `stmt = stmt.where(...)`（见 3.3） |
| `InvalidRequestError: The unique() method must be invoked` | `joinedload` 加载集合关系未去重 | 加 `.unique().all()`，或改用 `selectinload`（见 4.4） |
| `InvalidRequestError: A transaction is already begun` | 查过数据后又调了 `s.begin()`（autobegin） | 把查询和写操作全部放进开头的 `with s.begin():`（见 5.2） |
| `StatementError: (MissingGreenlet) ...` | 异步模式下触发了隐式懒加载 | 加 `selectinload(...)` 预加载，并设 `expire_on_commit=False`（见 5.4） |
| 循环访问 `a.posts` 发出大量 SQL | 默认懒加载引起 N+1 问题 | 用 `selectinload` 或 `joinedload`（见 4.4） |
| `create_all` 后表没建出来 | 模型文件未提前 `import`，未注册进 `Base.metadata` | 在调用 `create_all` 前先导入模型模块 |
| 改了模型列，数据库表没变化 | `create_all` 不修改已有表 | 使用 Alembic 迁移（见 5.3） |
| Alembic `--autogenerate` 生成空迁移 | `env.py` 中 `target_metadata` 未设置或模型未导入 | 导入 `Base` 和全部模型并设 `target_metadata = Base.metadata` |
| `ForeignKey` 报错找不到表 | 括号里写了 Python 类名 | 改成 `__tablename__` 对应的表名，如 `ForeignKey("authors.id")` |
| `__table_args__` 单项报错 | 元组只有一项时漏了末尾逗号 | 写成 `(UniqueConstraint(...),)` |
| 原地改 `JSON` 字典没落库 | 没触发属性脏检查 | 重新赋新 dict，或调 `flag_modified(obj, "col")`（见 2.4） |
| 左连接统计空部门得到 `1` 而不是 `0` | 用了 `func.count()` | 改成 `func.count(右表.id)`（见 5.1） |

:::tip
Web 接口层（FastAPI / Pydantic / 422 / CORS / 鉴权）报错请查 [FastAPI 附录 A：常见错误排查](../../fastapi/附录/01-常见错误排查.md)。
:::
