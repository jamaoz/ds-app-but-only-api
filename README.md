# DeepSeek 手机版 · DeepSeek Mobile

> A mobile-first unofficial DeepSeek client: PWA + a minimal Android WebView shell.
> Bring your own DeepSeek API key. No backend, no telemetry; chats stay on your device.

> 一个为手机屏幕重新设计的 DeepSeek 客户端：PWA + 极简 Android WebView 壳。  
> 使用**你自己的 DeepSeek API Key**；没有后端，没有遥测，对话只保存在本机。

> **非官方项目**，与 DeepSeek 官方无隶属关系。DeepSeek 名称与标识归其所有者。

> 需要一段可直接用于仓库简介/Release 的短介绍？见 [OPEN-SOURCE-INTRO.md](OPEN-SOURCE-INTRO.md)。

本仓库是 **1.13e 源码快照（2026-12-04，开发构建）**。  
Android 手机操控仍是技术预览，不是商店正式版；规划中的首个基础版是 **1.14a**，路线见 [ROADMAP.md](ROADMAP.md)。

---

## 截图

| 聊天 | 深度思考 | 联网搜索 |
| --- | --- | --- |
| ![欢迎页](screenshots/02-welcome.png) | ![思考中](screenshots/03-thinking.png) | ![搜索结果](screenshots/07-search.png) |

| 分享卡片 | 平板双栏 | 指令面板 |
| --- | --- | --- |
| ![分享卡片](screenshots/17-share.png) | ![平板双栏](screenshots/20-tablet.png) | ![指令面板](screenshots/22-commands.png) |

手机操控预览：

| 读取当前页面 | 每一步确认 | 停止任务 |
| --- | --- | --- |
| ![读取页面](screenshots/phone-control-read.webp) | ![确认步骤](screenshots/phone-control-confirm.png) | ![停止任务](screenshots/phone-control-stop.png) |

> 截图来自测试构建；不同 ROM 的系统界面会不同。

---

## 功能

### 聊天与内容

- **流式对话**：SSE 逐字输出；可停止、重新生成、复制、引用、编辑重发、从回答处分叉。
- **深度思考**：`deepseek-flash` / `deepseek-v4-pro` 的思考过程；思考强度可选。
- **联网搜索**：`deepseek_web_search` / `deepseek_read_url`，展示搜索词、来源卡片和引用。
- **图片与文件**：相册/拍照/文件选择；图片压缩后 base64 发送，文件走 Files API；支持 PDF/Office/文本/代码等。
- **语音**：录音转 16 kHz WAV → ASR 填字；TTS 朗读（DeepSeek 官方声音，失败回退系统语音）。
- **Markdown 渲染**：标题、列表、任务清单、表格、引用、代码块高亮、链接、行内/块级公式。
- **本地历史**：IndexedDB 保存；搜索、置顶、重命名、删除、导入导出。
- **分享与回放**：Canvas 分享卡 PNG；离线 HTML 回放（播放/暂停/进度/倍速）。
- **外观与布局**：深/浅色、6 套主题色、自定义色、壁纸、字号、平板双栏、设置搜索、`/` 指令面板。

### Android 设备操作

**M0：系统 Intent（稳定）**

- 一次性闹钟、日历编辑页、地图目的地、文字分享、打开固定系统应用（时钟/日历/计算器/文件/设置）。
- 每次操作有原生确认；`opened` 只表示“已请求打开系统页面”，不保证保存/发送。

**1.13e 手机操控预览（实验性）**

- 通过 Android `AccessibilityService` 读取当前页面，支持 `phone_screen`、`phone_tap`、`phone_type`、`phone_swipe`、`phone_global` 等工具。
- 聊天内最多 **3 步**任务循环；每一步原生确认，可停止；离开目标应用/锁屏/超时/敏感页面会取消。
- 已验证时钟、计算器、系统设置等基础场景；应用白名单、屏幕文本脱敏、元数据审计。
- **限制**：应用前台、固定支持的应用/控件、无后台/熄屏自动操作、无 Shizuku/ADB/root、无 shell、无支付/密码自动操作、无任意 App 自动点击。不是 DSH Go 的完整替代。

### 图片接收与画面捕获

- Android 可接收系统分享的单张图片，预览后加入草稿。
- 1.13a 起支持矩形裁剪、纯黑遮挡与撤销。
- 1.13b 起 Android 14+ 可从聊天菜单主动“获取画面”，取一帧后停止；预览/裁剪/遮挡后由用户手动发送。

