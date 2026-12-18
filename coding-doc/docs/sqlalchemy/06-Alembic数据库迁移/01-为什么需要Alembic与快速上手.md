# 6.1 为什么需要 Alembic 与第一个迁移

前几章我们一直用 `Base.metadata.create_all(engine)` 来建表，新手刚跑通项目时会觉得很省事。但只要项目真正开始迭代，你马上就会撞上一堵墙。

## 为什么 `create_all()` 不够用？

假设线上已经有一张 `users` 表（里面存着 1 万条真实用户数据），今天需求要求给用户加一个 `email` 字段。你改了 Python 模型类：

```python
class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(30))
    email: Mapped[str | None] = mapped_column(String(100))  # 新加的字段
```

然后重启程序，再次执行 `Base.metadata.create_all(engine)`——**数据库里的 `users` 表根本不会多出 `email` 列！**

因为 `create_all()` 只干一件事：“如果表不存在，就 `CREATE TABLE`”；**表已经存在时，它什么也不会做**。而在生产环境里，你显然不能把旧表删了重建（数据全没了）。

**Alembic** 就是 SQLAlchemy 官方提供的解决工具。一句话理解：**它是“数据库表结构的 Git”**。

- 你每次改模型后，Alembic 会帮你生成一份带版本号的 Python 迁移脚本（保存在 `alembic/versions/` 目录，提交进 Git）；
- 数据库里会自动多出一张只有 1 行的 **`alembic_version`** 表，专门记录“当前数据库已经执行到哪个版本了”；
- 上线时只需运行一条命令，Alembic 就把**还没执行过的新脚本**按顺序跑完；出了问题还能按版本回滚。

```mermaid
flowchart LR
    M["1. 修改 models.py<br/>（加表 / 加字段 / 改索引）"] --> R["2. 生成迁移脚本<br/>alembic revision --autogenerate"]
    R --> C["3. 打开脚本看一眼<br/>确认 upgrade / downgrade 没问题"]
    C --> U["4. 执行升级<br/>alembic upgrade head"]
    U -.->|"改错了想撤回"| D["回滚版本<br/>alembic downgrade -1"]
```

## 手把手跑通第一个迁移

下面用一个零配置的 SQLite 小项目 `alembic-demo/`，带你从零走完一遍完整流程。

### 第 1 步：准备目录和模型文件

新建文件夹 `alembic-demo/`，在里面建一个 `models.py`：

```python
# models.py
from sqlalchemy import String
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column


class Base(DeclarativeBase):
    pass


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(30))
```

### 第 2 步：安装并初始化 Alembic

在 `alembic-demo/` 目录下执行：

```bash
python -m pip install alembic
alembic init alembic
```

执行后，你的目录会变成这样：

```text
alembic-demo/
├── models.py                # 你自己的 SQLAlchemy 模型
├── alembic.ini              # Alembic 主配置文件
└── alembic/
    ├── env.py               # 迁移运行入口脚本（核心！）
    ├── script.py.mako       # 生成迁移文件用的模板（平时不用改）
    └── versions/            # 存放所有迁移脚本（必须提交 Git！）
```

每个文件/目录干什么，扫一眼就记住：

| 文件 / 目录 | 大白话作用 | 平时要不要改 |
| --- | --- | --- |
| `alembic.ini` | 配置文件，最重要的配置是数据库连接地址 `sqlalchemy.url` | 改一次 URL |
| `alembic/env.py` | 真正干活的入口：告诉 Alembic “你的模型 `Base` 在哪” | 改一次即可 |
| `alembic/script.py.mako` | 生成迁移脚本时的代码模板 | 一般不动 |
| `alembic/versions/` | 每次改表生成的 Python 迁移脚本都放这里 | 审查、提交 Git |

### 第 3 步：只改 2 处配置

新手第一次用 Alembic 卡住，99% 都是漏改了下面两处之一。

**改动 1：`alembic.ini`（告诉它连哪个数据库）**

找到 `sqlalchemy.url` 那一行，把默认占位值改成你的 SQLite 地址：

```ini
# 改前：
# sqlalchemy.url = driver://user:pass@localhost/dbname

# 改后：
sqlalchemy.url = sqlite:///./demo.db
```

**改动 2：`alembic/env.py`（告诉它你的模型长什么样）**

打开 `alembic/env.py`，找到 `target_metadata = None` 那一行，改成导入你的 `Base`（注意把 `alembic-demo/` 根目录加入 `sys.path` 避免找不到 `models` 模块）：

