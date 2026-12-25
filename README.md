# TansuoVPN 自动同步订阅

由 Windows 定时任务自动从探索VPN节点池（`Desktop\data\nodes.json`）生成并推送；节点变化后自动提交更新并刷新 jsDelivr CDN 缓存。

## 订阅地址（推荐使用 testingcf.jsdelivr.net 主地址）

| 客户端 | 地址 |
|--------|------|
| Shadowrocket（小火箭）/ Karing（base64 订阅） | `https://testingcf.jsdelivr.net/gh/dong2308/tansuo-sub@main/sub.txt` |
| Stash / Karing（Clash 配置） | `https://testingcf.jsdelivr.net/gh/dong2308/tansuo-sub@main/clash.yaml` |
| 明文链接（每行一个节点） | `https://testingcf.jsdelivr.net/gh/dong2308/tansuo-sub@main/links.txt` |
| 统计信息 | `https://testingcf.jsdelivr.net/gh/dong2308/tansuo-sub@main/stats.json` |

### jsDelivr 备用镜像（主地址偶尔不稳定时换用）

- `https://gcore.jsdelivr.net/gh/dong2308/tansuo-sub@main/sub.txt`
- `https://fastly.jsdelivr.net/gh/dong2308/tansuo-sub@main/sub.txt`
- `https://quantil.jsdelivr.net/gh/dong2308/tansuo-sub@main/sub.txt`
- `https://cdn.jsdelivr.net/gh/dong2308/tansuo-sub@main/sub.txt`

Clash 配置把 `sub.txt` 换成 `clash.yaml` 即可。不同网络/运营商对 jsDelivr 各镜像的连通性不同，实测当前网络下 `testingcf` / `gcore` 稳定，`fastly` / `quantil` / `cdn` 可能连接被重置；某个镜像打不开时换另一个即可。直接访问 `raw.githubusercontent.com` 在部分网络不可用，所以不推荐作为手机订阅地址。

## 当前内容

- 节点：576 个（优先按实测延迟/健康度/地区排序）
- 分享链接：574 条（base64 订阅）
- 代理组：`♻️ 自动选择`（80 个海外节点 url-test）、`🌍 国外节点`（fallback）、`🇨🇳 国内节点`（fallback）、`🚀 节点选择`（手动选择全部节点）
- 数据更新时间：2026-12-25 08:24:48
- 发布编号：`20261225124258-1b7a5c49`

## 说明

- 节点来自探索VPN聚合的公开免费订阅源，仅供临时/测试使用，不要用于登录网银等敏感账号。
- 节点失效后请在客户端刷新订阅（Shadowrocket / Stash / Karing 均支持自动更新）。
- 2 个 WireGuard 节点没有通用分享链接，只包含在 `clash.yaml` 中。
