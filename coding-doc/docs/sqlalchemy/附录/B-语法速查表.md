# 附录 B：SQLAlchemy 2.0 语法速查表

连接、模型、CRUD、表关系、事务、Alembic 与 FastAPI 集成高频写法一页速查。

## 连接与会话

```python
engine = create_engine("sqlite:///./app.db", echo=True)
Base.metadata.create_all(engine)

SessionLocal = sessionmaker(bind=engine, expire_on_commit=False)
with SessionLocal() as s:
    ...

# 事务自动提交/回滚（查询和写操作都放在块内）
with Session(engine) as s:
    with s.begin():
        ...
```

## 模型定义

```python
class Base(DeclarativeBase):
    pass


class User(Base):
    __tablename__ = "users"
    __table_args__ = (UniqueConstraint("shop", "sku", name="uq_shop_sku"),)

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(30), index=True)
    email: Mapped[str | None] = mapped_column(String(100), unique=True)
    price: Mapped[Decimal] = mapped_column(Numeric(10, 2), default=Decimal("0.00"))
    created_at: Mapped[datetime] = mapped_column(DateTime, server_default=func.now())
```

## 增删改查（2.0 写法）

```python
# 增
s.add(u)
s.add_all([u1, u2])
s.flush()                                                # 发 SQL 拿自增 ID
s.execute(insert(User), [{"name": "A"}, {"name": "B"}])  # Core 批量

# 查
s.get(User, 1)                                           # 按主键
s.scalars(select(User)).all()                            # 实体对象列表
s.scalars(select(User).where(User.name == "A")).one_or_none()
s.execute(select(User.name, User.age)).all()             # 指定列 / 聚合
s.scalar(select(func.count()).select_from(User))         # 总数

# 过滤 / 排序 / 分页
stmt = select(User).where(User.age >= 18, User.email.is_not(None))
stmt = stmt.where(or_(User.name == "A", User.name.in_(["B", "C"])))
stmt = stmt.order_by(desc(User.id)).offset((page - 1) * size).limit(size)

# 改 / 删
u.name = "新名字"
s.delete(u)
s.execute(update(User).where(User.age < 18).values(age=User.age + 1))
s.execute(delete(User).where(User.name == "A"))
s.commit()
```

## 表关系与预加载

```python
# 一对多：外键在多方
posts: Mapped[list["Post"]] = relationship(
    back_populates="author",
    cascade="all, delete-orphan",
)
author_id: Mapped[int] = mapped_column(ForeignKey("authors.id"))

# 预加载防 N+1
select(Author).options(selectinload(Author.posts))  # 一对多 / 多对多 / 异步首选
select(Post).options(joinedload(Post.author))       # 多对一 / 一对一（集合需 .unique()）
```

## Alembic 常用命令

```bash
alembic init alembic
alembic revision --autogenerate -m "描述"
alembic upgrade head
alembic current
alembic history
alembic downgrade -1
```

## 连接 URL 速查

| 数据库 | URL |
| --- | --- |
| SQLite 内存 | `sqlite:///:memory:` |
| SQLite 文件 | `sqlite:///./app.db` |
| MySQL | `mysql+pymysql://user:pwd@127.0.0.1:3306/db?charset=utf8mb4` |
| PostgreSQL | `postgresql+psycopg://user:pwd@127.0.0.1:5432/db` |
| 异步 SQLite | `sqlite+aiosqlite:///./app.db` |
