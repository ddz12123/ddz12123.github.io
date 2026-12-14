# Electron IPC 通信详解

> 主进程、渲染进程、preload 之间的通信方式：谁调谁、走哪个 API、能不能拿回结果。

## 一、三个角色与通信方向

| 角色 | 运行环境 | 数量 | 能力 |
| --- | --- | --- | --- |
| 主进程 Main | Node.js | 1 个 | 创建窗口、读写文件、系统 API、菜单、托盘、自动更新 |
| 渲染进程 Renderer | Chromium | 每个窗口 1 个 | 渲染页面、处理用户交互 |
| preload | 渲染进程内的隔离上下文 | 每个窗口 1 个 | 通过 `contextBridge` 向页面暴露受控 API |

默认安全配置（Electron 20+）：

| 配置 | 默认值 | 作用 |
| --- | --- | --- |
| `nodeIntegration` | `false` | 页面拿不到 `require`、`process` |
| `contextIsolation` | `true` | 页面与 preload 运行在不同上下文，页面读不到 preload 的变量 |
| `sandbox` | `true` | preload 只能 `require('electron')` 和少量内置模块，不能用 `fs`、`child_process` |
| `webSecurity` | `true` | 保留同源策略 |

通信方向只有三类：

```text
主进程  ←────────── IPC ──────────→  渲染进程（preload + 页面）
渲染进程 A  ←──── MessagePort ────→  渲染进程 B（由主进程中转建立）
页面 JS  ←──── contextBridge ────→  preload
```

- preload 不是独立进程，它属于渲染进程，是页面和主进程之间唯一的桥。
- 页面调用 `window.api.xxx()`，实际执行的是 preload 里的方法，再由 preload 通过 IPC 发给主进程。
- 文件操作、系统调用一律放主进程，preload 和页面都只负责转发。

## 二、preload 与 contextBridge

`contextBridge.exposeInMainWorld(key, api)` 把 preload 里的对象暴露到页面的 `window` 上。页面和 preload 上下文隔离，只能看到这个对象。

**错误做法：把整个 `ipcRenderer` 暴露出去**

```js
contextBridge.exposeInMainWorld('electron', ipcRenderer)
```

页面里的任意脚本（包括 XSS 注入的）都能调用任意通道，例如 `invoke('file:read', 'C:/Users/xxx/.ssh/id_rsa')`，或触发所有已注册的危险操作。

**正确做法：一个能力包一个方法，通道名写死在 preload**

```js
// preload.js
const { contextBridge, ipcRenderer } = require('electron')

contextBridge.exposeInMainWorld('api', {
  readConfig: () => ipcRenderer.invoke('config:read'),
  minimizeWindow: () => ipcRenderer.send('window:minimize')
})
```

调用链：

```text
页面 JS      window.api.readConfig()
   │ contextBridge（只暴露白名单方法）
preload      ipcRenderer.invoke('config:read')
   │ IPC
主进程       ipcMain.handle('config:read', handler)
   │ 读文件 / 调系统 API
   └──────────→ 结果原路返回
```

桥接规则：

- 不暴露 `ipcRenderer`，也不暴露通用的 `send(channel, args)` / `on(channel, cb)`，否则页面可以自定义通道名。
- 通道名与参数校验放在 preload 和主进程，页面不接触原始 channel。
- 通过 `contextBridge` 传递的值会被复制并冻结，函数会被代理。
- `MessagePort`、自定义类实例不能直接过桥，需要在 preload 内封装成方法。

## 三、基础通信：先看方向，再看要不要结果

Electron 的 IPC 先回答两个问题：

- **谁先发起**：页面找主进程，还是主进程找页面？
- **要不要等结果**：发起方需要拿到对方的返回值吗？

回答完，API 就确定了：

```text
谁先发起？
├─ 页面发起
│   ├─ 要等结果  → invoke / handle
│   └─ 不等结果  → send / on
└─ 主进程发起
    ├─ 主动通知页面      → webContents.send / ipcRenderer.on
    └─ 回复页面某次 send → event.reply / ipcRenderer.on
```

