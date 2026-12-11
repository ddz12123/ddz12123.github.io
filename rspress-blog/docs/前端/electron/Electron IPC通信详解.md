# Electron IPC 通信详解

> 主进程和渲染进程是两个隔离的世界。页面想要系统能力，必须通过 preload 搭的桥，走 IPC 找主进程。

## 1. 先搞清楚谁是谁

| 进程 | 运行环境 | 数量 | 负责什么 |
| --- | --- | --- | --- |
| **主进程 Main** | Node.js | 1 个 | 创建窗口、读写文件、系统 API、托盘、菜单、自动更新 |
| **渲染进程 Renderer** | Chromium（浏览器） | 每个窗口 1 个 | 显示页面、处理用户交互 |
| **preload** | 渲染进程里的隔离环境 | 每个窗口 1 个 | 在页面和主进程之间搭一座受控的桥 |

三个关键点：

- 渲染进程默认**没有** Node.js 能力（`nodeIntegration: false`）。
- 页面 JS 和 preload 默认跑在**不同上下文**（`contextIsolation: true`），页面拿不到 preload 里的变量，只能拿到 `contextBridge` 主动暴露的东西。
- 从 Electron 20 起，渲染进程默认开启 `sandbox`。沙箱里的 preload 只能 `require('electron')` 和少数内置模块，**不能**直接用 `fs`、`child_process`。

所以页面想读文件、拿系统信息，只有一条路：

```text
页面 JS  →  preload 暴露的 API  →  IPC  →  主进程干活  →  原路返回结果
```

## 2. 为什么必须经过 preload

新手最容易写出的危险代码：

```js
// ❌ preload.js
const { contextBridge, ipcRenderer } = require('electron')
contextBridge.exposeInMainWorld('electron', ipcRenderer)
```

这等于把整个 IPC 层交给页面。只要页面里有一个 XSS（比如渲染了用户输入的富文本），攻击者就能：

- 调用任意通道，比如 `invoke('file:read', 'C:/Users/you/.ssh/id_rsa')`
- 触发你注册过的所有危险操作：删文件、起进程、打开外部链接

通用包装器同样危险，比如 `send(channel, ...args)`、`on(channel, cb)`，因为 channel 由页面决定。

正确做法是**最小权限**：一个能力包一层方法，通道名在 preload 里写死，参数在主进程再校验。

```js
// ✅ preload.js
const { contextBridge, ipcRenderer } = require('electron')

contextBridge.exposeInMainWorld('api', {
  readConfig: () => ipcRenderer.invoke('config:read'),
  minimizeWindow: () => ipcRenderer.send('window:minimize')
})
```

对应的数据流：

```text
页面 JS   window.api.readConfig()
   │  contextBridge（只暴露白名单方法）
preload   ipcRenderer.invoke('config:read')
   │  IPC
主进程    ipcMain.handle('config:read', handler)
   │
   └──→ 读文件 / 调系统 API → 结果原路返回
```

## 3. 三种通信模式

| 模式 | 页面侧 | 主进程侧 | 场景 |
| --- | --- | --- | --- |
| **请求-响应** | `invoke` | `handle` | 要结果：读文件、查版本、弹对话框 |
| **单向通知** | `send` | `on` | 发完就算：日志、最小化、埋点 |
| **主进程推送** | `on` | `webContents.send` | 进度、后台任务完成、系统事件 |

### 3.1 invoke / handle：请求-响应 ⭐ 最常用

**主进程**

```js
// main.js
const { app, ipcMain } = require('electron')
const fs = require('node:fs/promises')

ipcMain.handle('app:version', () => app.getVersion())

ipcMain.handle('file:read', async (_event, filePath) => {
  // 真实项目一定要校验路径，见第 7 节
  return fs.readFile(filePath, 'utf-8')
})
```

**preload**

