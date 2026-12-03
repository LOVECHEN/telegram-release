# telegram-release

Telegram 全客户端官方安装包镜像 · Automated mirror of official Telegram installers (macOS / Desktop / Android).

自动从各**官方源**拉取**未经修改的官方原版**安装包，归档到 GitHub Releases，每 6 小时检查一次，有新版本自动发布。Telegram 官方有多个各自独立、版本号互不相干的客户端，本仓库按 **tag 前缀分轨**：

| 轨(tag 前缀) | 客户端 | 平台 |
|---|---|---|
| `mac-*` | Telegram for macOS（Swift，`ru.keepcoder.Telegram`，稳定版） | macOS |
| `mac-beta-*` | Telegram for macOS Beta（Swift，测试通道，标 pre-release） | macOS |
| `desktop-*` | Telegram Desktop（tdesktop，C++/Qt） | Windows x64/x86/arm · macOS(Qt) · Linux |
| `android-*` | Telegram for Android（`org.telegram.messenger`） | Android APK |

> iOS 是 App Store 独占，无法镜像。

## 下载

到 **[Releases](../../releases)** 按前缀找对应平台，或看 **[Latest](../../releases/latest)**（指向最新 macOS 版）。每个 Release 均附 `SHA256SUMS.txt` 校验和。

- **macOS**：`mac-*` 稳定版、`mac-beta-*` 测试通道（标 pre-release，不占 Latest）
- **Desktop**：`desktop-*`，覆盖 Windows / macOS / Linux
- **Android**：`android-*` APK