| 场景 | 发起方 | 要结果 | 页面侧 | 主进程侧 |
| --- | --- | --- | --- | --- |
| 页面请求主进程干活 | 页面 | 是 | `ipcRenderer.invoke` | `ipcMain.handle` |
| 页面通知主进程 | 页面 | 否 | `ipcRenderer.send` | `ipcMain.on` |
| 主进程主动通知页面 | 主进程 | 否 | `ipcRenderer.on` | `webContents.send` |
| 主进程回复某次 send | 主进程 | 否 | `ipcRenderer.on` | `event.reply` |

> `ipcRenderer.sendSync` 会同步阻塞渲染进程，页面会卡住，不要使用；需要结果就用 `invoke`。

### 3.1 页面 → 主进程：要结果（invoke / handle）

**什么时候用**：页面必须拿到主进程的返回值才能继续，比如读文件、查版本、弹系统对话框。

**调用链**：

```text
页面                         preload                        主进程
await window.api.readFile(path)
        │
        └──→ ipcRenderer.invoke('file:read', path)
                       │
                       └──────────────→ ipcMain.handle('file:read', fn)
        ←────────────── Promise 结果 / 异常 ─────────────────┘
```

**执行顺序**：

1. 主进程先注册处理器：`ipcMain.handle('file:read', fn)`。
2. preload 把 `invoke` 包成 `readFile()`，通过 `contextBridge` 暴露给页面。
3. 页面调用 `await window.api.readFile(path)`，等待 Promise。
4. 主进程 `fn` 的返回值成为 `await` 的结果；`fn` 抛错，`await` 变成异常。

**主进程**

```js
const { app, ipcMain } = require('electron')
const fs = require('node:fs/promises')

ipcMain.handle('app:version', () => app.getVersion())

ipcMain.handle('file:read', async (_event, filePath) => {
  return fs.readFile(filePath, 'utf-8')
})
```

**preload**

```js
const { contextBridge, ipcRenderer } = require('electron')

contextBridge.exposeInMainWorld('api', {
  getAppVersion: () => ipcRenderer.invoke('app:version'),
  readFile: (filePath) => ipcRenderer.invoke('file:read', filePath)
})
```

**页面**

```js
const version = await window.api.getAppVersion()
const content = await window.api.readFile('C:/app/config.json')
```

**规则**：

- 一个通道只能注册一个 handler，重复注册会抛 `Attempted to register a second handler for ...`；重新注册前先 `ipcMain.removeHandler(channel)`。
- 只想处理一次用 `ipcMain.handleOnce(channel, fn)`。
- 通道没有注册 handler 时，`invoke` 会 reject：`No handler registered for ...`。
- handler 抛出的异常，页面只拿得到 `message`：

```js
ipcMain.handle('user:save', async () => {
  throw new Error('磁盘已满')
})

try {
  await window.api.saveUser()
} catch (err) {
  console.log(err.message)
  // Error invoking remote method 'user:save': Error: 磁盘已满
}
```

需要错误码时不要 `throw`，返回结果对象：

```js
return { ok: false, code: 'DISK_FULL', message: err.message }
```

### 3.2 页面 → 主进程：不要结果（send / on）

**什么时候用**：发出去就结束，页面不关心主进程什么时候处理、是否成功，比如写日志、最小化窗口、埋点。

**调用链**：

```text
页面                        preload                      主进程
window.api.minimize()
        │
        └──→ ipcRenderer.send('window:minimize')
                       │
                       └──────────────→ ipcMain.on('window:minimize', fn)
        ←────────────── 没有返回值 ─────────────────────┘
```

**执行顺序**：

1. 主进程注册监听：`ipcMain.on('window:minimize', fn)`。
2. preload 用 `ipcRenderer.send(channel, ...args)` 包装。
3. 页面调用后立即返回，主进程是否处理成功、何时处理完，页面都不知道。

**主进程**

```js
const { BrowserWindow, ipcMain } = require('electron')

ipcMain.on('log:write', (_event, level, message) => {
  console.log(`[${level}] ${message}`)
})

ipcMain.on('window:minimize', (event) => {
  BrowserWindow.fromWebContents(event.sender)?.minimize()
})
```

**preload**

```js
const { contextBridge, ipcRenderer } = require('electron')

contextBridge.exposeInMainWorld('api', {
  log: (level, message) => ipcRenderer.send('log:write', level, message),
  minimize: () => ipcRenderer.send('window:minimize')
})
```

**页面**

```js
window.api.log('info', '用户点击了保存')
window.api.minimize()
```

