# Vapk Releases

Vapk 是 Android TV / 手机（卓易通）与 Windows 桌面端代理客户端，基于 Xray 核心、Clash 订阅，支持测速评分、稳定性复测、手动选择节点、实际出口 IP/地区检测与后台定时刷新。

本仓库仅用于发布安装包，不包含源码和订阅信息；源码与 Android/Windows 构建流程在同一个私有仓库中维护。

## 下载

- 最新版本：[Releases](../../releases/latest)
- Android（手机/卓易通）：`vapk-<版本>-arm64-armv7-release.apk`（支持 `arm64-v8a` 与 `armeabi-v7a`）
- Windows 10/11 x64：`Vapk-Setup-<版本>-win64.exe`（安装包已内置 JRE 与 Xray，无需另外安装 Java/Python）

## 安装与使用

### Android 手机 / TV

1. 下载 `.apk` 文件；
2. 手机：通过“卓易通 / 出境易”文件互传或文件管理打开 APK 安装；
3. Android TV：用 `adb install -r vapk-*.apk` 或通过电视端文件管理器安装；
4. 首次启动需授予 Android VPN 权限，然后在“订阅管理”中添加自己的 Clash YAML 订阅；
5. 本 APK 不内置任何订阅链接/节点信息，需要自行准备订阅。

### Windows 桌面版

1. 运行 `Vapk-Setup-<版本>-win64.exe`，默认安装到当前用户的 `%LOCALAPPDATA%\Programs\Vapk`，无需管理员权限；
2. 打开后在“订阅管理”添加订阅链接，默认选择“智能分流（推荐）”即可；
3. 本地代理地址：
   - SOCKS5：`127.0.0.1:12808`
   - HTTP：`127.0.0.1:12809`
4. 平时可以让 Chrome 代理插件管理代理；只有偶尔需要本机程序跟随系统代理时，才在首页打开“设为 Windows 系统代理”开关，关闭或退出时会自动恢复原设置；
5. 关闭窗口默认最小化到托盘，可在托盘菜单退出。

## 功能

- 订阅解析、节点去重、两阶段测速（快速初筛 + 1MB 持续吞吐）与稳定性复测
- 首次安装先快速找到可用节点立即连接，再后台完整测速并热切换到更优节点
- 自动选择（速度优先，稳定 + 5 分迟滞热切换）与手动锁定节点
- 节点实际出口 IP/地区检测（Android，连通后自动后台检测，支持一键重新探测）
- DNS FakeDNS + 国内 DNS 直连、QUIC 阻断回落 TCP、规则更新
- 可配置完整刷新间隔（默认 120 分钟）与限额订阅测速预算

## 说明

- APK 使用固定 release 证书签名，后续版本可直接覆盖升级，请勿卸载以免丢失订阅设置。
- Windows 数据目录为 `%APPDATA%\Vapk`，卸载不会自动删除订阅配置。
- 第三方组件和许可说明见 [NOTICE.md](NOTICE.md) 与 [THIRD_PARTY.md](THIRD_PARTY.md)。
- 本软件仅供学习/个人合法网络用途使用，请遵守当地法律法规。