```js
// preload.js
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

要点：

- `invoke` 一定返回 Promise；`handle` 的返回值（或 Promise 结果）就是 resolve 的值。
- 同一个通道重复 `handle` 会直接抛错：`Attempted to register a second handler for ...`，需要先 `ipcMain.removeHandler(channel)`。
- 没注册 handler 时，`invoke` 会 reject：`No handler registered for ...`。
- 返回值必须能**结构化克隆**：普通对象、数组、字符串、数字、布尔、`Date`、`Map`、`Set`、`ArrayBuffer` 都行；函数、Promise、Symbol、DOM 节点不行。

**错误怎么传？**

handler 里 `throw`，页面侧的 `invoke` 会变成 rejected Promise，但**只有 message 能活着过去**，通常还会被加上前缀：

```js
// 主进程
ipcMain.handle('user:save', async () => {
  throw new Error('磁盘已满')
})

// 页面
try {
  await window.api.saveUser()
} catch (err) {
  console.log(err.message)
  // Error invoking remote method 'user:save': Error: 磁盘已满
}
```

想要错误码之类的结构化信息，别 throw，返回结果对象：

```js
ipcMain.handle('user:save', async (_event, data) => {
  try {
    await saveUser(data) // 你实际的保存逻辑
    return { ok: true }
  } catch (err) {
    return { ok: false, code: 'DISK_FULL', message: err.message }
  }
})
```

### 3.2 send / on：单向通知

**场景**：发出去就不管了，不需要回复。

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

要点：

- `send` 没有返回值，主进程处理得对不对页面都不知道。需要反馈就用 `invoke`。
- 主进程想顺手回一条，可以用 `event.reply('channel', data)`（仅限 `ipcMain.on` 的事件），页面侧用 `ipcRenderer.on` 接收。
- 参数同样要能结构化克隆。

### 3.3 主进程 → 渲染进程：推送

**场景**：主进程有进展要主动告诉页面，比如下载进度、后台任务完成、菜单点击。

**主进程**

```js
const { ipcMain } = require('electron')

ipcMain.handle('download:start', async (event, url) => {
  const sender = event.sender

  for (let percent = 0; percent <= 100; percent += 10) {
    await new Promise((r) => setTimeout(r, 100)) // 假装在下载
    if (sender.isDestroyed()) break
    sender.send('download:progress', { percent })
  }

  return { ok: true }
})
```

也可以从窗口对象推：`win.webContents.send('download:progress', { percent })`。

**preload**（重点：返回取消订阅函数）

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

// 组件卸载 / 不再需要时
off()
```

要点：

- `send` 之前检查窗口是否已销毁（`isDestroyed()`），后台任务比窗口活得久时很容易踩到。
- 监听器一定要能取消，见踩坑第 1 条。

## 4. 最小可运行示例

不用脚手架，几个文件就能跑。

```text
ipc-demo/
├── package.json
├── main.js
├── preload.js
├── index.html
└── renderer.js
```

**package.json**（关键是 `main`）

```json
{
  "name": "ipc-demo",
  "main": "main.js",
  "scripts": {
    "start": "electron ."
  }
}
```

**main.js**

```js
const { app, BrowserWindow, ipcMain } = require('electron')
const path = require('node:path')

function createWindow() {
  const win = new BrowserWindow({
    width: 900,
    height: 600,
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
      contextIsolation: true, // 默认就是 true，显式写出来更清楚
      nodeIntegration: false, // 默认 false
      sandbox: true
    }
  })

  win.loadFile('index.html')
}

ipcMain.handle('greet', (_event, name) => `你好，${name}！`)

app.whenReady().then(createWindow)

app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') app.quit()
})
```

**preload.js**

```js
const { contextBridge, ipcRenderer } = require('electron')

contextBridge.exposeInMainWorld('api', {
  greet: (name) => ipcRenderer.invoke('greet', name)
})
```

**index.html**

```html
<!doctype html>
<html lang="zh-CN">
  <body>
    <input id="name" value="Electron" />
    <button id="btn">打招呼</button>
    <p id="out"></p>
    <script src="./renderer.js"></script>
  </body>
</html>
```

**renderer.js**