**规则**：

- `send` 没有返回值，需要反馈就改用 `invoke`。
- `event.sender` 是发消息的 `webContents`，用 `BrowserWindow.fromWebContents(event.sender)` 找到对应窗口。
- 主进程可以顺手回一条消息，见 3.4。

### 3.3 主进程 → 页面：主动推送（webContents.send / ipcRenderer.on）

**什么时候用**：主进程有进展要通知页面，比如下载进度、后台任务完成、菜单点击、系统事件。

**调用链**：

```text
主进程                                                    页面 / preload
win.webContents.send('download:progress', data)  ────→  ipcRenderer.on('download:progress', fn)
```

**执行顺序（不能反）**：

1. 页面加载完成后，preload 先注册监听 `ipcRenderer.on('download:progress', fn)`。
2. 主进程再调用 `win.webContents.send('download:progress', data)`。
3. 没有监听者时发出的消息直接丢失，不会排队等页面。

**主进程**

```js
ipcMain.handle('download:start', (event, url) => {
  const sender = event.sender
  let percent = 0

  const timer = setInterval(() => {
    percent += 10
    if (sender.isDestroyed()) {
      clearInterval(timer)
      return
    }
    sender.send('download:progress', { percent })
    if (percent >= 100) clearInterval(timer)
  }, 200)

  return { ok: true }
})
```

也可以从窗口对象发：`win.webContents.send('download:progress', { percent })`。

**preload：订阅要返回取消函数**

```js
const { contextBridge, ipcRenderer } = require('electron')

contextBridge.exposeInMainWorld('api', {
  startDownload: (url) => ipcRenderer.invoke('download:start', url),
  onDownloadProgress: (callback) => {
    const listener = (_event, data) => callback(data)
    ipcRenderer.on('download:progress', listener)
    return () => ipcRenderer.removeListener('download:progress', listener)
  }
})
```

**页面**

```js
const off = window.api.onDownloadProgress(({ percent }) => {
  progressBar.style.width = `${percent}%`
})

await window.api.startDownload('https://example.com/file.zip')
off()
```

**规则**：

- 发送前检查 `sender.isDestroyed()` 和 `win.isDestroyed()`，后台任务可能比窗口活得久。
- 页面加载完成前发送的消息会丢，等 `win.webContents.once('did-finish-load')` 或 `ready-to-show` 之后再发。
- 只收一次用 `ipcRenderer.once`；取消订阅用 `removeListener`，不要用 `removeAllListeners`，会误删同一通道上的其他监听器。
- 多 frame 场景用 `webContents.sendToFrame(frameId, channel, ...args)` 定向发送。

### 3.4 主进程 → 页面：回复某次 send（event.reply）

`send` 本身不返回结果，但主进程可以在处理这次 `send` 时，用 `event.reply` 主动回一条普通消息。preload 用 `ipcRenderer.on` 接收后再回调页面，拿到的不是 Promise。

**调用链**：

```text
页面                                    主进程
ipcRenderer.send('config:save', data) ──→ ipcMain.on('config:save', fn)
ipcRenderer.on('config:saved', fn)    ←── event.reply('config:saved', result)
```

**主进程**

```js
ipcMain.on('config:save', (event, data) => {
  saveConfig(data)
  event.reply('config:saved', { ok: true })
})
```

**preload**

```js
const { contextBridge, ipcRenderer } = require('electron')

contextBridge.exposeInMainWorld('api', {
  saveConfig: (data) => ipcRenderer.send('config:save', data),
  onConfigSaved: (callback) => {
    const listener = (_event, result) => callback(result)
    ipcRenderer.on('config:saved', listener)
    return () => ipcRenderer.removeListener('config:saved', listener)
  }
})
```

**规则**：

- `event.reply` 只存在于 `ipcMain.on` 的事件对象上；`ipcMain.handle` 里要主动发消息，用 `event.sender.send`。
- 页面如果要“发出去并等这一条回复”，直接用 `invoke` + `handle`，不要用 `send` + `event.reply` 自己拼。

## 四、双向通信：MessageChannel / MessagePort

### 4.1 它解决什么问题

前面的方式都有固定形态：

