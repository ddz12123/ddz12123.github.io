# 5.3 Alembic 数据库迁移

`Base.metadata.create_all()` 不支持表结构演进（`ALTER TABLE`）。Alembic 是 SQLAlchemy 官方维护的数据库版本迁移工具，通过维护 `alembic_version` 表记录当前数据库所处的迁移修订号（revision）。

```mermaid
flowchart LR
    M["修改 SQLAlchemy 模型"] --> R["alembic revision<br/>--autogenerate -m ..."]
    R --> C["人工审查 versions/*.py<br/>upgrade() / downgrade()"]
    C --> U["alembic upgrade head"]
    U -.->|"回滚"| D["alembic downgrade -1"]
```

## 1. 安装与目录结构

```bash
python -m pip install alembic
alembic init alembic
```

（异步项目可使用 `alembic init -t async alembic` 生成异步 `env.py` 模板。）

```text
myproject/
├── alembic.ini          # 配置项（script_location、sqlalchemy.url、logging）
├── models.py            # SQLAlchemy 模型定义
└── alembic/
    ├── env.py           # 运行迁移的入口（offline / online 模式）
    ├── script.py.mako   # 生成迁移文件的 Jinja/Mako 模板
    └── versions/        # 修订脚本目录（必须纳入 Git 版本控制）
```

## 2. `alembic.ini` 与 `env.py` 关键配置

### 数据库 URL（避免硬编码密码）

开发环境可在 `alembic.ini` 中配置：

```ini
sqlalchemy.url = sqlite:///./demo.db
```

生产环境推荐在 `alembic/env.py` 中从环境变量动态覆盖：

```python
import os
from alembic import context

config = context.config
if db_url := os.getenv("DATABASE_URL"):
    config.set_main_option("sqlalchemy.url", db_url)
```

> 若 `DATABASE_URL` 包含 `%` 字符（如 URL 编码后的密码），`config.set_main_option` 会将其按 ConfigParser 插值解析报错，需写 `db_url.replace("%", "%%")` 或在 `run_migrations_online()` 中直接用 `create_engine(db_url)`。

### 注册 `target_metadata` 与比较选项

在 `alembic/env.py` 中导入 `Base` 及**全部定义模型的子模块**：

```python
from models import Base  # 确保所有模型类均已导入注册至 Base.metadata
target_metadata = Base.metadata
```

`run_migrations_offline()`（只生成 SQL 文本不连库）与 `run_migrations_online()`（直接连库执行）两处 `context.configure(...)` 常用参数：

| 参数 | 作用 |
| --- | --- |
| `compare_type=True` | 自动检测列类型与长度变更（如 `String(30)` → `String(64)`）；Alembic 1.12+ 默认为 `True` |
| `compare_server_default=True` | 检测 `server_default` 变更 |
| `render_as_batch=True` | **SQLite 必备**：以“建新表 → 拷贝数据 → 删旧表 → 重命名”批处理方式绕过 SQLite `ALTER TABLE` 限制 |
| `include_object=...` | 过滤无需 Alembic 管理的外部表或视图 |

> 配合 2.2 节在 `Base.metadata` 上定义的 `naming_convention`，可确保约束/索引在 `autogenerate` 时生成确定名称，防止 `downgrade()` 删除匿名约束失败。

## 3. 迁移脚本结构与核心命令

```bash
alembic revision --autogenerate -m "create users"   # 对比 Base.metadata 与当前 DB 生成脚本
alembic upgrade head                                # 升级至最新修订
alembic upgrade +1                                  # 向前升级 1 个版本
alembic downgrade -1                                # 回滚 1 个版本
alembic downgrade base                              # 回滚全部迁移
alembic current                                     # 输出 DB 当前版本（alembic_version 表）
alembic history --verbose                           # 查看完整修订 DAG
alembic upgrade head --sql                          # 离线模式：仅打印 DDL SQL，供 DBA 审核
alembic stamp head                                  # 不执行 SQL，仅将 DB 版本号标记为 head（存量库接管用）
```

生成的 `alembic/versions/<rev>_create_users.py` 关键字段：

- `revision`：当前版本哈希；
- `down_revision`：父版本哈希（首版为 `None`）；
- `upgrade()` / `downgrade()`：正向/逆向 `op.*` 操作（如 `op.create_table`、`op.add_column`、`op.create_index`）。

### 生产中 `--autogenerate` 的识别盲区（必须人工审查）

1. **列重命名**：通常被识别为 `op.drop_column(old)` + `op.add_column(new)`，直接执行会**丢失整列数据**；须手工改为 `op.alter_column("users", "old_name", new_column_name="new_name", existing_type=...)`。
2. **表重命名**：同样可能被识别为删表 + 建表；须改为 `op.rename_table("old", "new")`。
3. **新增 `NOT NULL` 列到非空大表**：直接 `add_column(..., nullable=False)` 会报错。标准**三步零停机迁移**：
   - 修订 1：以 `nullable=True` 添加列；
   - 数据回填：分批回填历史行默认值（或迁移脚本/后台任务执行）；
   - 修订 2：`op.alter_column(..., nullable=False)` 收紧约束。
4. **枚举类型（PostgreSQL）**：不会自动检测新增/删除 Enum 成员，需手写 `op.execute("ALTER TYPE ... ADD VALUE ...")`。
5. **多分支合并冲突**：多人同时基于同一 `down_revision` 创建迁移会出现双 `head`（`Multiple head revisions are present`），执行 `alembic merge heads -m "merge"` 生成合并节点后再 `upgrade head`。

## 4. 与 `create_all()` 的互斥关系

启用 Alembic 后，生产应用启动代码（如 FastAPI `lifespan`）应**移除 `Base.metadata.create_all(engine)`**。两者混用会导致 Alembic 对比 `Base.metadata` 与数据库时跳过本应记录在迁移历史中的表，引发版本漂移。

## 常见错误

| 报错 / 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `--autogenerate` 生成空的 `upgrade(): pass` | `target_metadata = None` 或模型未导入 | 在 `env.py` 中导入全部模型模块并设置 `target_metadata = Base.metadata` |
| `Target database is not up to date` | 数据库 `alembic_version` 落后于 `versions/` 最新节点 | 先执行 `alembic upgrade head` 再生成新迁移 |
| `Multiple head revisions are present` | 团队分支各自生成了同父节点迁移 | 运行 `alembic merge heads -m "merge"` |
| SQLite 执行 `drop_column` / 改约束失败 | SQLite 原生 `ALTER TABLE` 受限 | 在 `context.configure` 开启 `render_as_batch=True` |
| `ConfigParser` 报 `invalid interpolation syntax` | `DATABASE_URL` 含未转义的 `%` | 替换 `%` 为 `%%` 或在 `env.py` 直接传入 `engine` |

## 本节小结

- 标准流程：配置 `naming_convention` 与 `env.py` `target_metadata` → `revision --autogenerate` → **人工审查并修正重命名/NOT NULL** → `upgrade head`。
- SQLite 迁移开启 `render_as_batch=True`；上线审核可用 `--sql`；多分支冲突用 `alembic merge heads`。
- 启用 Alembic 后生产移除 `create_all()`，所有 `versions/*.py` 纳入 Git。