```js
document.getElementById('btn').addEventListener('click', async () => {
  const name = document.getElementById('name').value
  const message = await window.api.greet(name)
  document.getElementById('out').textContent = message
})
```

启动：

```bash
npm i -D electron
npm start
```

## 5. electron-vite + TypeScript 项目

目录结构：

```text
src/
├── main/index.ts        # 主进程
├── preload/index.ts     # 预加载
└── renderer/
    └── src/
        ├── env.d.ts     # window 类型声明
        └── App.vue
```

**src/preload/index.ts**

```ts
import { contextBridge, ipcRenderer, type IpcRendererEvent } from 'electron'

const api = {
  getAppVersion: (): Promise<string> => ipcRenderer.invoke('app:version'),

  readFile: (filePath: string): Promise<string> =>
    ipcRenderer.invoke('file:read', filePath),

  onDownloadProgress: (callback: (data: { percent: number }) => void) => {
    const listener = (_event: IpcRendererEvent, data: { percent: number }) =>
      callback(data)

    ipcRenderer.on('download:progress', listener)
    return () => ipcRenderer.removeListener('download:progress', listener)
  }
}

contextBridge.exposeInMainWorld('api', api)

// 渲染进程直接复用这个类型
export type Api = typeof api
```

**src/main/index.ts**

```ts
import { app, ipcMain } from 'electron'
import fs from 'node:fs/promises'

ipcMain.handle('app:version', () => app.getVersion())

ipcMain.handle('file:read', async (_event, filePath: string) => {
  // 真实项目记得校验路径，见第 7 节
  return fs.readFile(filePath, 'utf-8')
})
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

**App.vue**

```vue
<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue'

const version = ref('')
const progress = ref(0)
let offProgress: (() => void) | undefined

onMounted(async () => {
  version.value = await window.api.getAppVersion()
  offProgress = window.api.onDownloadProgress(({ percent }) => {
    progress.value = percent
  })
})

onUnmounted(() => offProgress?.())
</script>

<template>
  <p>Electron {{ version }}</p>
  <progress :value="progress" max="100" />
</template>
```

小提示：

- `export type Api = typeof api` 让渲染进程复用 preload 的类型，改通道不用两处同步。
- 类型声明放 `env.d.ts` 一次搞定，别在每个组件里 `declare global`。
- 想要更精确的 `invoke` 返回类型，可以显式标注，或抽一个 `src/shared/ipc.ts` 统一定义通道名和参数类型。
- 沙箱模式下 preload 不能 `require('fs')`，文件操作放主进程。

## 6. 踩坑记录 ⚠️

### 1. 监听器泄漏：on 了就要能 off

`ipcRenderer.on` 注册的监听器不会自己消失。组件挂载/卸载多次，回调就叠好几层，轻则重复执行，重则内存泄漏。

```js
// ❌ 只能全清，会把别的组件的监听器也干掉
onProgress: (cb) => ipcRenderer.on('progress', (_e, d) => cb(d)),
removeProgressListener: () => ipcRenderer.removeAllListeners('progress')

// ✅ 每次订阅返回自己的取消函数
onProgress: (cb) => {
  const listener = (_e, d) => cb(d)
  ipcRenderer.on('progress', listener)
  return () => ipcRenderer.removeListener('progress', listener)
}
```

Vue 里：

```vue
<script setup lang="ts">
import { onMounted, onUnmounted } from 'vue'

let off: (() => void) | undefined

onMounted(() => {
  off = window.api.onProgress(updateUI)
})

onUnmounted(() => off?.())
</script>
```

### 2. 别用 sendSync

`ipcRenderer.sendSync` 会同步阻塞渲染进程，主进程不回，整个页面都卡住，连动画都停。用 `invoke` + `await` 代替。

```js
// ❌
const result = ipcRenderer.sendSync('get-data')

