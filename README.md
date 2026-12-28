<p align="center">
  <img src="assets/branding/mochi_app_icon.svg" width="112" alt="Mochi Player 图标">
</p>

<h1 align="center">Mochi Player</h1>

<p align="center">
  你的收藏，你的影院。
</p>

<p align="center"><a href="https://sen-to.github.io/mochi_player/">访问项目网站 ↗</a></p>

<p align="center">
  <a href="https://github.com/sen-to/mochi_player/actions/workflows/windows.yml">
    <img src="https://github.com/sen-to/mochi_player/actions/workflows/windows.yml/badge.svg" alt="Windows CI">
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/license-GPL--3.0--or--later-7A6AB3" alt="GPL-3.0-or-later 许可证">
  </a>
  <img src="https://img.shields.io/badge/platform-macOS%20%7C%20Windows-5B6B8C" alt="支持 macOS 和 Windows">
</p>

Mochi Player 是一款面向 macOS 与 Windows 的媒体库播放器。连接本地与网络存储，让整理、挑选和观看影片更舒服。

支持本地目录、WebDAV 与 SMB 网络共享，扫描并整理视频，使用 TMDB 补全海报、简介、评分、演员和剧集信息，再以首页、海报墙与详情页重新呈现你的收藏。

从挑选影片到继续观看，一切都围绕舒服地看完一部作品：直接播放本地与 WebDAV 媒体，记忆播放进度，并支持多版本文件、音轨与字幕选择。SMB 媒体源可以扫描和浏览，并已接入本地 HTTP 转发播放。Mochi 先专注把个人媒体库的核心体验做好，再逐步加入更具个性的功能。

## 🖼️ 界面预览

![首页](docs/images/screenshots/home.webp)

| 电影 | 媒体详情 |
| --- | --- |
| ![电影库](docs/images/screenshots/movies.webp) | ![媒体详情](docs/images/screenshots/detail.webp) |

| 文件浏览 | 播放 |
| --- | --- |
| ![文件浏览](docs/images/screenshots/file-browser.webp) | ![播放](docs/images/screenshots/playback.webp) |

![设置](docs/images/screenshots/settings.webp)

## ✨ 功能

**媒体库**

- 🎞️ 浏览本地目录、WebDAV 与 SMB 网络共享
- 🗂️ 通过 WebDAV 接入 OpenList / AList 等聚合网盘服务
- 🧹 扫描媒体文件；已有路径不会重复入库，已有元数据不会重复刮削
- 🎬 使用 TMDB 匹配电影、剧集、演员、海报与背景图
- 🔎 浏览电影、剧集、收藏和继续观看内容

**播放**

- ▶️ 播放本地文件与 WebDAV 媒体；SMB 经本地 HTTP 转发接入播放
- 🪟 播放器可开在独立窗口；也可收成小窗（mini 播放器），并支持置顶
- ⏱️ 记忆播放进度，支持多版本文件、音轨与内嵌 / 外挂字幕
- 🔠 可用 Mochi 字幕样式覆盖字幕文件自带的字体与颜色
- ⚡ 播放速度 0.5×–2×、实时缓存速度显示、拖动进度条时的时间预览

**外观**

- 🎨 支持浅色、深色、跟随系统主题与强调色选择
- 🌐 简体中文 / English，可在应用内切换或跟随系统；主窗口与播放器同步

## 🖥️ 支持平台

