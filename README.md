# Vapk Releases

Vapk 是 Android TV / 手机（卓易通）代理客户端，基于 Xray 核心、Clash 订阅，支持测速评分、稳定性复测、手动选择节点、实际出口 IP/地区检测与后台定时刷新。

本仓库仅用于发布 APK，不包含源码和订阅信息。

## 下载

- 最新版本：[Releases](../../releases/latest)
- 当前支持架构：`arm64-v8a`（64 位手机/卓易通）、`armeabi-v7a`（32 位 Android TV）

## 安装

1. 下载 `.apk` 文件；
2. 手机：通过“卓易通 / 出境易”文件互传或文件管理打开 APK 安装；
3. Android TV：用 `adb install -r vapk-*.apk` 或通过电视端文件管理器安装；
4. 首次启动需授予 Android VPN 权限，然后在“订阅管理”中添加自己的 Clash YAML 订阅；
5. 本 APK 不内置任何订阅链接/节点信息，需要自行准备订阅。

## 功能

- 订阅解析、节点去重、两阶段测速（快速初筛 + 1MB 持续吞吐）与稳定性复测
- 自动选择（速度优先，稳定 + 5 分迟滞热切换）与手动锁定节点
- 节点实际出口 IP/地区检测（连通后自动后台检测，支持一键重新探测）
- DNS FakeDNS + 国内 DNS 直连、QUIC 阻断回落 TCP、规则更新
- 可配置完整刷新间隔（默认 120 分钟）与限额订阅测速预算

## 说明

- Release APK 使用固定 release 证书签名，后续版本可直接覆盖升级，请勿卸载以免丢失订阅设置。
- 第三方组件和许可说明见 [NOTICE.md](NOTICE.md) 与 [THIRD_PARTY.md](THIRD_PARTY.md)。
- 本软件仅供学习/个人合法网络用途使用，请遵守当地法律法规。