- `invoke` + `handle`：页面问一句，主进程答一句，然后结束。
- `send` 和 `webContents.send`：可以发多条，但两端各写一套 API，所有消息都挤在固定的 channel 上。
- 两个渲染进程之间：默认没有直接通道，只能让主进程中转。

`MessageChannel` 给两端建一条**专属的双向通道**：任何一端随时能发，另一端随时能收，不需要一问一答。

### 4.2 核心概念：一对连通的端口

`new MessageChannel()` 一次创建两个已经连通的端口：

```text
                  MessageChannel
                ┌───────┴───────┐
             port1             port2
               │                 │
            主进程            渲染进程

port1.postMessage()  ────────→  port2.onmessage
port1.onmessage      ←────────  port2.postMessage()
```

四个要点：

1. 端口成对出现，创建时就连在一起，不需要手动 `connect`。
2. 两端各留一个：主进程留一个，另一个交给渲染进程。
3. 发送用 `postMessage(data)`，接收用 `message` 事件，两个方向互不影响。
4. 端口不能当普通参数传，只能用 `postMessage(channel, message, [port])` 转移；`send`、`invoke` 做不到。

主进程和渲染进程的端口类型不同，API 也不同：

| 位置 | 端口类型 | 发送 | 接收 | 启动 |
| --- | --- | --- | --- | --- |
| 主进程 | `MessagePortMain` | `port.postMessage(data)` | `port.on('message', (e) => e.data)` | 必须调用 `port.start()` |
| preload / 页面 | `MessagePort` | `port.postMessage(data)` | `port.onmessage = (e) => e.data` | 给 `onmessage` 赋值后自动启动 |

### 4.3 主进程 ↔ 渲染进程：完整例子

分三步：主进程建通道，preload 收端口，页面收发消息。假设 `win` 是已创建并加载完成的窗口。

**第一步：主进程建通道，把一端发给窗口**

```js
const { MessageChannelMain } = require('electron')

function connectPort(win) {
  const { port1, port2 } = new MessageChannelMain()

  port1.on('message', (event) => {
    console.log('主进程收到:', event.data)
    port1.postMessage({ type: 'pong' })
  })
  port1.start()

  win.webContents.postMessage('port:open', null, [port2])
}

win.webContents.on('did-finish-load', () => connectPort(win))
```

- `port1` 留在主进程，`port2` 放进第三个参数转移给页面。
- 第二个参数是普通消息，这里传 `null`；端口只能放第三个参数。
- 主进程侧必须调用 `port1.start()`，否则收不到消息。

**第二步：preload 接收端口，包成页面能调用的方法**

```js
const { contextBridge, ipcRenderer } = require('electron')

let port = null
const listeners = new Set()

ipcRenderer.on('port:open', (event) => {
  port = event.ports[0]
  port.onmessage = (e) => {
    listeners.forEach((listener) => listener(e.data))
  }
})

contextBridge.exposeInMainWorld('api', {
  sendToMain: (data) => {
    if (!port) throw new Error('端口尚未建立')
    port.postMessage(data)
  },
  onMainMessage: (callback) => {
    listeners.add(callback)
    return () => listeners.delete(callback)
  }
})
```

- 端口到达 preload 时在 `event.ports` 数组里，取 `[0]`。
- `contextBridge` 不能直接传 `MessagePort`，所以只暴露两个普通方法：发消息、订阅消息。

**第三步：页面使用**

```js
const off = window.api.onMainMessage((data) => {
  console.log('页面收到:', data)
})

window.api.sendToMain({ type: 'ping' })

off()
```

**完整流程**：

1. 主进程 `new MessageChannelMain()`，得到 `port1` 和 `port2`。
2. 主进程留 `port1`，把 `port2` 通过 `webContents.postMessage` 转移给窗口。
3. preload 从 `event.ports[0]` 拿到 `port2`，在 `onmessage` 里把消息转给订阅者。
4. 页面调用 `sendToMain`，preload 执行 `port2.postMessage`，主进程 `port1` 触发 `message`。
5. 主进程执行 `port1.postMessage`，preload 的 `port2.onmessage` 触发，再回调页面。

**规则**：

- 端口转移后，原持有方就不能再使用它。
- 页面刷新后旧端口失效，需要主进程重新建通道并重新分发。
- 另一端关闭端口时，这一端会收到 `close` 事件。

### 4.4 渲染进程 A ↔ 渲染进程 B