| 平台 | 状态 |
| --- | --- |
| macOS | 使用官方多视图；[CI 检查与 Release 构建已通过](https://github.com/sen-to/mochi_player/actions/workflows/macos.yml)；产物未公证 |
| Windows | 使用官方多视图；CI 检查与 Release 构建已通过，原生交互已完成人工验收；见下方「下载与安装」 |

## 📥 下载与安装

在 [GitHub Releases](https://github.com/sen-to/mochi_player/releases) 选择对应平台的 ZIP，版本变化见[更新日志](CHANGELOG.md)。

- **macOS** 下载文件名以 `-macOS.zip` 结尾的包，解压后将 Mochi Player 拖入「应用程序」。当前使用临时签名，尚未公证。
- **Windows x64** 下载文件名以 `-Windows-x64.zip` 结尾的包，完整解压后运行 `mochi_player.exe`，保留同目录的 DLL 和 `data`。

若还没有公开版本，可登录 GitHub，在 [macOS CI](https://github.com/sen-to/mochi_player/actions/workflows/macos.yml) 或 [Windows CI](https://github.com/sen-to/mochi_player/actions/workflows/windows.yml) 最近成功运行的 Artifacts 中下载开发构建。产物保留 14 天，macOS 需再解压内层 ZIP。

## 🚀 开始使用

首次使用时，请依次完成以下配置：

1. 在“设置 → 元数据”中填写自己的 TMDB API Key。
2. 如网络环境需要，可开启 TMDB 代理并填写 HTTP 代理地址。
3. 在“设置 → 媒体源”中添加媒体源，支持三种类型：
   - **本地目录**：本机磁盘或已挂载的目录；
   - **WebDAV**：标准 WebDAV 服务，也包括 OpenList / AList 这类以 WebDAV 暴露的聚合网盘（默认端口 5244，路径形如 `/dav/quark`）；
   - **SMB**：局域网内的 SMB / Samba 共享。
4. 扫描媒体源并开始浏览、播放。

后续扫描会重新枚举目录并更新文件属性，保留播放进度和收藏；扫描无读取错误才清理消失的文件。已具备匹配元数据的文件通常跳过 TMDB 请求，显式 ID 变化或缺少元数据时会重新处理。

TMDB Key 由用户自行申请和管理，请不要将自己的 Key 提交到仓库或截图中。

## ⌨️ 快捷键

主窗口：

| 快捷键 | 作用 |
| --- | --- |
| `Cmd/Ctrl + K` | 聚焦搜索框 |
| `Esc` | 取消搜索框焦点（搜索框聚焦时） |

播放器：

| 快捷键 | 作用 |
| --- | --- |
| `Space` / `K` | 播放 / 暂停 |
| `←` / `J` | 后退 10 秒 |
| `→` / `L` | 前进 10 秒 |
| `↑` / `↓` | 音量 +5 / −5 |
| `M` | 静音切换 |
| `F` | 全屏切换 |
| `Esc` | 退出全屏 |
| `C` | 切换字幕轨 |
| `A` | 切换音轨 |

## 🛠️ 从源码运行

项目通过 FVM 固定 Flutter main 的特定提交（见 [`.fvmrc`](.fvmrc)），启用官方实验单引擎多视图 API。SDK 由 FVM 下载，不需要自行编译引擎；项目开关也适用于 Release。选型依据见 [ADR 0001](docs/decisions/0001-multi-window-strategy.md)。

构建前置条件：

- **macOS**：Xcode；最低部署目标为 macOS 12.0（见 `macos/Podfile`）。
- **Windows**：Visual Studio（2019 及以上，推荐 2022），安装时需勾选「使用 C++ 的桌面开发」工作负载。

首次运行前安装 FVM，并下载项目指定的 Flutter SDK。

macOS 推荐用 Homebrew：

```bash
brew install fvm
```

Windows 或其他平台，可以在已有 Dart / Flutter SDK 的前提下用 pub 安装：

```bash
dart pub global activate fvm
```

其他安装方式见 [FVM 官方文档](https://fvm.app/documentation/getting-started/installation)。用 `dart pub global activate` 安装时，`fvm` 可执行文件位于 `~/.pub-cache/bin`（Windows 为 `%LOCALAPPDATA%\Pub\Cache\bin`），需要把它加入 `PATH`。

然后安装 [`.fvmrc`](.fvmrc) 中锁定的 Flutter 版本：

```bash
fvm install
fvm use
```

随后统一通过 `fvm flutter` 执行 Flutter 命令：

```bash
fvm flutter pub get
fvm dart run tool/check_l10n.dart
fvm flutter gen-l10n
fvm flutter run -d macos
```

运行 Windows 版本：

```bash
fvm flutter run -d windows
```

平台构建与排障分别见 [macOS 指南](docs/guides/build-macos.md) 和 [Windows 指南](docs/guides/build-windows.md)。macOS 当前使用 CocoaPods；SPM 设置与迁移条件集中在平台指南中维护。

开始编码先读 [代码组织与新增功能](docs/guides/code-organization.md)，提交前执行以下检查：

```bash
fvm flutter pub get
fvm dart run tool/check_l10n.dart
fvm dart run tool/check_architecture.dart
fvm flutter gen-l10n
fvm dart format lib test tool
fvm flutter analyze --no-fatal-infos
fvm flutter test
```

数据库生成与迁移操作见 [数据模型](docs/architecture/data-model.md#连接schema-与凭据)，文案规则见 [本地化](docs/architecture/localization.md)。

普通构建不需要重新生成 drift 代码。

## 🗂️ 项目结构

```
lib/
├── app/        启动组装、应用生命周期、外壳与路由
├── core/       跨功能的领域模型、基础设施（数据库 / 存储源 / 播放解析）与设计系统
├── features/   按功能划分：home、library、playback、settings
├── l10n/       本地化资源与语言状态
└── main.dart   应用入口，初始化共享服务并创建主视图
test/           与 lib/ 结构对应的单元测试与 Widget 测试
tool/smoke/     原生窗口与播放验证应用
windows/ macos/ 各平台 runner
```

新增代码遵循 [代码组织与新增功能](docs/guides/code-organization.md) 中的骨架与依赖规则，类型命名遵循 [编码指南](docs/guides/code-organization.md#命名约定)。功能界面进入 `ui`；全仓库统一使用 `ui / application / domain / data`，数据库 DO、业务模型及展示 VO 分离，边界转换由 Mapper 负责。手写 Dart 文件开头用中文说明职责与协作边界，不强制补齐空层。

播放通过 `PlaybackEngine` 门面接入，当前唯一实现为 media_kit + libmpv。播放控制、状态订阅、音轨 / 字幕、缓存与硬解设置、视频视图均通过门面；mpv 属性读写集中在后端实现。实施状态和未来直接接 libmpv 的条件见 [播放引擎 ADR](docs/decisions/0002-playback-engine.md)。

窗口采用官方 `WindowManager` / `WindowRegistry`：两个视图共享同一引擎、语言、主题、设置与后台数据库连接，播放器仍是独立窗口。关闭主窗口会保存进度、关闭播放器并退出程序；小窗采用 mini 播放器，系统画中画暂不纳入计划。

## 🔒 数据与隐私

- 媒体库索引、收藏、播放进度和应用设置保存在你的电脑上，无需搭建 Mochi 服务端。
- 影片可以来自本地目录或 WebDAV / SMB 网络存储；访问网络媒体源以及通过 TMDB 获取元数据与海报时需要联网。
- 媒体源账号和密码只用于连接用户配置的 WebDAV 或 SMB 服务。
- 当前版本的媒体源凭据存储在本机应用数据库中，尚未接入系统钥匙串；请不要在不受信任的共享设备上保存高权限账号。
- 启用 TMDB 后，影片名称等用于匹配的信息会发送至用户配置的 TMDB API 地址；海报与背景图会从 TMDB 图片服务下载并缓存。

## 📌 已知限制

- 系统原生文件选择器与菜单的语言受操作系统控制；应用内语言切换不改变媒体文件名、TMDB 元数据语言或字幕语言优先级。
- media_kit 已明确有限维护，两平台播放能力已用真实样片完成人工验收；仍通过播放引擎门面隔离后端，详见 [ADR 0002](docs/decisions/0002-playback-engine.md)。
- TMDB 匹配依赖文件命名质量，少数作品可能需要后续手动处理。
- SMB 播放使用应用内的本地 HTTP 转发，支持字节范围读取，不依赖播放器的 `smb://` 协议，也不整部下载到硬盘；需要时也可在系统中挂载共享，再按本地目录添加播放。
- 关闭媒体库主窗口会先保存进度、关闭播放器并退出整个应用；单独关闭播放器则保留媒体库窗口。希望继续观看时请最小化主窗口。正常清理有超时兜底，超时情况下不保证最后快照完整，见 [多窗口策略 ADR](docs/decisions/0001-multi-window-strategy.md)。

## 🤝 参与贡献

项目展示网站源码位于 [`site/`](site/)，运行 `python3 tool/build_site.py` 组装后，可用 `python3 -m http.server 8765 --bind 127.0.0.1 --directory build/site` 本地预览；网站变更推送到 `master` 后由 GitHub Actions 发布。

欢迎通过 Issue 反馈问题、提出功能建议，或提交 Pull Request。提交前请确保格式化、静态检查和测试均通过。

架构说明、平台构建指南和技术决策记录见[开发者文档](docs/README.md)。

## 🙏 致谢

本产品使用 [TMDB](https://www.themoviedb.org/) API，但未获得 TMDB 的认可或认证。

## 📄 许可证

除另有许可声明的第三方代码与素材外，本项目代码按自由软件基金会发布的 GNU GPL 第 3 版或其后续版本授权（`GPL-3.0-or-later`）。软件不提供任何担保，完整条款见 [LICENSE](LICENSE)。

名称、Logo 与第三方发行版的标识约定见 [品牌使用说明](TRADEMARKS.md)。
