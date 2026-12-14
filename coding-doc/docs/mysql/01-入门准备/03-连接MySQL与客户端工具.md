# 1.3 连接 MySQL 与客户端工具

MySQL 服务启动后，客户端提交用户名和密码，服务器校验后建立会话，之后的语句都在该会话中执行。提交连接的程序叫**客户端（Client）**，分命令行客户端（安装自带的 `mysql` 命令）和图形化客户端（Workbench、Navicat、DBeaver 等）。

## 用命令行连接

```text
mysql -u root -p
```

回车后提示 `Enter password:`，输入安装时设置的 root 密码后回车。输入过程中屏幕上不显示任何字符（连星号也没有），这是正常行为。

完整形式：

```text
mysql -h 127.0.0.1 -P 3306 -u root -p
```

| 参数 | 含义 | 说明 |
| --- | --- | --- |
| `-h` | host，主机地址 | 连本机时为 `localhost` 或 `127.0.0.1`，可省略 |
| `-P` | Port，端口号 | 大写 P，默认 3306，未改过端口可省略 |
| `-u` | user，用户名 | 登录账号，目前只有 `root` |
| `-p` | password，密码 | 小写 p，回车后单独输入密码 |

`-h` 和 `-P` 有默认值，连本机时通常简写为 `mysql -u root -p`。`-p` 后可直接跟密码（如 `-p123456`，中间不能有空格），但密码会留在屏幕和历史记录中，不推荐。

## 连接成功的输出

```text
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 12
Server version: 8.0.36 MySQL Community Server - GPL

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql>
```

最后的 `mysql>` 提示符表示已进入 MySQL 会话，之后输入的内容都作为 SQL 语句执行。

## 退出连接

在 `mysql>` 下输入 `exit` 或 `quit` 并回车，看到 `Bye` 即断开。退出只结束会话，MySQL 服务仍在后台运行，数据不受影响。

## 第一批命令

### 查看 MySQL 版本

```sql
SELECT VERSION();
```

```text
+-----------+
| VERSION() |
+-----------+
| 8.0.36    |
+-----------+
1 row in set (0.00 sec)
```

### 查看当前时间

```sql
SELECT NOW();
```

```text
+---------------------+
| NOW()               |
+---------------------+
| 2026-07-26 15:30:08 |
+---------------------+
1 row in set (0.00 sec)
```

### 查看所有数据库

```sql
SHOW DATABASES;
```

```text
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
4 rows in set (0.01 sec)
```

`+---+` 围成的是查询结果，末尾 `4 rows in set (0.01 sec)` 表示共 4 行、耗时 0.01 秒。这 4 个是 MySQL 自带的**系统数据库**，存放 MySQL 自身运行所需的信息，不要改动；之后创建的数据库也会出现在这个列表中。

三条命令都正常返回，说明环境可用。

## SQL 书写规则

- **以分号 `;` 结尾**：分号表示语句结束。回车后没有反应、提示符变成 `->`，说明 MySQL 还在等语句结束，补一个 `;` 回车即可。
- **关键字大小写不敏感**：`SELECT NOW();`、`select now();` 效果相同。惯例是关键字大写、其他内容小写，如 `SELECT * FROM students;`。
- **可以换行书写**：一条长 SQL 可拆成多行，MySQL 遇到分号才执行。
- **字符串用单引号包裹**：如 `'张三'`。
- **写错时**：未回车可用退格键修改；已换行可输入 `\c` 取消当前语句。

## 图形化客户端

| 工具 | 特点 |
| --- | --- |
| MySQL Workbench | 官方出品、免费，含 SQL 编辑器、表设计器、数据建模；界面英文 |
| Navicat | 商业软件、收费（14 天试用），界面友好、操作简单 |
| DBeaver | 免费开源，支持 MySQL、PostgreSQL、Oracle 等多种数据库，社区版够用 |
| VS Code 插件 | MySQL Shell for VS Code、Database Client 等，可在编辑器内连库跑 SQL，轻量 |

建议「命令行 + 一个图形化工具」搭配：

- 学语法时用命令行，亲手敲语句才能记住语法，登录服务器时也只能用命令行。
- 浏览数据、核对结果时用图形化工具。
- 免费选 DBeaver 或 Workbench，已购买 Navicat 也可用。

图形化工具的连接配置与命令行参数一一对应：主机（localhost）、端口（3306）、用户名（root）、密码。

## 注意事项

- `Enter password:` 后输入不显示字符是正常现象。
- 提示符变成 `->` 不是报错，是语句未结束，补分号或输入 `\c` 取消。
- `-P` 是端口，`-p` 是密码，参数区分大小写。
- 报错 `Access denied for user 'root'@'localhost'` 是密码错误，重连重输；反复失败可重置密码（见 1.2）。
- 报错 `Can't connect to MySQL server` 是服务未启动，Windows 下执行 `net start mysql80`。
- 不要修改 `mysql`、`sys` 等系统数据库。

## 本章小结

- 连接命令 `mysql -h 主机 -P 端口 -u 用户名 -p`，连本机可简写为 `mysql -u root -p`。
- 成功后出现 `mysql>` 提示符，`exit` 或 `quit` 退出。
- 体验命令：`SELECT VERSION();`、`SELECT NOW();`、`SHOW DATABASES;`。
- SQL 规则：分号结尾、关键字大小写不敏感（惯例大写）、可换行。
- 工具：Workbench（官方免费）、Navicat（收费）、DBeaver（免费开源）、VS Code 插件。
