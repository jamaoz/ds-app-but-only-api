# 构建与测试

## 环境

- Node.js **18+**
- 浏览器（Chrome / Edge）用于 PWA 与 E2E
- Android 构建：JDK **17**、Android SDK **Build-Tools 34.0.0**、**Platform 34**（`android.jar`）
- Android 签名：你自己的 keystore（本仓库不包含私钥）

仓库本身没有 npm 依赖；`package.json` 只包含脚本。

---

## Web / PWA

```bash
# 单元测试：核心 + 设备工具
npm test

# 单文件离线版 -> deepseek-mobile.html
npm run build

# 本地静态服务器
node server.mjs --port 8080 --open
# 手机同一 Wi-Fi 打开终端打印的局域网地址
```

### 浏览器 E2E（可选）

需要启动本机静态服务器、模拟 API，以及一个可连接 CDP 的 Chrome/Edge：

```bash
node server.mjs --port 8080 --host 127.0.0.1
node tools/mock-server.mjs

# 另开终端，示例：
msedge --headless=new --remote-debugging-port=9222 --user-data-dir=%TEMP%\dsm-edge about:blank

node tools/e2e.mjs
node tools/e2e-v11.mjs
node tools/e2e-phone.mjs
```

E2E 使用 mock API，不消耗真实 DeepSeek 额度。测试会写 `screenshots/` 或 `SHOT_DIR`。

---

## Android APK

### 1. 准备工具链

把以下内容放到 `.android-build/`（或通过参数/环境变量指定）：

```text
.android-build/
├── jdk/jdk-17.x/                 # JDK 17
├── bt/android-14/                # Build-Tools 34.0.0
└── plat/android-34/android.jar   # Platform 34
```

### 2. 生成你自己的签名密钥

不要使用或提交别人的私钥。示例：

```bash
keytool -genkeypair -v \
  -keystore my-release.jks \
  -alias myalias \
  -keyalg RSA -keysize 2048 -validity 10000
```

保存在仓库外，并在构建时通过环境变量提供：

```powershell
$env:DSM_KEYSTORE = "C:\path\my-release.jks"
$env:DSM_KEYSTORE_PASS = "你的密码"
$env:DSM_KEY_ALIAS = "myalias"
# 可选；不填则使用 DSM_KEYSTORE_PASS
$env:DSM_KEY_PASS = "你的密码"
```

### 3. 构建

先构建单文件页面（APK 会把它作为 `res/raw` 兜底并打包网页资源）：

```bash
npm run build
```

然后：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File tools/build-apk.ps1
```

也可以显式传参：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File tools/build-apk.ps1 `
  -JdkPath "C:\path\to\jdk-17" `
  -BuildToolsPath "C:\path\to\build-tools\34.0.0" `
  -AndroidJarPath "C:\path\to\platforms\android-34\android.jar" `
  -KeystorePath "C:\path\my-release.jks" `
  -KeystoreAlias "myalias" `
  -KeystorePassword "你的密码"
```

产物：`DeepSeek-Mobile-<version>.apk`。

### 4. 测试包

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File tools/build-apk.ps1 -TestBuild
```

测试包使用独立包名 `com.deepseek.mobile.test`、独立数据、可调试 WebView；不要发布测试包。

### 5. 安装与升级

- 同一把 keystore 签名才能覆盖安装升级；换 key 只能卸载重装。
- 本仓库不提供 APK；请自行构建并签名。
- `targetSdk 28` 是为了兼容旧 WebView；修改 targetSdk/权限/服务前必须真机回归。
- Android 14+ 的“获取画面”需要系统 MediaProjection 授权；无障碍需要用户在系统设置里主动开启。

---

## 测试清单

提交前至少：

- [ ] `npm test` 全绿
- [ ] PWA 在手机宽度下不横向溢出
- [ ] Android 正式包可覆盖安装且保留数据（如适用）
- [ ] 手机操控改动：确认、取消、停止、超时、离开页面、锁屏、权限关闭
- [ ] 不在仓库中出现 API Key、keystore、密码、个人设备日志

遇到构建/签名问题，先检查 `JAVA_HOME`、`apksigner`、Manifest 版本和 assets 分隔符；源码注释和 `android/README.md` 里有历史坑说明。
