# Alice 听写 🐰

> "Down the rabbit-hole of words."

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Flutter](https://img.shields.io/badge/Flutter-3.47-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Website](https://img.shields.io/badge/官网-alice.wenfu.dev-E5397B)](https://alice.wenfu.dev)

英文单词听写应用，Flutter 实现，支持 Android / iOS / macOS / Web。

官网与下载：**<https://alice.wenfu.dev>**

> 0.6.3 之前的版本是 Expo / React Native 实现，仍在 `main` 分支。
> 本分支是 Flutter 重写；迁移那一刻的 RN 快照打了 tag `rn-final`，记录见
> [`docs/migration-from-expo.md`](docs/migration-from-expo.md)。

## 截图

|                          首页                          |                           词库                            |                        听写                         |                         完成                         |
| :----------------------------------------------------: | :-------------------------------------------------------: | :-------------------------------------------------: | :--------------------------------------------------: |
| ![首页：单词列表与拍照识词](docs/screenshots/home.png) | ![词库：内置教材词表与搜索](docs/screenshots/library.png) | ![听写：怀表倒计时](docs/screenshots/dictation.png) | ![完成：成绩单与错词本](docs/screenshots/finish.png) |

## 功能

- 从别的应用「分享」一段文字过来直接成词表（Android；单行带逗号/顿号会自动拆行）
- 粘贴英文单词列表 / 拍照或相册 OCR 识别（选图后可裁切、旋转；内置智谱 GLM-4V Flash；支持自定义 OCR 服务商；Web 版需自备 API Key）
- 发音源可选：微软 Edge 朗读（默认，免费免配置，中英文都自然）、有道词典发音或自定义 OpenAI 兼容大模型 TTS（如小米 MiMo）
- 可选在两遍单词之间朗读中文释义（单词 → 释义 → 单词）
- 识别模型：免费内置（GLM-4V Flash）无限使用，也可改用自定义 OCR 服务
- 识别有 60s 超时，进行中点顶栏的进度胶囊即可取消
- AI 识图可能存在误差，识别入口均有提示
- 内置教材词库：中考 1600、高考 3500、人教 / 外研 / 闽教版单元词表，支持搜索；词表卡片或词库抽屉里可以「存入词库」，自建词表单独放在「我的词库」，和正在编辑的草稿、上一次听写分开
- 乱序听写结束后，首页多出「上次听写」：按当时播出的单词顺序排，用来对答案；「当前词表」仍是打乱前的原文，两份互不覆盖
- 可调间隔、自动播放下一个；听写中可随时重听当前词（点表盘或按「重听」）
- 听写中直接调语速与「朗读中文释义」，不必退出去设置页
- 全程屏幕常亮 —— 手机放桌上写字时不会息屏
- 切后台、来电、拔耳机都会自动暂停，回来接着听，不会白读几个词
- 发音源整体失灵时会停下来说明，不会静音空转
- 键盘操作：空格暂停 · ← → 切词 · R 重听 · M 标错词 · Esc 退出
- 显示 / 隐藏当前单词，词性与释义提示
- 标记错词，本地持久化；错词本在首页菜单里可查看、划词、导出、直接开听
- 完成页给出本轮成绩（单词 / 错词 / 正确率 / 用时）并列出错了哪几个，点错词即可听发音、看释义
- 词表左滑或点 ✕ 删词，删词与清空都可撤销；历史与收藏支持搜索
- 亮色 / 暗色 / 跟随系统主题；提示音与触感反馈各自可关

## 技术栈

- **Flutter** — 跨平台应用，仓库根目录就是 Flutter 工程
- **Edge 朗读 / 有道发音 mp3 / OpenAI 兼容大模型 TTS / 系统 TTS** — 多级发音源，逐级兜底并本地缓存
- **智谱 GLM-4V** — 视觉 OCR 识别
- **Vite + React + Tailwind CSS** — 官网（`website/` 子包）

## 快速开始

```bash
git clone https://github.com/vvenv/alice.git
cd alice
cp .env.example .env   # 填入自己的密钥（见下方「配置」）

flutter pub get
./do.sh                    # 交互菜单：运行 / 测试 / 安装 / 发版…
# 或直跑：
./do.sh run                # flutter run
./do.sh run --chrome       # Web
./do.sh doctor             # 环境自检
```

官网本地开发：

```bash
pnpm install
pnpm --filter website dev
```

底层命令仍可直接用（`do.sh` 只是薄封装）：

```bash
flutter run
flutter run -d chrome
```

## 提交前检查

```bash
./do.sh test --lint          # analyze + test + pnpm lint
# 或：
flutter analyze              # 0 issue
flutter test                 # 190 个用例
pnpm lint                    # scripts/ 的 TypeScript
pnpm --filter website check
```

## 配置

敏感配置放在 gitignored 的 `.env` 中（模板见 [`.env.example`](.env.example)）：

| 环境变量            | 说明                                                                | 必填                                |
| ------------------- | ------------------------------------------------------------------- | ----------------------------------- |
| `ZHIPU_API_KEY`     | 智谱 API Key（OCR 拍照识词），[申请地址](https://open.bigmodel.cn/) | Android / iOS OCR 需要；Web 不注入 |

自定义发音服务的接口地址与密钥由用户在应用内填写（设置 → 声音 → 发音源），
存在设备本地，不进构建产物。
| `DEPLOY_SERVER`     | 发布脚本的部署目标（`user@host`）                                   | 仅发版需要                          |
| `DEPLOY_REMOTE_DIR` | 服务器上的站点目录                                                  | 仅发版需要                          |
| `R2_*` / `CLOUDFLARE_*` | APK / 截图上传用的 Cloudflare R2 配置                           | 仅发版需要                          |

`ZHIPU_API_KEY` 走 Dart 的编译期常量，不进仓库：

```bash
flutter build apk --release --dart-define=ZHIPU_API_KEY=xxx
```

**Web 构建绝不要传这个参数** —— Web 产物是公开 JS，内嵌共享密钥等于把它发出去。
Web 上 OCR 由用户在设置里自备 API Key。`lib/services/config.dart` 里还有
`ZHIPU_BASE_URL` 这个可选的编译期常量，有默认值。

## 发版

推荐走 `./do.sh`（会提示选版本，再调下面的脚本）：

```bash
./do.sh release              # 交互选 keep / patch / minor / major
./do.sh release patch        # 升 patch 后发版
./do.sh website              # 落地页 + /app/
./do.sh webapp               # 仅 /app/
./do.sh screenshots          # docs/screenshots/ → R2，并改写 site.ts 里的截图 URL
```

官网截图放在 R2 上，文件名带内容哈希（缓存一年）。`./do.sh website` 和 Android
发版在构建官网前都会核对 `site.ts` 是否指向当前截图；换了截图还没上传时，终端里会
问一句要不要先传，非交互运行则直接报错退出。

### Android

```bash
pnpm release:android           # 保持当前版本发版
pnpm release:android patch     # 0.7.2 → 0.7.3
pnpm release:android minor     # 0.7.2 → 0.8.0
pnpm release:android major     # 0.7.2 → 1.0.0
pnpm release:android 0.7.0     # 指定版本号
```

流程：可选升版 → `flutter build apk --release --split-per-abi --target-platform android-arm64` → 上传 **arm64-v8a** 到 Cloudflare R2 → 更新官网下载链接 → 构建并 rsync 部署官网。
详见 [`scripts/release.sh`](scripts/release.sh)。没有 `android/key.properties` 时会警告并继续用 debug 签名。

发版同时会写 `website/public/version.json`（随官网部署到 `/version.json`）。已装的 App 启动时读它，
versionCode 比本机新就弹更新提示（设置 → 关于 → 检查更新 可手动查）。提示框里点「下载更新」
会在应用内拉 APK 并调起系统安装器（需允许「安装未知应用」）。更新说明来自
`RELEASE_NOTES` 环境变量，没设时终端里会问一句，可留空。只有升了版本才会触发提示。

`version.json` 的 `build` 是打出来的 APK 真实 `versionCode`（`aapt dump badging`），
不是 `pubspec` 里的裸 `+N`：`--split-per-abi` 会给 arm64-v8a 加上 `ABI_VERSION * 1000`
（arm64 → +2000），手机上 `PackageInfo.buildNumber` 看到的也是这个数。发版脚本从 APK
读完再写进清单，避免再次出现「有新版却提示已是最新」。

版本号只有 `pubspec.yaml` 里 `version: 0.7.2+14` 这一处，
`versionName` / `versionCode` 与 iOS 的 `MARKETING_VERSION` /
`CURRENT_PROJECT_VERSION` 都由 Flutter 从它派生。versionCode 只增不减 ——
Android 拒绝安装比机器上现有版本低的 versionCode。

### 官网 + Web 应用

```bash
pnpm release:website                   # 落地页 + /app/（推荐）
pnpm release:website -- --skip-webapp  # 仅落地页
pnpm release:webapp                    # 仅更新 /app/
```

两者无先后顺序要求：落地页 rsync 只排除 `app/`，不会互相覆盖。APK 托管在
Cloudflare R2，不经过部署服务器。Web 应用入口：<https://alice.wenfu.dev/app/>。

### 出包自检

APK 出来之后按这几项核一遍 —— `release.sh` 会自动做第一项，其余建议手工看一眼：

```bash
aapt2 dump badging build/app/outputs/flutter-apk/app-release.apk | head
```

- **启动 Activity 在 `classes.dex` 里**。manifest 写的是相对类名 `.MainActivity`，
  它按 gradle 的 namespace 解析。如果 Kotlin 源码的包名对不上，编译期毫无征兆，
  R8 还会把这个「没人引用」的类删掉，装到手机上必然闪退。0.6.2 就栽在这里。
- 包名 `dev.wenfu.alice`、应用名「Alice 听写」、版本号与 `pubspec.yaml` 一致
- 六个权限齐全：INTERNET / CAMERA / RECORD_AUDIO / MODIFY_AUDIO_SETTINGS /
  FOREGROUND_SERVICE / FOREGROUND_SERVICE_MEDIA_PLAYBACK
- 分享意图在合并后的 manifest 里（`aapt2 dump xmltree --file AndroidManifest.xml <apk> | grep SEND`）——
  少了它，别的应用的分享菜单里就没有 Alice
- 图标是 Alice 的怀表，不是 Flutter 的蓝色 F

体积构成里最大的两块是两个思源宋体（各 14.1 MB，Flutter 只对图标字体做
tree-shaking，正文字体不裁剪）和原生库。发版只打 arm64，官网也只挂这一个：

```bash
flutter build apk --release --split-per-abi --target-platform android-arm64
```

## 项目结构

```
├── lib/                    # 应用源码
│   ├── main.dart           # 入口
│   ├── screens/            # 首页、听写、设置
│   ├── widgets/            # UI 组件
│   ├── state/              # ChangeNotifier 控制器
│   ├── services/           # 存储、词典、TTS、OCR、老数据迁移
│   ├── models/             # 数据模型
│   └── theme/              # 配色与设计 token
├── test/                   # 单元 + widget 测试，golden/ 是行为基线
├── android/ ios/ macos/ web/  # 平台目录，由 scripts/bootstrap.sh 生成并配置
├── assets/
│   ├── data/               # library.json、ecdict-meta.json（生成物，打进包）
│   ├── fonts/ sounds/      # 打进包
│   └── icons/              # 图标源文件，不打进包
├── data/                   # 内置词库源文件（教材单元 / 中高考词表）
├── scripts/                # 平台脚手架、图标、词库词典生成、发版
├── docs/                   # 截图与迁移记录
└── website/                # 官网（Vite + React + Tailwind）
```

## 数据与资源

`assets/data/` 下两个 JSON 都是生成物，别手改：

```bash
pnpm data:check      # 校验 data/ 的行格式
pnpm data:gen        # data/**/*.txt        → assets/data/library.json（290 条词表）
pnpm dict:build      # ECDICT（首次会下载）  → assets/data/ecdict-meta.json
pnpm fonts:subset    # 全量思源宋体 → assets/fonts/web/（仅 Web 发版替换用）
```

`pnpm fonts:subset` 需要 `fonttools`（`pip install fonttools`）。Android / iOS 仍打全量 TTF；Web 发版脚本会在 `flutter build web` 之后用子集覆盖产物里的同名文件。

词表的行格式是 `word | pos | meaning`，1 列或 3 列（全角 `｜` 也认），只有 word
必填。改了 `data/` 一定要重新生成并一起提交 —— CI 有一个 job 同时跑格式校验和
一致性比对。
（Expo 时代这一步是 `data/ → src/lib/library.ts → 导出 JSON` 两跳，中间那份
漏更新过一次，4 个词表的词性标注错了一整个版本。现在直接一跳到 JSON。）

应用图标由 `assets/icons/` 里的源图生成，三个平台整套：

```bash
pnpm icons:build     # 需要 Pillow
```

平台目录（`android/`、`ios/`、`macos/`、`web/`）需要重新生成时走 bootstrap，**不要**直接跑
`flutter create` —— 包名、权限、应用名、图标都得再写回去：

```bash
bash scripts/bootstrap.sh   # 幂等
```

## 已知缺口

按重要性排序。

### 1. iOS 从没跑过；音频链路只在真机上能验 ⚠️

Web 产物在浏览器里手动走过完整流程（首页 → 设置 → 听写 → 完成，深浅色都看
了）。Android 装到真机上过：0.6.2 一启动就闪退（启动 Activity 被 R8 删了），
0.6.3 起动得来，但两遍发音的第一遍会被截掉尾音（`playerStateStream` 会把上一次
的 `completed` 重放给新订阅者）。两个都修了。
**iOS 一次都没构建、更没装过。**

原生侧仍然只能靠真机验证的：TTS 发音与语速、自定义发音服务、音频会话
（静音键 / 后台播放）、拍照与相册 OCR、老数据迁移。这些在 Web 上要么是空实现
要么走不到，测试环境里插件直接抛 MissingPluginException。

### 2. Edge / 自定义发音服务在 Web 上不可用

`lib/services/tts_config.dart` 配的 OpenAI 兼容 TTS 需要把生成的音频落盘，
而 Web 端的缓存实现是空操作，所以 Web 一律走系统 TTS。Expo 版在 Web 上用
blob URL 顶了一下，这边没跟 —— 为一个次要目标改缓存接口形状不划算。

Edge 发音在 Web 上还多一层拦路：浏览器不允许自定义 WebSocket 握手的
Origin / User-Agent，而那正是服务端要校验的，所以 `tts_edge_noop.dart`
在 Web 上直接报「不支持」，发音回落有道 / 系统 TTS。

### 3. Edge 发音走的是非官方端点

`lib/services/tts_edge_api.dart` 对接的是 Edge 浏览器「大声朗读」用的
WebSocket 接口：免费、不需要账号，但没有公开文档、没有 SLA。微软改了握手
要求（比如 2024 年底加的 `Sec-MS-GEC` 令牌、以及会被校验的 Chromium 版本号）
这条路就会整条失效 —— 所以调用方永远保留回落：Edge → 有道 → 系统 TTS，
协议细节也全部钉进了 `test/tts_edge_test.dart`。

### 4. TTS 语速需要真机校准

`lib/services/tts.dart` 的 `_normalizedRate()` 把用户的 0.5–1.5 区间映射到各
平台：iOS 走 `AVSpeechUtterance` 的 0..1，Android 走
`TextToSpeech.setSpeechRate` 的 1.0 = 正常。这组映射是按文档推的，没在真机上
听过。听写页底部现在有语速入口（改动下一个词生效），校准时不用来回退页面。

### 5. iOS 没有「分享到 Alice」

Android 侧靠 manifest 的 `ACTION_SEND` intent-filter + `MainActivity.kt` 接收，
逻辑很薄。iOS 要一个独立的 Share Extension（自己的 target、App Group、
签名配置），是另一件事，没做 —— `lib/services/share_intake.dart` 在 iOS 上
拿不到通道，当作没有分享。

### 6. 包名

`scripts/bootstrap.sh` 把 applicationId / bundleIdentifier 固定成
`dev.wenfu.alice`。旧包名 `com.vvenv.alice` 已弃用，新包装上后是另一个应用沙箱。

### 7. 正式签名要本地 keystore

`android/app/build.gradle.kts` 在存在 `android/key.properties` 时用正式签名，否则 release 仍走 debug 签名（方便 `flutter run --release`）。`pnpm release:android` 只打并上传 arm64-v8a。上架商店之前请在本机放好 keystore 与 `key.properties`（均已 gitignore）。

macOS 走 Mac App Store：bundle id `dev.wenfu.alice`，沙盒 + 网络客户端 / 相机 / 用户自选文件。本机调试：`flutter run -d macos --dart-define=ZHIPU_API_KEY=...`。提交需要 Apple Distribution 证书和 App Store Connect 里的 Mac 应用记录；Developer ID 证书只能做商店外分发。隐私政策页：`https://alice.wenfu.dev/privacy/`。

## 环境相关的坑（本机踩过，换机器不一定有）

1. **Gradle 依赖拉不动**。到 Maven Central / dl.google.com 的连接会「建立成功但
   零字节」地挂死。已在 `android/build.gradle.kts`、`android/settings.gradle.kts`
   配好阿里云镜像（官方源兜底），`android/gradle.properties` 里加了 HTTP 超时
   让挂死连接快速失败重试。Flutter SDK 自带的 gradle composite build 把仓库硬写死
   且设了 `FAIL_ON_PROJECT_REPOS`，项目侧覆盖不了，只能改 SDK 里的
   `flutter_tools/gradle/settings.gradle.kts`（同目录留了 `.orig` 备份）。

2. **NDK 反复重下 1 GB**。`flutter.ndkVersion` 指向 28.2.13676358，而本机那份是
   中断下载留下的空目录，AGP 每次判定未安装。已把 ndkVersion 钉到本机完整安装的
   27.1.12297006 —— app 模块和所有插件子模块都要钉（`jni` 这类插件自己声明
   `ndkVersion flutter.ndkVersion`），根 `build.gradle.kts` 里的 hook 必须注册在
   `evaluationDependsOn(":app")` **之前**，否则抛 already evaluated。

3. **`gen_snapshot` 被 macOS 杀掉并删除**。手动 curl 下载 SDK zip 会让整个 SDK 带上
   `com.apple.quarantine`，Gatekeeper 对未签名可执行文件先 SIGKILL（表现为
   `AOT snapshotter exited with code -9`）再移除文件。解法：
   `xattr -dr com.apple.quarantine <flutter-sdk>` 然后 `flutter precache --force --android`
   把被删的产物补回来。用 `brew install --cask flutter` 正常安装不会有这问题。

4. **Web 上的中文字体**。CanvasKit 够不着系统字体，默认字族只有 Roboto。引擎
   「缺字就去 fonts.gstatic.com 下 Noto」的兜底会被应用自己注册的思源宋体骗过 ——
   判定已覆盖便不下载，而它又不在默认字族的兜底链里，结果中文全是豆腐块
   （何况 gstatic 国内也拉不到）。`lib/main.dart` 的 Web 分支显式写了
   `fontFamily: 'Roboto'` + `fontFamilyFallback: [NotoSerifSC]` ——
   **两个都要写**，只给 fallback 不给 family 不生效。原生不加，否则正文中文
   会变成衬线。

## 贡献

欢迎 Issue 和 PR！请先阅读 [贡献指南](CONTRIBUTING.md)。

## 许可证

[MIT](LICENSE) © 2026 wenfu.dev
