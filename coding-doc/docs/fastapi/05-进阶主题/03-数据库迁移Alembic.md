# 5.3 数据库迁移（Alembic）

Alembic 是 SQLAlchemy 官方的迁移工具：把每次表结构变更记录成带版本号的脚本，按顺序应用到数据库，也能回滚。它替代 `create_all` 管理表结构。

## 1. 为什么需要迁移工具

`create_all` 只建新表，不改旧表。上线后 `users` 表已有真实数据，要加一个 `phone` 字段就不能删库重建，只能执行 `ALTER TABLE users ADD COLUMN phone ...`，而且：

- 开发、测试、生产三套环境都要执行，不能漏。
- 团队其他人拉代码后，本地库也要同步。
- 改错了要能回滚。

迁移工具把每次变更记成版本化脚本，逐个应用到数据库，以上三点都由版本链保证。

## 2. 安装与初始化

```bash
pip install alembic

# 在项目根目录执行
alembic init alembic
```

生成：

```text
项目根目录/
├── alembic.ini          # 配置文件
└── alembic/
    ├── env.py           # 迁移运行环境（要改）
    └── versions/        # 迁移脚本存放处
```

## 3. 配置（两处修改）

### ① alembic.ini：数据库地址

把 `sqlalchemy.url` 一行改成自己的数据库：

```ini
sqlalchemy.url = sqlite:///./blog.db
```

### ② alembic/env.py：注册模型

把 `target_metadata = None` 改为：

```python
from app.database import Base
from app import models  # noqa: F401  导入以注册所有模型

target_metadata = Base.metadata
```

Alembic 靠 `target_metadata` 对比「模型定义」与「数据库现状」的差异。

## 4. 三步工作流

每次改动 `models.py` 后执行：

```bash
# 1. 自动生成迁移脚本（对比模型与数据库的差异）
alembic revision --autogenerate -m "add phone to users"

# 2. 打开 alembic/versions/ 下新生成的文件，人工检查

# 3. 执行迁移，应用到数据库
alembic upgrade head
```

### 实际演练

给 `User` 模型加一个字段：

```python
# app/models.py 的 User 类中添加
phone: Mapped[str | None] = mapped_column(String(20))
```

执行第 1 步后在 `versions/` 下生成类似 `a1b2c3d4e5f6_add_phone_to_users.py` 的文件：

```python
def upgrade() -> None:
    op.add_column("users", sa.Column("phone", sa.String(length=20), nullable=True))

def downgrade() -> None:
    op.drop_column("users", "phone")
```

- `upgrade()`：本次变更做什么。
- `downgrade()`：如何撤销本次变更。

执行第 3 步，终端输出：

```text
$ alembic upgrade head
INFO  [alembic.runtime.migration] Context impl SQLiteImpl.
INFO  [alembic.runtime.migration] Will assume non-transactional DDL.
INFO  [alembic.runtime.migration] Running upgrade  -> a1b2c3d4e5f6, add phone to users
```

最后一行的 `-> a1b2c3d4e5f6` 表示从「空基线」升到该版本，`a1b2c3d4e5f6` 是 `versions/` 下脚本文件名的前缀。

用 `alembic current` 复查数据库当前版本：

```text
$ alembic current
INFO  [alembic.runtime.migration] Context impl SQLiteImpl.
INFO  [alembic.runtime.migration] Will assume non-transactional DDL.
a1b2c3d4e5f6 (head)
```

`(head)` 表示已应用到版本链最顶端。用 DB Browser 打开 `blog.db` 可确认 `users` 表多了 `phone` 列，已有数据不受影响。

### 为什么必须人工检查脚本

autogenerate 不是万能的：改列名会被识别成「删列 + 加列」，导致数据丢失；部分约束变化检测不到。生成的脚本必须过目，必要时手改。

## 5. 常用命令

```bash
alembic upgrade head        # 升级到最新版本
alembic upgrade +1          # 只升一个版本
alembic downgrade -1        # 回退一个版本
alembic current             # 查看数据库当前版本
alembic history             # 查看所有迁移历史
```

Alembic 在数据库里建一张 `alembic_version` 表记录当前版本号，据此判断哪些脚本已经执行过。

## 6. 与项目集成

启用 Alembic 后，建表也交给它管理（首次迁移会生成所有建表语句），移除应用里的 `create_all`：

```python
# app/main.py 的 lifespan 中，删掉或注释这一行：
# Base.metadata.create_all(engine)
```

新环境部署流程：

```bash
pip install -r requirements.txt
alembic upgrade head        # 从零建出全部表 + 应用历史所有变更
fastapi run app/main.py
```

已有 `create_all` 建的库接入 Alembic：最简单是删掉 `blog.db`，执行 `alembic revision --autogenerate -m "init"` 生成首个迁移，再 `alembic upgrade head`。已有生产数据的库需用 `alembic stamp head` 标记基线，属于进阶操作。

## 7. 团队协作

- 迁移脚本（`versions/` 目录）必须提交到 git，它是表结构的变更历史。
- 拉取同事代码后先执行 `alembic upgrade head` 同步本地库。
- 两人同时生成迁移可能产生分叉，Alembic 报「Multiple heads」，用 `alembic merge heads` 合并。

## 本章小结

- `create_all` 不能改表；生产项目用 Alembic 管理表结构变更。
- 三步工作流：`revision --autogenerate` 生成 → 人工检查脚本 → `upgrade head` 应用。
- 迁移脚本提交 git；`downgrade` 提供回滚能力。
- 接入 Alembic 后移除 `create_all`。