# 6.3 进阶配置、自动生成盲区与数据迁移

前两节已经能应付 80% 的本地开发了。但真到实际项目上线时，新手最容易踩两个大坑：**一是把数据库密码硬编码进 `alembic.ini` 提交到 Git；二是盲目相信 `--autogenerate`，结果把线上整列数据给删了。**

这一节把生产级的 `env.py` 配置、自动生成的 4 大盲区以及“手写数据迁移”一次讲透。

## 1. 生产级 `env.py` 三大必备配置

### 配置 A：从环境变量读取 `DATABASE_URL`

千万别把真实数据库密码写死在 `alembic.ini` 里。在 `alembic/env.py` 顶部动态读取环境变量覆盖即可：

```python
import os
from alembic import context

config = context.config

# 优先读取环境变量 DATABASE_URL；没设时回退到 alembic.ini 里的默认开发地址
db_url = os.getenv("DATABASE_URL")
if db_url:
    # 避坑：密码经过 URL 编码后可能包含 %，ConfigParser 会误认为插值变量，必须转义成 %%
    config.set_main_option("sqlalchemy.url", db_url.replace("%", "%%"))
```

### 配置 B：多文件项目，统一导入所有模型

真实项目通常把模型拆成 `app/models/user.py`、`app/models/order.py` 等好几个文件。建议建一个 `app/models/__init__.py` 把所有模型集中导入一遍：

```python
# app/models/__init__.py
from app.db import Base
from app.models.order import Order  # noqa: F401
from app.models.user import User    # noqa: F401

__all__ = ["Base", "User", "Order"]
```

然后在 `alembic/env.py` 里只写一行 `from app.models import Base`，这样就再也不会漏导某个模型导致生成空迁移。

### 配置 C：给约束起固定名字（`naming_convention`）

如果不给外键、唯一索引起名字，数据库会随机生成匿名名字，**将来想在 `downgrade()` 里删除约束时会报错找不到名字**。在定义 `Base` 时加一套统一命名模板（参见 2.2 节）：

```python
from sqlalchemy import MetaData
from sqlalchemy.orm import DeclarativeBase

NAMING_CONVENTION = {
    "ix": "ix_%(column_0_label)s",
    "uq": "uq_%(table_name)s_%(column_0_name)s",
    "ck": "ck_%(table_name)s_%(constraint_name)s",
    "fk": "fk_%(table_name)s_%(column_0_name)s_%(referred_table_name)s",
    "pk": "pk_%(table_name)s",
}


class Base(DeclarativeBase):
    metadata = MetaData(naming_convention=NAMING_CONVENTION)
```

此外，`context.configure(...)` 里还有两个实用参数：

| 参数 | 作用 |
| --- | --- |
| `compare_type=True` | 检测列类型与长度变化（如 `String(30)` → `String(64)`）；Alembic 1.12+ 已默认 `True` |
| `compare_server_default=True` | 检测数据库默认值 `server_default` 变化 |
| `include_object=fn` | 过滤不想让 Alembic 管的外部表（返回 `False` 就忽略） |

## 2. 必须人工审查：`--autogenerate` 的 4 大盲区

**铁律：生成迁移脚本后，每次都要打开看一眼！** Alembic 不是读心术，下面 4 种情况它一定会识别错或漏掉：

### 盲区 1：列改名（最危险，会直接丢数据！）

假设你把 `User.name` 改名成 `User.username`，Alembic 看不出这是“改名”，会直接生成**删旧列 + 建新列**：

```python
# ❌ 自动生成的危险代码：执行后原来的 name 数据全部丢失！
def upgrade() -> None:
    op.drop_column("users", "name")
    op.add_column("users", sa.Column("username", sa.String(length=30), nullable=False))
```

**正确改法**：手动改成 `op.alter_column`（注意 `existing_type` 对 MySQL 必填）：

