# SS-Rule

## Mihomo 配置

[Clash_Bandwagon.yaml](https://raw.githubusercontent.com/BestRailgun/SS-Rule/main/Clash/Profile/Clash_Bandwagon.yaml) 使用远程规则集，更新间隔为 24 小时。建议使用 Mihomo v1.19.35 或兼容版本。公开配置没有节点凭据，请在本地添加节点或私有订阅。`Proxy` 按名称匹配 `bandwagon-vless`、`bandwagon-trojan`、`bandwagon-hysteria2`，没有匹配节点时拒绝代理流量。不要直接用公开配置覆盖私有节点。

国内域名和节点域名使用系统 DNS，默认 DoH 通过 `Proxy` 连接。Apple 使用 MetaCubeX，YouTube 归 `GlobalMedia`，GoogleFCM 保留独立策略组。旧配置请迁移到下方两份个人规则和公共 Apple、Steam 规则。

## 订阅转换

`Clash/Configs/` 存放订阅转换器读取的 `custom.ini`、`flowercloud.ini` 和 `mun.ini`。保留原路径，更新前检查规则 URL、转换器是否支持 `clash-domain:` 以及目标策略组是否存在。

## 个人规则

`Clash/Rulesets/` 仅维护个人例外与公共库的缺失项：

- [Direct.list](Clash/Rulesets/Direct.list)：强制直连，包括飞牛远程转发域名和子域名。
- [Ezios.list](Clash/Rulesets/Ezios.list)：由 Bandwagon 的 `Proxy` 或订阅模板的“我的自定义”处理。

两份列表都使用 `classical` 纯文本，每行一个匹配条件，策略由引用方指定。添加规则前先检查上游的精确域名和父域名覆盖范围。

Steam 使用 blackmatrix7 的 [SteamCN](https://github.com/blackmatrix7/ios_rule_script/blob/master/rule/Clash/SteamCN/SteamCN.list) 和 [Steam](https://github.com/blackmatrix7/ios_rule_script/blob/master/rule/Clash/Steam/Steam.list)。SteamCN 先匹配，Steam 的域名和 IP 归游戏策略组。未收录的 IP 按后续规则处理，不单独维护 Valve 网段。
