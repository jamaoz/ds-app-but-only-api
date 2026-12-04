# 开源介绍短稿

> 可用于 GitHub 仓库简介、Release 说明或社区发帖；详细文档见 [README.md](README.md)。

**DeepSeek 手机版**是一个为手机屏幕重新设计的非官方 DeepSeek 客户端：PWA 可直接在浏览器使用，另有一个零 Gradle 的 Android WebView 壳；使用你自己的 DeepSeek API Key，没有后端，对话和设置只保存在本机。

它不只是聊天框：支持流式对话、深度思考、联网搜索、图片/文件、语音输入与朗读、Markdown/公式、历史记录、分享卡片与离线回放；Android 版还提供系统设备操作（闹钟、日程、地图、分享、打开常用应用），以及一个**实验性手机操控预览**——读取当前页面、按步骤点击/输入/滑动，每一步原生确认、可停止、可审计。

**当前状态**：1.13e 源码快照（开发构建）。手机操控是技术预览，不是完整 DSH Go 替代；首个基础版按路线图在 1.14a 推进，1.15 做发布收口。

**安全边界**：不包含 shell/root/Shizuku/ADB 基础能力，不自动操作支付/密码/验证码；无障碍与屏幕捕获均需用户主动授权；每步确认、离开/超时/锁屏取消。

**技术**：纯前端 classic scripts + Service Worker（PWA）+ Java WebView 壳（无 Gradle、无运行时 npm 依赖）；核心/设备工具共 44 项测试；构建与测试命令见 [BUILDING.md](BUILDING.md)。

**许可**：代码 MIT；图标/截图与商标见 [ASSETS.md](ASSETS.md)。本项目与 DeepSeek 官方无隶属关系。

如果它帮到你，欢迎 Star、Issue 或 PR。
