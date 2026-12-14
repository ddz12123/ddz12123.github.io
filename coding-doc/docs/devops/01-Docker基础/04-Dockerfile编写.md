# 04 Dockerfile 编写

Dockerfile 是构建镜像的文本文件：按顺序写构建步骤，Docker 顺序执行，产出镜像。

## 1. Dockerfile 是什么

文件名固定为 `Dockerfile`，无后缀。最小示例：把 Python 脚本打包成镜像。

```dockerfile
# 基础镜像：在官方 Python 镜像的基础上构建
FROM python:3.12-slim

# 设置工作目录（后续命令都在这个目录下执行）
WORKDIR /app

# 把当前目录的 app.py 复制到镜像的 /app/ 下
COPY app.py .

# 容器启动时执行的命令
CMD ["python", "app.py"]
```

配套的 `app.py`：

```python
print("Hello from my first image!")
```

构建并运行：

```bash
# -t 给镜像起名字，最后的 . 表示构建上下文是当前目录
docker build -t my-app:1.0 .

docker run --rm my-app:1.0
# 输出：Hello from my first image!
```

## 2. 常用指令详解

| 指令 | 作用 | 示例 |
|------|------|------|
| `FROM` | 指定基础镜像，必须是第一条指令 | `FROM python:3.12-slim` |
| `WORKDIR` | 设置工作目录，不存在会自动创建 | `WORKDIR /app` |
| `COPY` | 把文件从构建上下文复制进镜像 | `COPY . .` |
| `RUN` | 构建时执行命令（装依赖、编译等） | `RUN pip install -r requirements.txt` |
| `ENV` | 设置环境变量 | `ENV TZ=Asia/Shanghai` |
| `EXPOSE` | 声明容器监听的端口（仅文档作用） | `EXPOSE 8000` |
| `CMD` | 容器启动时的默认命令，只能有一条 | `CMD ["uvicorn", "main:app"]` |
| `ENTRYPOINT` | 也是启动命令，与 CMD 配合使用 | `ENTRYPOINT ["python"]` |
| `ARG` | 构建时变量（只在构建阶段有效） | `ARG VERSION=1.0` |

区别：

- **RUN vs CMD**：`RUN` 在**构建镜像时**执行，`CMD` 在**容器启动时**执行。
- **COPY vs ADD**：`ADD` 额外支持解压 tar 包和下载 URL，日常用 COPY。
- **CMD** 推荐 JSON 数组形式（exec 格式），如 `CMD ["python", "app.py"]`。

## 3. 一个真实的例子：打包 FastAPI 应用

项目结构：

```text
myapi/
├── main.py
├── requirements.txt
└── Dockerfile
```

`requirements.txt`：

```text
fastapi==0.110.0
uvicorn[standard]==0.29.0
```

`main.py`：

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"message": "Hello Docker"}
```

`Dockerfile`：

```dockerfile
FROM python:3.12-slim

WORKDIR /app

# 先只复制依赖清单并安装 —— 利用构建缓存（见第 4 节）
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 再复制项目代码
COPY . .

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

> 容器里的服务必须监听 `0.0.0.0` 而不是 `127.0.0.1`，否则容器外访问不到。

构建运行：

```bash
docker build -t myapi:1.0 .
docker run -d --name myapi -p 8000:8000 myapi:1.0
# 浏览器访问 http://localhost:8000
```

## 4. 构建缓存：为什么先 COPY requirements.txt

Dockerfile 每条指令生成一层并缓存。某层输入不变时直接用缓存；某层变了，其后所有层重新执行。

把「复制依赖清单 + 安装依赖」放在「复制代码」前面：只改代码重新构建时依赖层命中缓存；先 `COPY . .` 再装依赖则每次改代码都要重装依赖。

第一次构建（所有层执行，`pip install` 层耗时约 32 秒）：

```text
$ docker build -t myapi:1.0 .
[+] Building 58.3s (11/11) FINISHED
 => [internal] load build definition (Dockerfile)
 => [1/5] FROM docker.io/library/python:3.12-slim
 => [2/5] WORKDIR /app
 => [3/5] COPY requirements.txt .
 => [4/5] RUN pip install --no-cache-dir -r requirements.txt   32.1s
 => [5/5] COPY . .
 => exporting to image
 => => naming to docker.io/library/myapi:1.0
```

只改一行 `main.py` 后再构建，依赖层命中缓存：

```text
$ docker build -t myapi:1.0 .
[+] Building 2.4s (11/11) FINISHED
 => [internal] load build definition (Dockerfile)
 => [1/5] FROM docker.io/library/python:3.12-slim
 => [2/5] WORKDIR /app
 => [3/5] COPY requirements.txt .
 => CACHED [4/5] RUN pip install --no-cache-dir -r requirements.txt
 => [5/5] COPY . .
 => exporting to image
 => => naming to docker.io/library/myapi:1.0
```

改 `requirements.txt` 任一字符时该层缓存失效，其后所有层（包括 `COPY . .`）重跑。

## 5. .dockerignore：别把垃圾打进镜像

`docker build` 会把构建上下文（最后那个目录）发送给 Docker 引擎。在项目根目录创建 `.dockerignore` 排除不需要的内容：

```text
.git
.venv
__pycache__
*.pyc
node_modules
.env
*.log
```

作用：构建更快、镜像更小，避免把 `.env` 等敏感文件打进镜像。

## 6. 多阶段构建：让镜像瘦下来

编译型语言（Go、前端项目等）构建需要工具链，运行时不需要。**多阶段构建**用一个镜像编译，把产物拷贝到干净的小镜像运行。

以 Go 项目为例：

```dockerfile
# ---- 第一阶段：编译 ----
FROM golang:1.22 AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o server .

# ---- 第二阶段：运行 ----
FROM alpine:3.19
WORKDIR /app
# 只把编译产物从上一阶段拷过来
COPY --from=builder /src/server .
EXPOSE 8080
CMD ["./server"]
```

直接用 `golang:1.22` 镜像运行，体积约 1GB+；多阶段构建后最终镜像约 20MB。

前端项目：Node 镜像里 `npm run build`，产物拷进 Nginx 镜像。

## 7. 镜像标签管理

```bash
# 构建时打多个标签
docker build -t myapi:1.2.0 -t myapi:latest .

# 给已有镜像追加标签（推送到私有仓库前常用）
docker tag myapi:1.2.0 registry.example.com/team/myapi:1.2.0

# 推送到仓库
docker push registry.example.com/team/myapi:1.2.0
```

推送按层进行，已有层显示 `Layer already exists`：

```text
The push refers to repository [registry.example.com/team/myapi]
d4f1a2b3c4d5: Pushed
e5a6b7c8d9e0: Pushed
f0a1b2c3d4e5: Layer already exists
a1b2c3d4e5f6: Layer already exists
1.2.0: digest: sha256:8b3f1c2d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1 size: 1163
```

最后的 `digest` 是镜像内容指纹，拉取时与此一致表示拿到同一镜像。

## 小结

- Dockerfile 描述构建步骤：`FROM` 打底 → `COPY`/`RUN` 装依赖放代码 → `CMD` 定启动命令。
- **先复制依赖清单装依赖，再复制代码**，利用构建缓存。
- 服务监听 `0.0.0.0`，否则容器外访问不到。
- 用 `.dockerignore` 排除无关文件，用**多阶段构建**减小镜像体积。
