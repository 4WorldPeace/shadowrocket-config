# Shadowrocket 极简纯净配置

专为 iOS `Shadowrocket` 打磨的**零机场绑定、零后台测速开销、加密 DoH、超低内存防 OOM** 极简宏观分流配置。通吃任何机场订阅与自建节点，开箱即用。

## 一键导入直链

复制下方链接 → 打开 **Shadowrocket** → 底部 **「配置」** → 右上角 **`+`** → 粘贴并下载 → 点击配置选择 **「使用配置」**：

```text
https://raw.githubusercontent.com/4WorldPeace/shadowrocket-config/main/shadowrocket.conf
```

> 配置已内置 `update-url`，后续仓库更新后可在小火箭「配置」页左滑或点击 `ⓘ` 直接一键更新。

## 核心设计

- **100% 机场无关（仅留 `AI` + `Media` 双宏观组）**：彻底砍掉绑定节点命名的地区自动测速组，后台 **0 轮询测速耗电**。两个宏观组默认均跟随首页 `PROXY`（`select=0`），按需可随时单独锁定节点：
  - **`AI`**：覆盖主流 AI 服务、Apple Intelligence 与 Google 账号/搜索/reCAPTCHA 轻流量核心（推荐单独锁美国家宽防锁区与验证码）；Google Drive/Photos 及安装包 CDN 前置回流 `PROXY` 不烧家宽流量。
  - **`Media`**：覆盖 YouTube、TikTok 与国际流媒体（Netflix/Disney+/Spotify/HBO 等），首页挂香港高速节点时可一键将视频与 TikTok 切到新/日/台/美节点。
- **超轻量防杀后台 & 全活跃上游**：坚决不用 11 万条 `ChinaMax` 大表与已归档停更源，全部采用持续活跃的 GitHub 上游源（`MetaCubeX`、`Repcz`、`Loyalsoldier`、`ACL4SSR`），外部规则总计仅约 **110KB**，彻底告别高并发刷视频触发 iOS 50MB Jetsam 杀隧道断流卡顿。
- **全链路加密 DoH + 极简 HTTPDNS 阻断**：国内 DNS 统一走阿里/腾讯 IP 直连 DoH（`https://223.5.5.5/dns-query`、`https://1.12.12.12/dns-query`，免域名 bootstrap 死锁、防公司/公共 Wi-Fi 劫持 UDP/53）；仅阻断第三方 SDK 的 HTTPDNS（刻意放行微信原生 `dns.weixin.qq.com*` 防止小程序超时），不挂去广告大表，零误杀。
- **宏观三层大方向分流**：苹果生态与国内主流站点走精简规则秒直连，海外受限与高频外网由每日构建的 `Loyalsoldier/gfw.txt` 前置走 Fake-IP 远端解析，所有未收录的国内冷门站点与微信小程序统一交由 `GEOIP,CN,DIRECT` 自动兜底直连，其余未知流量全走 `FINAL,PROXY,force-remote-dns`。
- **关闭 IPv6 + 仅对代理屏蔽 QUIC (`block-quic = all-proxy`)**：放行国内直连 App 的 HTTP/3 秒开，同时根治海外代理 UDP 443 QoS 丢包限速。

## 推荐客户端设置

1. **设置 → 延迟测试方法**：选择 `CONNECT`
2. **设置 → 日志**：保持「启用日志」关闭
3. **链式代理（可选）**：如需为 `AI` 组挂载独立静态住宅 SOCKS5 节点，在首页添加落地节点后点击右侧 `ⓘ → 代理通过` 绑定前置节点，再于 `AI` 策略组内直接选中该落地节点即可（已内置 `close-if-proxy-chain-missing = true` 防裸连保护）。
