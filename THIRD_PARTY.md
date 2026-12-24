# 第三方组件与开源复用说明

| 组件 | 用途 | 来源 | 许可证/备注 |
| --- | --- | --- | --- |
| XTLS/Xray-core | 代理核心 | https://github.com/XTLS/Xray-core | MPL-2.0 |
| 2dust/AndroidLibXrayLite | Android 预编译 AAR `libv2ray.aar`（v26.12.22） | https://github.com/2dust/AndroidLibXrayLite | 以仓库公布许可证为准；内置 Xray-core、geosite.dat、geoip.dat |
| 2dust/v2rayNG | 参考 VpnService、CoreController 生命周期、Xray TUN 配置模板与路由映射思路 | https://github.com/2dust/v2rayNG | GPL-3.0（仅参考架构与公开配置格式，未直接复制其源码文件） |
| SnakeYAML | Clash YAML 解析 | https://bitbucket.org/snakeyaml/snakeyaml | Apache-2.0 |
| gfwlist/gfwlist | gfwlist 规则源 | https://github.com/gfwlist/gfwlist | 规则列表，按其仓库说明使用 |
| v2fly/domain-list-community | geosite 规则源 | https://github.com/v2fly/domain-list-community | 规则列表 |
| io.grpc / OkHttp | 本地 Xray gRPC API 调用 | Maven Central | Apache-2.0 |
| JUnit | 单元测试 | Maven Central | EPL-1.0 |
| org.json | 单元测试 JSON 解析 | Maven Central | JSON License（仅测试） |

## 复用原则

- 仅参考 v2rayNG 的架构模式与公开的 Xray 配置格式，未直接拷贝源码；
- `libv2ray.aar` 作为预编译依赖原样包含，需在发布 APK 时附带其许可证文本；
- 引入新依赖前更新本文件。
