# TansuoVPN 自动同步订阅

由 Windows 计划任务自动从探索VPN节点池（`Desktop\data\nodes.json`）生成并推送到本仓库；节点变化后自动提交更新，并校验 GitHub Pages 与 jsDelivr 上的文件内容。

## 订阅地址（主地址：GitHub Pages，更新最快）

| 客户端 | 地址 |
|--------|------|
| Shadowrocket（小火箭）/ Karing（base64 订阅） | `https://dong2308.github.io/tansuo-sub/sub.txt` |
| Stash / Karing（Clash 配置） | `https://dong2308.github.io/tansuo-sub/clash.yaml` |
| 明文链接（每行一个节点） | `https://dong2308.github.io/tansuo-sub/links.txt` |
| 统计信息 | `https://dong2308.github.io/tansuo-sub/stats.json` |

GitHub Pages 在每次 push 后约 1 分钟自动构建，页面缓存 `max-age=600`（约 10 分钟）。

### 备用镜像：jsDelivr（主地址打不开时换用）

- `https://testingcf.jsdelivr.net/gh/dong2308/tansuo-sub@main/sub.txt`
- `https://testingcf.jsdelivr.net/gh/dong2308/tansuo-sub@main/clash.yaml`
- `https://testingcf.jsdelivr.net/gh/dong2308/tansuo-sub@main/links.txt`
- `https://testingcf.jsdelivr.net/gh/dong2308/tansuo-sub@main/stats.json`

其他 jsDelivr 镜像：把域名换成 `gcore.jsdelivr.net`、`fastly.jsdelivr.net`、`quantil.jsdelivr.net`、`cdn.jsdelivr.net` 即可。
注意：jsDelivr 对 `@main` 分支有约 12 小时缓存（`s-maxage=43200`），发布脚本会调用 purge 接口并校验，但实测 jsDelivr 的刷新可能延迟数分钟到数小时（同一路径 purge 还有约 1 小时节流），所以备用镜像仅作应急，可能明显晚于主地址；`cdn.jsdelivr.net` 在当前网络经常被重置，不推荐。`raw.githubusercontent.com` 在部分网络无法直连，不推荐作为手机订阅地址。

## 当前内容

- 节点：576 个（优先按实测延迟/健康度/地区排序）
- 分享链接：574 条（base64 订阅）
- 代理组：`♻️ 自动选择`（80 个海外节点 url-test）、`🌍 国外节点`（fallback）、`🇨🇳 国内节点`（fallback）、`🚀 节点选择`（手动选择全部节点）
- 数据更新时间：2026-12-25 08:24:48
- 发布编号：`20261225131057-1b7a5c49`

## 说明

- 节点来自探索VPN聚合的公开免费订阅源，仅供临时/测试使用，不要用于登录网银等敏感账号。
- 节点失效后请在客户端刷新订阅（Shadowrocket / Stash / Karing 均支持自动更新）。
- 2 个 WireGuard 节点没有通用分享链接，只包含在 `clash.yaml` 中。
