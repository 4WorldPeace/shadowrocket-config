# Shadowrocket 极速纯净配置

专为 iOS `Shadowrocket` 打磨的轻量、零卡顿、零 DNS 泄漏分流配置。不包含任何私有节点与凭据，开箱即用。

## 一键导入直链

复制下方链接 → 打开 **Shadowrocket** → 底部 **「配置」** → 右上角 **`+`** → 粘贴并下载 → 点击配置选择 **「使用配置」**：

```text
https://raw.githubusercontent.com/4WorldPeace/shadowrocket-config/main/shadowrocket.conf
```

> 配置已内置 `update-url`，后续仓库更新后可在小火箭「配置」页左滑或点击 `ⓘ` 直接一键更新。

## 核心特性

- **根治双栈转圈**：默认关闭 `ipv6`，彻底消除移动蜂窝与跨国节点 IPv6 黑洞导致的 2～5 秒连接超时等待。
- **全链路零同步 DNS 阻塞**：所有远程规则集经过校验，IP 规则 **100% 携带 `no-resolve`**；国内域名通过 `DOMAIN-SET` 哈希表秒匹配并直走本地系统 DNS 缓存，未知与海外域名交由 `FINAL,🚀 节点选择,force-remote-dns` 在代理隧道远端解析，零污染、零泄漏。
- **极致轻量不爆内存**：剔除动辄数万行的去广告黑名单与跨客户端混血规则，常驻内存远低于 iOS Packet Tunnel 的 50MB Jetsam 熔断红线，后台长挂不断流。
- **全量屏蔽 QUIC (`block-quic = all`)**：规避国内运营商对 UDP 443 的 QoS 丢包限速及代理协议 UDP-over-TCP 拥塞，强制回退高稳定性的 HTTP/2。
- **高容差防跳线 + 自动防刺客**：核心策略组默认跟随首页手动选定的 `PROXY` 单节点；地区自动组采用 `interval=600`、`tolerance=100`，并自动通过正则剔除“剩余流量/到期时间”假节点及 `Premium` / `>1x` 高倍率节点。

## 推荐客户端设置

1. **设置 → 延迟测试方法**：选择 `CONNECT`
2. **设置 → 日志**：保持「启用日志」关闭，避免长挂堆积内存
3. **链式代理（可选）**：如需为 `🤖 AI 专线` 挂载独立静态住宅 SOCKS5 节点，在首页添加落地节点后点击右侧 `ⓘ → 代理通过` 绑定前置节点，再于 `🤖 AI 专线` 策略组内点选该落地节点即可（已开启 `close-if-proxy-chain-missing = true` 防漏保护）。
