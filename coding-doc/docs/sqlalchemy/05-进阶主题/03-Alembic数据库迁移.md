# 5.3 Alembic 数据库迁移

`Base.metadata.create_all()` 只会建**还不存在的表**，没办法安全地给已有表加列、改类型或加索引。生产项目必须用 **Alembic** 做版本化数据库迁移。

```mermaid
flowchart LR
    M["修改 models.py"] --> R["alembic revision<br/>--autogenerate -m ..."]
    R --> C["人工审查<br/>alembic/versions/*.py"]
    C --> U["alembic upgrade head<br/>应用到数据库"]
    U -.->|"出问题回滚"| D["alembic downgrade -1"]
```

## 1. 安装与初始化

```bash
python -m pip install alembic
alembic init alembic
```

生成的目录结构：

```text
myproject/
├── alembic.ini          # 主配置（数据库连接 URL 等）
├── models.py            # SQLAlchemy 模型定义
└── alembic/
    ├── env.py           # 告诉 Alembic 你的 Base.metadata 在哪
    └── versions/        # 每次生成的迁移脚本（必须提交到 Git）
```

## 2. 只需改两处配置

**第 1 处：`alembic.ini`**，改数据库连接地址（生产环境也可在 `env.py` 里从环境变量覆盖）：

```ini
sqlalchemy.url = sqlite:///./demo.db
```

**第 2 处：`alembic/env.py`**，把 `target_metadata = None` 改成导入你的 `Base` 及模型模块：

```python
from models import Base  # 确保所有定义表的模型模块都被导入
target_metadata = Base.metadata
```

示例 `models.py`：

```python
from sqlalchemy import String
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column


class Base(DeclarativeBase):
    pass


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(30))
```

:::tip SQLite 修改列的特殊配置
SQLite 对 `ALTER TABLE` 支持很有限（例如不能直接删列或改约束）。如果你在开发阶段用 SQLite 跑迁移，记得在 `alembic/env.py` 的 `context.configure(...)` 里加上 **`render_as_batch=True`**，Alembic 会自动用“建新表 → 拷数据 → 换表名”安全完成变更。
:::

## 3. 日常三步工作流

```bash
alembic revision --autogenerate -m "create users"   # 1. 对比模型生成脚本
alembic upgrade head                                # 2. 升级到最新版本
alembic current                                     # 查看当前库所在版本
alembic history                                     # 查看迁移历史
alembic downgrade -1                                # 3. 回滚一个版本
```

执行示例输出（版本哈希 `2d1751097744` 每次生成不同）：

```text
--- revision ---
INFO  [alembic.autogenerate.compare.tables] Detected added table 'users'
Generating ...\alembic\versions\2d1751097744_create_users.py ...  done
--- upgrade ---
INFO  [alembic.runtime.migration] Running upgrade  -> 2d1751097744, create users
--- current ---
2d1751097744 (head)
--- downgrade ---
INFO  [alembic.runtime.migration] Running downgrade 2d1751097744 -> , create users
```

## 常见错误

| 报错 / 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `--autogenerate` 生成的脚本是空的（`pass`） | `env.py` 里 `target_metadata` 还是 `None`，或忘了导入模型模块 | 导入包含所有模型的模块并设 `target_metadata = Base.metadata` |
| 重命名列后执行 `upgrade`，旧列数据全丢了 | `--autogenerate` 往往把“改名”识别成“删旧列 + 建新列” | 每次生成后**必须打开 `versions/*.py` 人工审查**，改名手写 `op.alter_column` |
| SQLite 执行改列/删列报错 `NOT NULL / ALTER` | SQLite 限制原生 `ALTER TABLE` | 在 `env.py` 的 `context.configure(...)` 中加 `render_as_batch=True` |
| `Target database is not up to date` | 数据库版本落后于 `versions/` 最新脚本 | 先运行 `alembic upgrade head` 再生成新迁移 |

## 本节小结

- 启用 Alembic 后，生产环境移除 `Base.metadata.create_all(engine)`，避免两套建表方式打架。
- 固定习惯：**改模型 → `revision --autogenerate` → 人工审查 → `upgrade head`**。
- `alembic/versions/*.py` 是项目代码的一部分，务必提交到 Git。

## 练习

1. 给 `User` 新增 `email: Mapped[str | None] = mapped_column(String(100))`，写出生成并应用迁移的三条命令。

<details>
<summary>参考答案</summary>

```bash
alembic revision --autogenerate -m "add email"
alembic upgrade head
alembic current
```

</details>
