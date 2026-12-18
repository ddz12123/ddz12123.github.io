# 11.1 并发、并行与 GIL

> 本章示例涉及线程、进程、异步事件循环与时间等待，请复制到本地 `.py` 文件运行（建议 Python 3.11+）。

假设你要请求 10 个外部接口，每个接口等响应要 1 秒：串行跑完得 **10 秒**，而 CPU 99% 的时间其实都在干等网络回包。并发编程的目标很简单：**别傻等，把等待时间利用起来（或把多核 CPU 用起来）。**

这一节先不急着敲代码，花 5 分钟彻底理清**并发 vs 并行、I/O 密集 vs CPU 密集、GIL** 这三个核心概念——以后选错方案的坑 90% 都源于这里。

## 同步串行 vs 并发 vs 并行

```mermaid
flowchart LR
    subgraph Sync["同步串行（1 核，排队做完）"]
        S1["任务 A（全做完）"] --> S2["任务 B（全做完）"]
    end
    subgraph Conc["并发 Concurrency（1 核，交替推进）"]
        C1["A 执行"] --> C2["B 执行（A 等 I/O）"] --> C3["A 恢复"]
    end
    subgraph Par["并行 Parallelism（多核，同时执行）"]
        P1["CPU 核 1：任务 A"]
        P2["CPU 核 2：任务 B"]
    end
```

- **并发（Concurrency）**：同一时间**段**内同时处理多个任务（例如一个厨师边炖汤边切菜，靠交替推进省掉干等时间）；
- **并行（Parallelism）**：同一时**刻**真正在多个 CPU 核上同时计算（两个厨师同时炒两盘菜）。

## 先分清任务类型：I/O 密集 vs CPU 密集

| 任务类型 | 瓶颈在哪 | 典型场景 | 正确提速方向 |
| --- | --- | --- | --- |
| **I/O 密集型** | 等待网络、数据库、磁盘响应 | 爬虫、调用 HTTP API、Web 服务、批量读写文件 | 异步协程 `asyncio` 或多线程 `threading` |
| **CPU 密集型** | CPU 一直满负荷算不停 | 纯 Python 数学运算、加解密、压缩、图像像素处理 | 多进程 `multiprocessing` 或 C/Rust 扩展 |

## 什么是 GIL（全局解释器锁）？

官方标准解释器 **CPython** 里有一把大名鼎鼎的锁叫 **GIL（Global Interpreter Lock，全局解释器锁）**。它规定：**同一个 Python 进程里，同一时刻只能有一个线程执行 Python 字节码。**

新手最关心的 3 个问题：

1. **为什么要有 GIL？**
   CPython 早期依赖引用计数做内存管理。加一把全局锁，既让单线程性能足够快、实现简单，也让 C 扩展生态更容易保证内存安全。
2. **那多线程岂不是废了？**
   **没有！** 线程只要进入**等待 I/O**（网络、磁盘、`time.sleep`）或执行会主动释放 GIL 的 C 扩展（如 NumPy、Pandas 底层运算）时，**会立刻把 GIL 释放给其他线程**。所以 I/O 密集型任务用多线程依然能大幅提速。
3. **纯 Python 的 CPU 密集任务呢？**
   因为线程抢着拿同一把 GIL，多线程不仅无法利用多核并行，反而多出线程切换开销，有时比单线程还慢——这种场景必须上**多进程**（每个进程有自己独立的 Python 解释器和 GIL）。

> **前沿说明**：Python 3.13 / 3.14 已提供实验性的**自由线程构建（free-threaded，`python3.13t` / `3.14t`，PEP 703）**，允许关闭 GIL 让多线程真正跑满多核。但在默认标准发行版与多数日常生产环境中，理解并遵循 GIL 的选型规则依然是必修课。

## Python 三大并发模型全景对比

| 模型 | 所在标准库 | 并发单元 | 内存开销 | 能不能绕过 GIL 利用多核 | 最佳适用场景 |
| --- | --- | --- | --- | --- | --- |
| **多进程** | `multiprocessing` / `ProcessPoolExecutor` | 操作系统进程 | 高（独立内存空间） | **可以** | CPU 密集型计算 |
| **多线程** | `threading` / `ThreadPoolExecutor` | 操作系统线程 | 中（约数 MB/线程） | 否（仅释放 I/O 时并发） | 中小并发 I/O、调用同步阻塞库 |
| **异步协程** | `asyncio` | 协程（Coroutine） | 极低（约数 KB/协程） | 否（单线程协作调度） | **高并发 I/O**（数千上万连接） |

## 一张图搞定选型

```mermaid
flowchart TD
    Q1{"任务主要卡在等 I/O，<br/>还是卡在 CPU 计算？"}
    Q1 -->|CPU 密集| MP["multiprocessing /<br/>ProcessPoolExecutor"]
    Q1 -->|I/O 密集| Q2{"并发量很大，且依赖库<br/>支持 async/await 吗？"}
    Q2 -->|是| AS["asyncio 协程"]
    Q2 -->|否（同步阻塞库）| TH["threading /<br/>ThreadPoolExecutor"]
```

举两个常见例子：

- **用 `requests` 并发抓 20 个网页**：`requests` 是同步库，直接上 `ThreadPoolExecutor`；
- **写 FastAPI 接口或用 `httpx` / `asyncpg` 并发请求 1000 个接口**：依赖库原生异步，上 `asyncio`；
- **用纯 Python 把 100 张图做批量算术/压缩**：CPU 算不停，上 `ProcessPoolExecutor`。

## 本节小结

- 并发是交替推进，并行是多核同时计算；
- 先判别任务是 **I/O 密集**还是 **CPU 密集**，再选并发工具；
- GIL 限制同一进程内同时只能有一个线程执行 Python 字节码，但等待 I/O 时会释放 GIL；
- 选型口诀：**高并发异步 I/O 用 `asyncio`，同步阻塞 I/O 用多线程，纯 Python 重计算用多进程**。