主进程只负责牵线，把一对端口分别交给两个窗口：

```js
const { MessageChannelMain } = require('electron')

const { port1, port2 } = new MessageChannelMain()
winA.webContents.postMessage('port:pair', null, [port1])
winB.webContents.postMessage('port:pair', null, [port2])
```

两个窗口的 preload 都用 `ipcRenderer.on('port:pair', (event) => { ... })` 监听，从 `event.ports[0]` 取端口，再按 4.3 的方式封装。

端口分发完成后，A 的 `postMessage` 直接到达 B，主进程不再转发任何数据。两个窗口即使不同源，也能通过这条端口通信。

### 4.5 页面 → 主进程：一次请求，多条回复

普通 `invoke` 只能回一次。页面可以自己建通道，把“回信端口”随请求交给主进程，让主进程连续回多条：

```text
页面 port1  ── 请求 + port2 ──→  主进程
页面 port1  ←── 第 1、2、3 条 ──  主进程 port2
```

**preload**

```js
const { port1, port2 } = new MessageChannel()

ipcRenderer.postMessage('stream:start', { name: 'report.csv' }, [port2])

port1.onmessage = (event) => {
  console.log('收到分片:', event.data)
}
```

**主进程**

```js
ipcMain.on('stream:start', (event, meta) => {
  const [port] = event.ports
  port.start()

  port.postMessage('chunk 1')
  port.postMessage('chunk 2')
  port.close()
})
```

- 页面在 `ipcRenderer.postMessage` 的第三个参数里转移 `port2`，主进程用 `event.ports[0]` 取。
- 主进程发完调用 `close()`，`port1` 会收到 `close` 事件；不手动关闭，端口被垃圾回收时也会关闭。

### 4.6 什么时候用，什么时候不用

| 需求 | 推荐方式 |
| --- | --- |
| 一问一答 | `invoke` + `handle` |
| 发完不管 | `send` + `on` |
| 主进程偶尔推送进度 | `webContents.send` + `ipcRenderer.on` |
| 一条请求要连续回多条 | `MessageChannel` |
| 两端高频双向通信 | `MessageChannel` |
| 两个窗口直接通信 | `MessageChannel`，主进程分发端口 |

普通请求不要为了“看起来高级”上 `MessageChannel`，它的代码量比 `invoke` 大，还要自己管理端口生命周期。

## 五、数据传递规则

IPC 的参数和返回值都走**结构化克隆**（Structured Clone Algorithm）。

| 可以传 | 不能传 |
| --- | --- |
| 普通对象、数组、字符串、数字、布尔、`null` | 函数、Promise、Symbol |
| `Date`、`Map`、`Set`、`ArrayBuffer`、TypedArray | WeakMap、WeakSet |
| 自定义类的实例（会丢原型，只剩可枚举属性） | DOM 节点、`ImageBitmap` 等浏览器对象 |
| `Error`（`invoke` 的 reject 只保留 `message`） | Node.js 的 Stream、`process.env` |

- 只传纯数据，需要方法就在另一端重新构造。
- 主进程返回的 Promise 会被展开，页面直接拿到最终值。
- 大文件不要整块塞进 IPC，用 `MessagePort` 分片，或传文件路径让主进程自己读。

## 六、electron-vite + TypeScript 类型打通

目录：

```text
src/
├── shared/ipc.ts          通道名与数据类型
├── main/index.ts          主进程
├── preload/index.ts       preload
└── renderer/src/env.d.ts  window 类型声明
```

**src/shared/ipc.ts**

```ts
export interface AppInfo {
  version: string
  platform: string
}

export const IPC = {
  appInfo: 'app:info',
  downloadProgress: 'download:progress'
} as const
```

**src/preload/index.ts**

```ts
import { contextBridge, ipcRenderer, type IpcRendererEvent } from 'electron'
import { IPC, type AppInfo } from '../shared/ipc'

const api = {
  getAppInfo: (): Promise<AppInfo> => ipcRenderer.invoke(IPC.appInfo),

  onProgress: (callback: (percent: number) => void) => {
    const listener = (_event: IpcRendererEvent, percent: number) =>
      callback(percent)
    ipcRenderer.on(IPC.downloadProgress, listener)
    return () => ipcRenderer.removeListener(IPC.downloadProgress, listener)
  }
}

contextBridge.exposeInMainWorld('api', api)

export type Api = typeof api
```

