# Clash Sing

[English](README.md) | 中文简体

一个基于 Flutter 开发、集成 [sing-box](https://github.com/SagerNet/sing-box) 内核的高性能跨平台代理客户端，支持 sing-box、Clash、V2Ray 订阅。

[![Release](https://img.shields.io/github/v/release/clash-sing/clash-sing)](https://github.com/clash-sing/clash-sing/releases)
[![License](https://img.shields.io/github/license/clash-sing/clash-sing)](LICENSE)

## 🌟 特性

- **高性能内核**: 由 `sing-box`（1.14.4）强力驱动，提供极致的性能和稳定性。
- **自研核心插件**: 采用自研的 [flutter_sing_box](https://github.com/clash-sing/flutter_sing_box) 插件，实现 Flutter 与 sing-box 内核的高效通信。
- **订阅兼容**: 支持 sing-box、Clash、V2Ray 订阅的导入与转换，并支持按订阅的更新周期自动更新、连接前订阅新鲜度检查、按订阅覆盖 User-Agent / 测试 URL / 证书校验，以及「全局 + 本订阅」两层附加规则。
- **Android TV 适配（Beta）**: 手机与 Android TV 共用同一 APK，运行时自动识别设备形态切换 TV 界面，支持遥控器 D-pad 操作与局域网 Web 导入订阅（扫码或链接推送）；TV 界面当前为预览版，持续完善中。
- **Android 17 适配**: Android 17 及以上隧道改用 gvisor 协议栈，避免连接后 TCP 超时导致网页打不开；新增「本地网络」权限运行时申请，授权后可正常访问路由器、NAS 等局域网设备。
- **桌面体验**: Windows 端提供桌面专属布局——侧栏导航、实时网速曲线、托盘内连接 / 断开与出站模式切换、键盘快捷键、节点与日志搜索、右键复制；并支持系统托盘常驻、开机自启与系统代理管理。单一安装包同时支持 amd64 与 arm64 设备（arm64 上内核与系统服务原生运行）。
- **现代 UI**: 手机端与 Windows 桌面端界面全面重做——手机端为一屏控制台 + 全局电源键，Windows 端为侧栏布局 + 实时网速曲线；采用 Flutter 开发，支持响应式布局、Material 3、深色模式与动态色彩。
- **状态管理**: 使用 flutter_bloc + get_it 进行可预测、可测试的状态管理。
- **持久化存储**: 订阅、按订阅设置与附加规则使用 SQLite（drift）存储，偏好设置继续使用 MMKV 提供毫秒级存取。

## 📱 平台支持

目前项目处于活跃开发阶段，平台支持进度如下：

| 平台                 | 状态        | 备注                                                             |
| :------------------- | :---------- | :--------------------------------------------------------------- |
| **Android**    | ✅ 已支持   | 提供通用版本及分架构版本 (arm64/v7a/x64)                         |
| **Android TV** | 🧪 Beta     | 与手机共用同一 APK，运行时自动切换 TV 界面（预览版，持续完善中） |
| **Windows**    | ✅ 已支持   | 单一 x64 安装包通吃 amd64 与 arm64 设备（arm64 上内核原生运行）  |
| **macOS**      | ☐️ 开发中 | 计划支持                                                         |
| **iOS**        | ☐️ 计划中 | 待适配                                                           |
| **Linux**      | ☐️ 计划中 | 待适配                                                           |

Android（含 Android TV）与 Windows 端均已支持 sing-box、Clash、V2Ray 订阅。

## 🚀 下载安装

您可以前往 [Releases 页面](https://github.com/clash-sing/clash-sing/releases) 下载最新的安装包。

- **Android**（Android 8.0+；各架构安装包均同时适配手机与 Android TV，TV 设备上启动后自动进入 TV 界面；TV 界面当前为 Beta 预览版）:
  - `universal`: 包含 64 位架构（arm64/x86_64），体积较大，适合绝大多数现代设备。
  - `arm64-v8a`: 推荐版本，适用于现代绝大多数 64 位安卓手机。
  - `armeabi-v7a`: 适用于旧款 32 位安卓设备及电视盒子。
  - `x86_64`: 适用于安卓模拟器或部分平板。
- **Windows**:
  - `x64`: 适用于 amd64 与 arm64 Windows 的安装包——arm64 设备（如骁龙笔记本）上应用 UI 由 Windows 内置的 x64 模拟层运行，而 sing-box 内核与系统服务以原生 arm64 运行；覆盖安装即可完成升级。

## 🛠️ 架构概览

- **Core**: 集成 [flutter_sing_box](https://github.com/clash-sing/flutter_sing_box) 插件进行内核通信。
- **Logic**: 使用 `flutter_bloc` + `get_it` 处理业务逻辑与状态订阅。
- **Data**: 使用 SQLite（`drift`）存储订阅、按订阅设置与附加规则；`MMKV` 存储偏好设置；配置文件保存在文件系统。
- **Theme**: 完善的 Material 3 主题支持，包括深色模式和动态色彩适配。

## 🤝 贡献

欢迎通过 Issue 提交反馈，或提交 Pull Request 贡献代码。

## 📄 开源协议

本项目采用 [MIT License](LICENSE) 开源。

---

**免责声明**: 本工具仅供学习和研究使用，请在遵守当地法律法规的前提下使用。