// ✅
const result = await ipcRenderer.invoke('get-data')
```

### 3. handle 重复注册

热更新或多次初始化时，同一个通道第二次 `handle` 会抛错。注册前先移除：

```js
ipcMain.removeHandler('file:read')
ipcMain.handle('file:read', handler)
```

### 4. 窗口关了还 send

后台任务比窗口活得久时，往已销毁的 webContents 发消息会报错：

```js
if (!win.isDestroyed() && !win.webContents.isDestroyed()) {
  win.webContents.send('task:done', result)
}
```

### 5. 传了不能克隆的数据

```js
// ❌ 函数、DOM 节点、Promise 都过不去
ipcRenderer.send('save', () => console.log('done'))
ipcRenderer.send('save', document.querySelector('#app'))

// ✅ 只传可结构化克隆的数据
ipcRenderer.send('save', { content: input.value })
```

### 6. 渲染进程之间不能直接通信

两个窗口想聊天，必须经过主进程中转：A 发给主进程，主进程再 `webContents.send` 给 B。数据量大或高频时，可以考虑 `MessageChannelMain` 建专用通道，而不是一直走 IPC。

## 7. 安全清单

Electron 的安全边界在**主进程**，不是 preload。preload 只是把门做窄，主进程还得自己验来源、验参数。

```js
const { app, ipcMain } = require('electron')
const path = require('node:path')
const fs = require('node:fs/promises')

// 只允许读 userData 目录下的文件
const ALLOWED_DIR = path.join(app.getPath('userData'), 'files')

ipcMain.handle('file:read', async (event, filePath) => {
  // 1. 校验来源：只接受你自己的页面
  const url = event.senderFrame?.url ?? ''
  if (!url.startsWith('file://') && !url.startsWith('http://localhost:5173')) {
    throw new Error('拒绝来自未知页面的调用')
  }

  // 2. 校验参数：别信渲染进程传来的路径
  const target = path.resolve(ALLOWED_DIR, filePath)
  const relative = path.relative(ALLOWED_DIR, target)
  if (relative.startsWith('..') || path.isAbsolute(relative)) {
    throw new Error('越界访问')
  }

  return fs.readFile(target, 'utf-8')
})
```

- `contextIsolation: true`、`nodeIntegration: false`、`sandbox: true` 不要关。
- preload 只暴露白名单方法，别暴露 `ipcRenderer`，也别暴露通用的 `send(channel)` / `on(channel)`。
- 主进程对每个 `handle` 都做参数校验，涉及路径、URL、命令的尤其要小心。
- 不要加载不可信的远程页面；外部链接交给 `shell.openExternal` 前先校验协议（只允许 https）。
- 配置 CSP，减少 XSS 入口。

## 8. 速查表

| 我想干什么 | 页面 | preload | 主进程 |
| --- | --- | --- | --- |
| 要结果 | `await api.xxx()` | `invoke(ch, args)` | `handle(ch, fn)` |
| 发完就算 | `api.xxx()` | `send(ch, args)` | `on(ch, fn)` |
| 接收主进程推送 | `api.onXxx(cb)` | `on(ch, listener)` | `webContents.send(ch, data)` |
| 回一条消息 | `api.onXxx(cb)` | `on(ch, listener)` | `event.reply(ch, data)` |

> `event.reply` 只存在于 `ipcMain.on` 的事件里；`handle` 里想主动发消息用 `event.sender.send`。

通道命名建议带模块前缀，方便全局搜索：`file:read`、`download:start`、`download:progress`、`window:minimize`。

## 记忆口诀

1. **要结果用 invoke/handle**，一呼一应，返回 Promise。
2. **发完就算用 send/on**，不关心结果。
3. **主进程找页面用 webContents.send**，页面用 on 接。
4. **一切经过 preload**，只暴露白名单方法。
5. **on 了就要 off**，订阅返回取消函数。
6. **主进程不信任渲染进程**，来源和参数都要校验。

## 参考

- [Electron 官方 IPC 文档](https://www.electronjs.org/zh/docs/latest/tutorial/ipc)
- [contextBridge](https://www.electronjs.org/zh/docs/latest/api/context-bridge)
- [Electron 安全检查清单](https://www.electronjs.org/zh/docs/latest/tutorial/security)
