# 1.2 安装 MySQL

MySQL 8.x 在 Windows 用官方 Installer、macOS 用 Homebrew、Linux 用系统包管理器安装。安装后需确认版本号与服务状态。不同小版本界面略有差异，流程一致。

## 三个基本概念

- **root 用户**：MySQL 超级管理员账号，拥有最高权限。安装时设置密码，之后每次登录都要用。
- **服务（Service）**：MySQL 以后台服务运行，可设为开机自启。
- **端口（Port）**：程序的通信编号，MySQL 默认 **3306**。

## Windows：官方 Installer 安装

### 1. 下载安装包

1. 打开 <https://dev.mysql.com/downloads/>。
2. 点击 **MySQL Installer for Windows**（或 Community Downloads 中的 Installer）。
3. 选择离线完整版，如 `mysql-installer-community-8.x.x.msi`（约 400+ MB），避免安装中再联网下载。
4. 页面提示登录 Oracle 账号时不用登录，点下方 **"No thanks, just start my download"** 直接下载。

### 2. 运行安装向导

1. **Choosing a Setup Type**：新手选 **Server only**；需要图形化工具 Workbench 的选 **Default**。
2. 点 **Execute** 安装，进度条完成后点 **Next** 进入配置。

### 3. 配置服务器

1. **Type and Networking**：Config Type 选 `Development Computer`；端口保持 **3306**，勾选 "Open Windows Firewall ports"。
2. **Authentication Method**：保持默认 **Use Strong Password Encryption**。
3. **Accounts and Roles**：在 "MySQL Root Password" 处输入并确认 root 密码。学习环境可用 `123456`，但必须记住。
4. **Windows Service**：勾选 "Configure MySQL Server as a Windows Service"，服务名默认 `MySQL80`，再勾选 "Start the MySQL Server at System Startup"。
5. 一路 **Next → Execute → Finish**，所有步骤显示绿勾即完成。

### 4. 配置 PATH 环境变量

未配置 PATH 时命令行会提示「不是内部或外部命令」，因为系统找不到 mysql.exe。

1. 找到 bin 目录，默认 `C:\Program Files\MySQL\MySQL Server 8.0\bin`。
2. 按 `Win` 搜索「编辑系统环境变量」，点「环境变量」。
3. 在「系统变量」中找到 **Path**，双击打开。
4. 点「新建」，粘贴 bin 目录路径，逐级确定保存。
5. **重新打开**命令行窗口，执行 `mysql --version` 验证。

## macOS：Homebrew 安装

若未安装 Homebrew，先按 <https://brew.sh> 的提示安装，然后在终端执行：

```bash
# 安装 MySQL
brew install mysql

# 启动 MySQL 服务并设为开机自启
brew services start mysql
```

Homebrew 安装的 MySQL 初始 root 密码为空，执行安全初始化脚本设置密码：

```bash
mysql_secure_installation
```

按提示设置 root 密码，其余问题选 Yes 即可。

## Linux 安装

```bash
# Debian / Ubuntu
sudo apt install mysql-server

# CentOS / RedHat
sudo yum install mysql-server

# 启动服务
sudo systemctl start mysqld
```

初始密码的获取方式因发行版而异，例如 CentOS 会把随机初始密码写入 `/var/log/mysqld.log`。

## 验证安装

```text
mysql --version
```

输出示例（有版本号说明安装成功且 PATH 正确）：

```text
mysql  Ver 8.0.36 for Win64 on x86_64 (MySQL Community Server - GPL)
```

再确认服务状态：

- **Windows**：`Win + R` 输入 `services.msc`，找到 `MySQL80`，状态应为「正在运行」。
- **macOS**：执行 `brew services list`，mysql 一项应为 `started`。

两项都通过即安装成功。

## 常见问题

### 端口 3306 被占用

现象：配置阶段提示端口冲突，或服务启动失败。多半是装过别的 MySQL 或有程序占用了 3306。

排查（Windows）：

```text
netstat -ano | findstr 3306
```

最后一列是占用端口的进程号（PID），在任务管理器「详细信息」中按 PID 找到对应程序。

解决：卸载或关闭旧 MySQL / 占用程序；或在配置时把端口改成 3307。改过端口后连接时要显式指定端口（`-P` 参数）。

### 忘记 root 密码

思路是跳过权限验证登录、改密码、恢复原启动方式。以 Windows 为例：

1. 以管理员身份打开命令行，停止服务：`net stop mysql80`。
2. 跳过权限验证启动：`mysqld --console --skip-grant-tables --shared-memory`。
3. **另开**一个命令行，`mysql -u root` 免密登录。
4. 执行修改密码的 SQL：

```sql
FLUSH PRIVILEGES;
ALTER USER 'root'@'localhost' IDENTIFIED BY '新密码';
```

5. 关闭第 2 步的窗口，`net start mysql80` 正常重启，用新密码登录。

关键参数是 `skip-grant-tables`。

### 服务启动失败

- **服务名不对**：Windows 默认服务名是 `MySQL80`，`net start mysql` 会提示服务名无效，应使用 `net start mysql80`。
- **权限不足**：启动、停止服务需以管理员身份运行命令行。
- **数据目录残留**：之前装过 MySQL 且未卸载干净时，旧数据目录（Windows 默认 `C:\ProgramData\MySQL`，隐藏文件夹）可能导致新版本无法启动；彻底卸载时需一并删除。
- **看错误日志**：数据目录下的 `.err` 文件记录启动失败的具体原因。

### 提示「不是内部或外部命令」

PATH 未配置，或配置后没有重开命令行窗口。按本节 PATH 部分重新检查。

## 注意事项

- 安装时设置的 root 密码要立即记录。
- 环境变量只对新打开的命令行窗口生效。
- 一台机器装一个 MySQL 即可，多版本容易端口冲突、服务混乱。
- `123456` 只适合本机学习，真实项目使用强密码。

## 本章小结

- Windows：下载 Installer → Server only → 端口 3306 → 设置 root 密码 → 注册为服务 → 配置 PATH。
- macOS：`brew install mysql` + `brew services start mysql`。
- Linux：`apt install mysql-server` 或 `yum install mysql-server`。
- 验证：`mysql --version` 有版本输出，且服务正在运行。
- 常见问题：3306 冲突、忘记 root 密码（`skip-grant-tables` 重置）、服务启动失败（查服务名、权限、日志）。