```python
# ✅ 保留原数据的正确改法
def upgrade() -> None:
    op.alter_column(
        "users",
        "name",
        new_column_name="username",
        existing_type=sa.String(length=30),
        existing_nullable=False,
    )


def downgrade() -> None:
    op.alter_column(
        "users",
        "username",
        new_column_name="name",
        existing_type=sa.String(length=30),
        existing_nullable=False,
    )
```

### 盲区 2：表改名

同理，把表 `users` 改成 `accounts` 时，Alembic 会生成 `drop_table` + `create_table`。必须手动改成：

```python
def upgrade() -> None:
    op.rename_table("users", "accounts")


def downgrade() -> None:
    op.rename_table("accounts", "users")
```

### 盲区 3：给已有数据的表新增 `NOT NULL` 非空列

表里已经有 1 万行旧数据时，直接执行 `op.add_column("users", sa.Column("phone", sa.String(20), nullable=False))` 会因为旧行没有 `phone` 值而直接报错！

安全的**三步迁移法**：

1. **先加允许为空的列**：`op.add_column("users", sa.Column("phone", sa.String(20), nullable=True))`；
2. **回填历史默认值**（见下一小节数据迁移，或设 `server_default`）：把旧行的 `NULL` 补成合法值；
3. **收紧为 `NOT NULL`**：`op.alter_column("users", "phone", existing_type=sa.String(20), nullable=False)`。

### 盲区 4：PostgreSQL 枚举成员增删等高级 DDL

`--autogenerate` 不会自动检测 PostgreSQL `ENUM` 类型新增/删除成员，也不会检测纯视图、触发器等变更，需要手写 `op.execute("ALTER TYPE ...")`。

## 3. 手写数据迁移（顺便洗历史数据）

有些变更不是改表结构，而是“给历史用户的空昵称统一填成用户名”。这时用**不加 `--autogenerate`** 的命令生成空白脚本：

```bash
alembic revision -m "backfill user nickname"
```

在生成的脚本里使用 `op.get_bind()` + `sa.text(...)` 写原生 SQL：

```python
from alembic import op
import sqlalchemy as sa


def upgrade() -> None:
    # 获取当前迁移连接，安全执行参数化 SQL
    conn = op.get_bind()
    conn.execute(sa.text("UPDATE users SET nickname = name WHERE nickname IS NULL"))


def downgrade() -> None:
    # 数据回填通常无法精准还原，可留空或按业务说明处理
    pass
```

> **重要习惯：不要在迁移脚本里直接 `from app.models import User`！**
> 迁移脚本代表的是“**当年那一刻**的表结构”，而 `app/models.py` 会随着业务不断修改。如果半年后你删了 `User` 某个字段，再从头跑旧迁移脚本就会直接 `AttributeError` 报错。

## 常见坑速查

| 现象 / 报错 | 原因 | 解法 |
| --- | --- | --- |
| `ValueError: invalid interpolation syntax` | `DATABASE_URL` 密码含 `%` 号 | `db_url.replace("%", "%%")` 后再传入 `set_main_option` |
| 生成的脚本 `upgrade()` 里全是 `pass` | 模型没导全，或表结构已一致 | 检查 `app/models/__init__.py` 是否导入了新模型，并在 `env.py` 导入 `Base` |
| `downgrade()` 删唯一约束/外键报错找不到名字 | 没配置 `naming_convention` | 在 `Base` 的 `MetaData` 中加入统一命名约定 |
| 历史迁移重新执行时报错模型字段不存在 | 迁移脚本里直接 import 了业务 ORM 类 | 改用 `sa.text(...)` 或 `op.get_bind()` 原生操作 |

## 本节小结

- 生产环境通过环境变量覆盖 `DATABASE_URL`（记得转义 `%`），并在 `Base` 配置 `naming_convention`；
- 每次 `--autogenerate` 后必须人工检查：**列改名、表改名、新增 `NOT NULL` 列、PG 枚举**；
- 数据回填用空白 `alembic revision -m "..."` + `op.get_bind().execute(sa.text(...))`，**不要**在迁移脚本里 import 业务模型类。

下一节收官：[6.4 异步项目、FastAPI 集成与团队协作](04-异步项目与团队协作实战.md)。
