# 5.3 Alembic 数据库迁移

> 一句话：学会用 Alembic 安全地给已有数据库加表、改字段、升级和回滚版本（替代 `create_all`）。

`Base.metadata.create_all()` 只会创建**不存在的新表**，无法给已有表加列。生产项目必须用 Alembic 管理表结构演进。

## 知识点 1：安装与初始化

```bash
pip install alembic
alembic init alembic
```

生成的目录结构：

```text
myproject/
├── alembic.ini          # 配置文件（改数据库连接地址）
├── models.py            # 你的 SQLAlchemy 模型
└── alembic/
    ├── env.py           # 注册 Base.metadata
    └── versions/        # 存放自动生成的迁移脚本
```

## 知识点 2：只需改两处配置

1. `alembic.ini`：把 `sqlalchemy.url` 改成你的数据库连接串：

```ini
sqlalchemy.url = sqlite:///./demo.db
```

2. `alembic/env.py`：把 `target_metadata = None` 改成导入你的 `Base.metadata`：

```python
from models import Base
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

## 知识点 3：三步工作流（生成 → 升级 → 回滚）

```bash
alembic revision --autogenerate -m "create users"   # 1. 自动对比生成迁移脚本
alembic upgrade head                                # 2. 升级到最新版本
alembic current                                     # 查看当前版本
alembic downgrade -1                                # 3. 回滚一个版本
```

实测输出（版本号哈希 `2d1751097744` 每次生成不同）：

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

### 1. 自动生成的脚本是空的（没检测到表）

原因：`env.py` 忘了导入所有模型文件，或 `target_metadata` 还是 `None`。✅ 确保 `env.py` 导入了 `Base` 及包含子类的模块。

### 2. 不检查就盲目执行 `upgrade head`

`--autogenerate` 并非万能（例如**重命名列**常被识别成「删旧列 + 加新列」，会丢数据）。每次生成后**必须打开 `alembic/versions/*.py` 看一眼**再执行 `upgrade head`。

## 小结

- 启用 Alembic 后，生产环境应去掉 `Base.metadata.create_all(engine)`。
- 改完模型三步走：`revision --autogenerate` → **人工审查脚本** → `upgrade head`。
- 出问题用 `alembic downgrade -1` 回滚；迁移脚本要提交到 Git。

## 练习

1. 给 `User` 模型新增 `email: Mapped[str | None] = mapped_column(String(100))`，再执行一次 `alembic revision --autogenerate -m "add email"` 和 `alembic upgrade head`。

<details>
<summary>参考答案</summary>

```bash
alembic revision --autogenerate -m "add email"
alembic upgrade head
alembic current
```

</details>
