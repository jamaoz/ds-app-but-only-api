# 贡献指南

感谢参与。这个项目是个人向的移动端 DeepSeek 客户端，优先保证**稳定、可回退、权限透明**。

## 开发前

```bash
npm test
npm run build
node server.mjs --port 8080 --open
```

- 不要提交 API Key、keystore、`.android-build/`、`android/build*/`、APK/idsig、个人设备日志。
- 涉及 Android 权限/无障碍/截图/通知的改动，请在 PR 中写明：申请什么权限、何时触发、用户如何拒绝/停止、失败如何回退。
- 手机操控相关改动必须有真机证据；mock E2E 只能证明契约，不能证明系统行为。
- 中英文 UI 文案保持同步；新增设置项要写清楚默认值和隐私影响。

## 代码风格

- 前端是无构建的 classic script：保持 `window.DS` 命名空间和现有脚本加载顺序。
- 不引入不必要的依赖；本项目刻意保持零 npm 运行时依赖。
- 新增文件要同步 `index.html`、`tools/build-single.mjs`、`sw.js`（PWA 离线清单）。
- 不修改生成物（`deepseek-mobile.html`、`android/assets/www/`、`android/res/raw/`）来修源码。

## 测试

- `npm test`（核心 + 设备工具）
- 浏览器 E2E：`tools/e2e.mjs`、`tools/e2e-v11.mjs`、`tools/e2e-phone.mjs`
- Android 构建/安装/签名按 `BUILDING.md`
- 手机操控改动需覆盖：确认、取消、停止、超时、离开页面、锁屏、权限关闭

## 提交 PR

- 说明动机、改动范围、测试命令和实际结果。
- 截图/日志请打码；不要包含真实 API Key、手机号、聊天隐私。
- 不要顺手重构无关文件；一个 PR 尽量只做一件事。
- 对高风险手机操控能力，默认采用最小权限、显式确认和可回退设计。

## 许可

提交即表示你同意以本仓库的 MIT 许可发布代码；第三方素材需单独确认授权（见 `ASSETS.md`）。