```python
# 改前：
target_metadata = None

# 改后：
import sys
from pathlib import Path

# 确保能 import 到项目根目录下的 models.py
sys.path.insert(0, str(Path(__file__).resolve().parents[1]))

from models import Base  # 确保所有定义表的模型都已被导入！

target_metadata = Base.metadata
```

> 为什么要特别写 `from models import Base`？因为 Alembic 的“自动检测”本质上是拿 **`Base.metadata` 里注册的表** 去和 **数据库里现有的表** 做对比。如果某个模型文件没被导入，Alembic 就当它不存在。

### 第 4 步：生成第一份迁移脚本

在 `alembic-demo/` 根目录（**与 `alembic.ini` 同级**）运行：

```bash
alembic revision --autogenerate -m "init users"
```

- `revision`：创建新迁移版本；
- `--autogenerate`：自动对比 `Base.metadata` 和数据库，帮你生成增删改表代码；
- `-m "init users"`：这次迁移的说明（类似 `git commit -m`）。

终端预期输出（开头的哈希 ID 每次生成不同）：

```text
INFO  [alembic.runtime.migration] Context impl SQLiteImpl.
INFO  [alembic.runtime.migration] Will assume non-transactional DDL.
INFO  [alembic.autogenerate.compare] Detected added table 'users'
Generating ...\alembic\versions\a1b2c3d4e5f6_init_users.py ...  done
```

打开 `alembic/versions/a1b2c3d4e5f6_init_users.py`，你会看到类似下面这份非常直白的 Python 代码：

```python
"""init users

Revision ID: a1b2c3d4e5f6
Revises:
Create Date: 2026-12-18 10:00:00.000000
"""
from typing import Sequence, Union

from alembic import op
import sqlalchemy as sa

# 当前版本的唯一编号
revision: str = "a1b2c3d4e5f6"
# 上一个版本的编号（第一版没有上一版，所以是 None）
down_revision: Union[str, Sequence[str], None] = None
branch_labels: Union[str, Sequence[str], None] = None
depends_on: Union[str, Sequence[str], None] = None


def upgrade() -> None:
    """升级数据库时执行"""
    op.create_table(
        "users",
        sa.Column("id", sa.Integer(), nullable=False),
        sa.Column("name", sa.String(length=30), nullable=False),
        sa.PrimaryKeyConstraint("id"),
    )


def downgrade() -> None:
    """回滚数据库时执行"""
    op.drop_table("users")
```

看懂这 4 个东西，迁移脚本你就入门了：

- `revision`：当前这份脚本的“身份证号”；
- `down_revision`：它前面的那个版本是谁（靠这个串成一条历史链）；
- `upgrade()`：往前升级时要做的 SQL 操作（`op.create_table` 就是建表）；
- `downgrade()`：往回撤退时要做的逆向操作（`op.drop_table` 就是删表）。

> 注意：执行 `revision` **只是生成了脚本文件**，此时数据库文件 `demo.db` 里**还没有表**！

### 第 5 步：真正执行升级

```bash
alembic upgrade head
```

`head` 的意思是“最新版本”。执行成功后，当前目录会生成 `demo.db`，里面有两张表：你定义的 **`users`**，以及 Alembic 自己维护的 **`alembic_version`**（里面只存了一行：`a1b2c3d4e5f6`）。

再用 `alembic current` 检查一下当前数据库版本：

```bash
alembic current
```

预期输出：

```text
INFO  [alembic.runtime.migration] Context impl SQLiteImpl.
INFO  [alembic.runtime.migration] Will assume non-transactional DDL.
a1b2c3d4e5f6 (head)
```

看到 **`(head)`**，就说明数据库已经是最新版本了！

## 本节小结

- `create_all()` 只会建不存在的表，不会修改已有表；Alembic 是“数据库表结构的 Git”；
- 初始化三件套：`alembic init alembic` → 改 `alembic.ini` 的 URL → 改 `env.py` 的 `target_metadata = Base.metadata`；
- 生成脚本用 `alembic revision --autogenerate -m "说明"`（不改库）；真正改库用 `alembic upgrade head`；
- 用 `alembic current` 查看数据库当前版本号；整个 `alembic/versions/` 目录都要提交到 Git。

下一节继续用这个 `alembic-demo` 演示：[6.2 日常迁移流程：加字段、改表与回滚](02-日常迁移流程与常用命令.md)。
