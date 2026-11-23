---
id: "nas-remote-access-manga-tailscale-webdav"
title: "出门在外怎么用 iPad 安全连家里 NAS 看漫画？Tailscale、WebDAV 与 445 端口避坑问答"
excerpt: "为什么在家里能连 NAS 出门就断，为什么千万别把 SMB 445 端口暴露到公网，以及无公网 IP 走 Tailscale 组网或公网 HTTPS WebDAV 看漫画怎么选。"
category: "问答"
readTime: "6 min read"
date: "2026年11月21日"
dateModified: "2026-11-21"
tags: ["NAS", "外网访问", "Tailscale", "WebDAV", "问答"]
image: "https://mangacapsule.com/images/blog/ipad-nas-tutorial_0.jpg"
author:
  name: "Rainy"
  avatar: "https://mangacapsule.com/images/rainyavatar.jpg"
  role: "Developer"
---

**出门在外用 iPad 安全连家里 NAS 看漫画，无公网 IP 首选 Tailscale（或 ZeroTier）异地组网后走内网 SMB/WebDAV；有公网 IP 或域名则建议通过反向代理开启 HTTPS WebDAV，绝对不要把 SMB 445 端口直接映射到公网。**

本文由漫画胶囊开发团队维护，2026 年 11 月更新。以下说明基于当前版本能力，按钮名称和位置可能随系统与版本调整。

## 为什么在家里能用 iPad 连 NAS，出门用蜂窝网就连不上了？

因为局域网连接填写的 `192.168.x.x` 或 `10.0.x.x` 属于内网私有 IP，离开家里 Wi-Fi 后，你的 iPad 不再处于同一路由器网段，自然无法通过内网地址找到家里的 NAS。

要实现出门续读，必须把**跨网络可达路径**和**加密传输链路**打通，而不是在原内网书架上反复重连。

## 为什么千万不要把 SMB 的 445 端口直接映射到公网？

把 445 端口直接暴露到公网等价于把 NAS 共享大门向全网扫描器敞开，不仅极易遭遇弱口令爆破和勒索病毒攻击，国内多数运营商也会直接封锁 445 端口导致根本连不通。

- **SMB 协议的设计初衷是内网共享**：没有外网暴露所需的强隔离能力。
- **哪怕改了端口也不等于安全**：公网端口映射如果仍是明文 SMB，依然暴露协议漏洞与登录凭据风险。
- **正确做法**：SMB 只在家里局域网或 VPN/Tailscale 加密隧道内部使用，外网连接优先 **Tailscale 组网**或 **HTTPS WebDAV**。

## 没有公网 IP，怎么用 Tailscale 让 iPad 在外网直连 NAS？

没有公网 IP 时，用 **Tailscale** 把家里 NAS 和外出的 iPad 拉进同一个加密虚拟内网是最省心的方案，几乎不用改动家里光猫桥接设置：

1. **在 NAS 上安装并登录 Tailscale**：群晖、威联通、飞牛 fnOS、绿联等大多有套件或 Docker 支持；记下 NAS 分配到的 `100.x.y.z` 固定虚拟 IP。
2. **在 iPad 上安装 Tailscale App**：登录同一账号并保持后台 VPN 开关打开（仅在出门需要连家里时开启即可）。
3. **在漫画胶囊新建网络书架**：在 SMB 或 WebDAV 连接配置里，把原本的 `192.168.x.x` 换成 NAS 的 `100.x.y.z` IP（或直接建一条专门标注“外网”的书架），验证账户密码即可浏览阅读。

如果觉得在外面切换连接还是有感知，可以在漫画胶囊里保留“局域网”与“外网 Tailscale”两个网络书架入口，回家和出门分开点开最快。

## Tailscale 组网和公网 HTTPS WebDAV 该选哪一个？

两种安全路线侧重点不同，按家里宽带和 NAS 能力选择即可：

| 对比项 | Tailscale + SMB / WebDAV | 公网域名 + 反向代理 HTTPS WebDAV |
|---|---|---|
| **是否需要公网 IP / 域名** | 不需要 | 通常需要公网 IP（或 Cloudflare Tunnel / VPS 中转） |
| **加密与安全性** | 高（WireGuard 端到端加密隧道，不暴露端口） | 高（标准 TLS 加密，但需管好强密码与防爆破） |
| **出门使用门槛** | 需先打开 iPad 上的 Tailscale 开关 | 零前置开关，打开漫画胶囊直接读取 |
| **直连速度上限** | 直连打洞快；若走海外 DERP 中转节点会变慢 | 取决于家宽上行带宽与公网链路质量 |

> 提示：如果家里没有直连 NAT 打洞成功导致 Tailscale 走了较慢的中转服务器，可优先考虑切换成自建中转或反向代理 HTTPS WebDAV，同时建议在 NAS 开启 HTTPS 时使用 443 或非默认端口并打开登录失败封锁策略。

## 外网用蜂窝流量看漫画费流量吗，怎么搭配离线缓存更省心？

流式阅读只拉取当前页及预加载缓存，单张黑白日漫压缩后往往只有几百 KB，但**彩漫、高分扫描合集以及 10MB 以上单页图**在外面刷几十话依然很快会吃掉几百 MB 到数 GB 流量。

- **长途通勤 / 坐飞机前**：在家里 Wi-Fi 下进入漫画胶囊挂载的 NAS 目录，长按想看的漫画封面提前下载到本机本地书架，出门断网或不开流量也能零延迟看。
- **RAR / CBR 与部分 PDF 注意事项**：这两类文件在漫画胶囊里需要下载完成后再解压或解析阅读，**非常不建议在蜂窝流量或慢速外网下点开几百 MB 的 CBR**，优先提前在家里转为 CBZ/ZIP 或先缓存好。

---

[前往 App Store 查看漫画胶囊](https://apps.apple.com/cn/app/id6737119574)。延伸阅读：[NAS 漫画阅读器指南](/zh/nas-manga-reader/)、[iPad 连接 NAS 完整教程](/zh/blog/ipad-nas-manga-tutorial)、[WebDAV 配置指南](/zh/blog/webdav-smb-nas-manga-tutorial)。