---

## 快速开始

### 方式一：单文件

```bash
node tools/build-single.mjs
```

把生成的 `deepseek-mobile.html` 传到手机，用浏览器打开。所有界面代码都在一个文件里；`file://` 下 Service Worker、麦克风、存储可能受限。

### 方式二：PWA / 静态托管

把仓库部署到 HTTPS（GitHub Pages / Vercel / Netlify / Cloudflare Pages），手机浏览器打开后“安装应用/添加到主屏幕”。仓库自带 `.github/workflows/pages.yml`，推送到 `main` 后可自动部署。

### 方式三：局域网预览

```bash
node server.mjs --port 8080 --open
```

手机与电脑同一 Wi-Fi，打开终端打印的局域网地址。局域网 HTTP 不适合正式安装 PWA。

### Android APK

本仓库**不包含签名 APK，也不包含私钥**。Android 构建需要 JDK 17、Android SDK Build-Tools 34、Platform 34，然后用你自己的 keystore 签名。完整步骤见 [BUILDING.md](BUILDING.md)。

```bash
npm test
npm run build
```

---

## 隐私与安全

- API Key 保存在本机 `localStorage`，请求直接发往 `https://api.deepseek.com`（或你配置的兼容地址）；没有本项目后端。
- 对话保存在本机 IndexedDB；换手机需手动导出/导入。
- 开启手机操控/读屏后，**当前页面上可见的控件文本会发送给你选择的模型**；应用会做敏感信息遮挡，但不能保证覆盖所有情况。不要在支付、密码、验证码等页面开启或继续任务。
- 无障碍服务是高权限能力；只在系统设置中由用户主动开启，可随时关闭。每次动作默认需要确认。
- 不要在本仓库提交 API Key、keystore、密码、设备日志或含个人信息的截图。

更多见 [SECURITY.md](SECURITY.md)。

---

## 仓库结构

```text
index.html                 # PWA 入口
src/                       # 前端源码（core / chat / phone / settings / …）
assets/                    # 图标（见 ASSETS.md）
screenshots/               # README 截图
tests/                     # 核心 + 设备工具单元测试
tools/                     # 单文件构建、模拟 API、E2E、Android 构建
android/                   # 无 Gradle 的 WebView 壳（Java）
ROADMAP.md                 # 版本路线
```

脚本加载顺序：`core → icons → phone-tools → app → extras → phone → voice → chat → settings → history`。`index.html`、`tools/build-single.mjs`、`sw.js` 三处保持同步。

---

## 测试

```bash
npm test
```

当前快照的测试为 **24 项核心 + 20 项设备工具，共 44 项**。浏览器端到端测试需要本机 Chrome/Edge 与 CDP：

```bash
node tools/e2e.mjs
node tools/e2e-v11.mjs
node tools/e2e-phone.mjs
```

真机测试、构建和签名说明见 [BUILDING.md](BUILDING.md)。

---

## 路线

| 版本 | 内容 |
| --- | --- |
| 1.13e | 当前源码快照：设备工具、无障碍 2–3 步预览、停止/审计、真实 API 最小烟测 |
| 1.14a | 首个与 DSH Go 可比的手机操控基础版：读屏 + 点击/输入/打开应用 + 2–3 步任务、每步确认/停止/验证 |
| 1.14b+ | 任务可靠性、输入/手势、截图/视觉、应用覆盖、后台/悬浮、可复刻能力 |
| 1.15 | 发布收口：签名、权限/隐私、设备矩阵、回归、GitHub Releases/商店政策评估 |

详见 [ROADMAP.md](ROADMAP.md)。

---

## 贡献

欢迎 Issue / PR。提交前请：

1. 运行 `npm test`；
2. 不提交 API Key、keystore、`.android-build/`、APK/idsig、个人设备数据；
3. 涉及手机操控的改动必须说明权限、停止、取消和失败行为；
4. 保持中英文 UI 文案同步（如适用）。

见 [CONTRIBUTING.md](CONTRIBUTING.md)。

---

## 许可

- 代码：[MIT](LICENSE)。
- 图标/截图：见 [ASSETS.md](ASSETS.md)；`assets/icon-source.webp` 为项目自有素材，不自动随 MIT 代码授权。
- DeepSeek、DeepSeek Harness 等名称/标识归各自所有者；本项目为社区非官方客户端。
- 本项目不包含 dsh-Go 的代码或素材。

如果这个项目帮到你，欢迎在 GitHub 点一个 Star。