**src/main/index.ts**

```ts
import { app, ipcMain } from 'electron'
import { IPC, type AppInfo } from '../shared/ipc'

ipcMain.handle(IPC.appInfo, (): AppInfo => ({
  version: app.getVersion(),
  platform: process.platform
}))
```

**src/renderer/src/env.d.ts**

```ts
import type { Api } from '../../preload'

declare global {
  interface Window {
    api: Api
  }
}

export {}
```

**组件里**

```ts
const info = await window.api.getAppInfo()

const off = window.api.onProgress((percent) => {
  console.log(percent)
})
```

类型声明集中在 `env.d.ts` 一处；通道名集中在 `shared/ipc.ts`，主进程和 preload 共用，改名不用两处同步。

## 七、安全规则

Electron 的安全边界在主进程，preload 只负责把入口收窄，主进程仍然要校验来源和参数。

**窗口配置**

```js
const win = new BrowserWindow({
  webPreferences: {
    preload: path.join(__dirname, 'preload.js'),
    contextIsolation: true,
    nodeIntegration: false,
    sandbox: true,
    webSecurity: true
  }
})
```

**主进程校验来源与参数**

```js
const { app, ipcMain } = require('electron')
const path = require('node:path')
const fs = require('node:fs/promises')

const ALLOWED_DIR = path.join(app.getPath('userData'), 'files')

ipcMain.handle('file:read', async (event, filePath) => {
  const frame = event.senderFrame
  if (!frame || frame !== event.sender.mainFrame) {
    throw new Error('只接受主框架调用')
  }

  const url = frame.url
  if (!url.startsWith('file://') && !url.startsWith('http://localhost:5173')) {
    throw new Error('拒绝来自未知页面的调用')
  }

  const target = path.resolve(ALLOWED_DIR, filePath)
  const relative = path.relative(ALLOWED_DIR, target)
  if (relative.startsWith('..') || path.isAbsolute(relative)) {
    throw new Error('越界访问')
  }

  return fs.readFile(target, 'utf-8')
})
```

- `contextIsolation: true`、`nodeIntegration: false`、`sandbox: true` 不要关闭。
- preload 只暴露白名单方法，不暴露 `ipcRenderer`，不做通用 `send(channel)` / `on(channel)`。
- 每个 `handle` 都校验参数，路径、URL、命令、SQL 尤其严格。
- 只接受自己页面的调用：校验 `event.senderFrame.url`，并拒绝子 frame。
- 不加载不可信远程页面；`shell.openExternal` 前校验协议，只放行 `https`。
- 配置 CSP，减少 XSS 入口。

## 八、速查表

| 我要做什么 | 方向 | 页面 | preload | 主进程 |
| --- | --- | --- | --- | --- |
| 拿到结果 | 渲染 → 主 → 渲染 | `await api.xxx()` | `invoke(ch, args)` | `handle(ch, fn)` |
| 发完就算 | 渲染 → 主 | `api.xxx()` | `send(ch, args)` | `on(ch, fn)` |
| 接收主进程推送 | 主 → 渲染 | `api.onXxx(cb)` | `on(ch, listener)` | `webContents.send(ch, data)` |
| 回一条消息 | 主 → 渲染 | `api.onXxx(cb)` | `on(ch, listener)` | `event.reply(ch, data)` |
| 持续双向通信 | 主 ↔ 渲染 | `api.sendXxx()` / `api.onXxx()` | `port.postMessage` / `port.onmessage` | `MessageChannelMain` + `port.on('message')` |
| 两个窗口直连 | 渲染 ↔ 渲染 | 同上 | 同上 | `MessageChannelMain` 分发两个端口 |

通道命名带模块前缀，便于全局搜索：`file:read`、`download:start`、`download:progress`、`window:minimize`。

## 参考

- [Electron IPC 官方文档](https://www.electronjs.org/zh/docs/latest/tutorial/ipc)
- [MessagePorts in Electron](https://www.electronjs.org/docs/latest/tutorial/message-ports)
- [contextBridge](https://www.electronjs.org/zh/docs/latest/api/context-bridge)
- [Electron 安全检查清单](https://www.electronjs.org/zh/docs/latest/tutorial/security)
