---
id: "quark-115-alist-webdav-manga-ipad"
title: "夸克网盘、115 网盘里的漫画怎么在 iPad 上直接看？AList / OpenList 挂载 WebDAV 问答"
excerpt: "夸克网盘和 115 网盘没有原生直连入口时，如何通过 AList / OpenList 或飞牛 fnOS 转成 WebDAV 挂载到 iPad 漫画胶囊，兼顾限速、格式选型与安全建议。"
category: "问答"
readTime: "5 min read"
date: "2026年11月21日"
dateModified: "2026-12-09"
tags: ["夸克网盘", "115网盘", "AList", "WebDAV", "问答"]
image: "https://mangacapsule.com/images/cloud-folder.webp"
author:
  name: "Rainy"
  avatar: "https://mangacapsule.com/images/rainyavatar.jpg"
  role: "Developer"
---

**想在 iPad 上直接看夸克网盘或 115 网盘里的漫画，核心思路是在 NAS、电脑或服务器上用 AList / OpenList（或飞牛 NAS）把网盘转成标准 WebDAV 服务，再用支持 WebDAV 的漫画胶囊挂载书架。**这样 ZIP、CBZ、EPUB 等漫画不必整包下载到 iPad，按需加载翻页即可。

本文由漫画胶囊开发团队维护，2026 年 12 月更新。以下说明基于当前版本能力，按钮名称和位置可能随系统与版本调整。

> **2026 年 12 月更新提示**：漫画胶囊 **1.47 版本**已新增「夸克网盘（测试版）」原生直连入口，无需部署 AList 即可在 App 内扫码挂载流式阅读（详见 [夸克网盘 iPad/iPhone 原生直读教程](/zh/blog/quark-drive-manga-ipad)）。如果你使用的是 **115 网盘**，或希望在 NAS 上把多个网盘聚合成统一目录，仍可继续参考下方的 AList / OpenList WebDAV 方案。

## 为什么夸克网盘、115 网盘不能在 iPad 漫画 App 里直接登录阅读？

夸克网盘和 115 网盘目前没有像百度网盘、阿里云盘、123 云盘那样向第三方阅读器开放稳定公开的文件目录与直链授权接口，网盘官方 App 自身也主要是通用网盘视图，对日漫从右向左翻页、跨页拼接、去白边、CBZ/EPUB 章节目录支持非常有限。

因此更稳妥的做法是通过 **WebDAV 中转层**：把夸克或 115 挂载到 AList / OpenList（或者支持网盘挂载的飞牛 fnOS）里，对外暴露标准 WebDAV 接口，让 iPad 端的漫画胶囊以网络书架方式读取。

## 怎么用 AList / OpenList 或飞牛 fnOS 把夸克、115 转成 WebDAV？

先部署中转端，再在漫画胶囊填入 WebDAV 地址即可完成挂载，整体只需要三步：

| 方案路线 | 适合人群 | 部署位置 | WebDAV 路径习惯 |
|---|---|---|---|
| **飞牛 NAS（fnOS）+ WebDAV / AList** | 家里已有 NAS 或旧电脑装飞牛 | 本地 NAS 常开 | 飞牛自带 WebDAV 或容器端口 `5244/dav` |
| **电脑 / 云服务器跑 AList / OpenList** | 暂无 NAS，电脑或轻量云常开 | Windows / Mac / Linux | `http(s)://你的地址:5244/dav` |

1. **在 AList / OpenList 添加存储**：按官方文档填入夸克网盘或 115 网盘的 Cookie / Refresh Token，确认能在网页端正常列出漫画文件夹并预览图片。
2. **开启并测试 WebDAV 账号**：记住 WebDAV 入口（通常带 `/dav` 后缀）、用户名与密码；建议新建一个只读权限的专用账号供 iPad 使用。
3. **在漫画胶囊挂载网络书架**：打开漫画胶囊书架侧边栏，选择**添加网络书架 → WebDAV**，填入服务器地址（区分 `http://` 与 `https://` 及端口号）、路径、账号和密码，连接后即可直接浏览书架封面与目录。

> 注意：网络书架（WebDAV/SMB 等）属于 Pro 会员功能，免费版可先每周体验 5 本本地导入漫画，具体价格以应用内购买页为准。

## WebDAV 直读夸克或 115 网盘会被限速吗，需要网盘会员吗？

是否限速主要取决于**网盘服务端的策略、网盘会员身份以及 AList/OpenList 是否开启了代理或 302 重定向**，而不是漫画阅读器本身。

- **夸克网盘**：普通免费用户单次并发拉取大量小图片时容易触发带宽波动或临时风控，有网盘会员且在 AList 侧启用合适直链策略时，翻单页 JPG/PNG 或按需读取 ZIP/CBZ 体验会明显顺滑。
- **115 网盘**：单次请求频繁翻页建议把预加载和缩略图扫库控制得克制一些，避免短时间密集拉取几十个大压缩包封面触发账户风控。
- **需要提前下载吗**：如果网盘当前网络抖动或你在高铁、飞机上，长按漫画封面先下载到本地书架离线看，比在线硬抗限速省心得多。

## 网盘里的散图文件夹、ZIP/CBZ、RAR/CBR 哪种格式最流畅？

在 WebDAV 挂载场景下，**整理规范的单卷 `.cbz` 或 `.zip` 压缩包流畅度最高**，散图文件夹和 `.rar`/`.cbr` 都有明显短板：

- **ZIP / CBZ（优先推荐）**：只需读取文件索引即可按需拉取当前页及后几页缓存，不用等整本传完；单本建议控制在几十 MB 到几百 MB 的单卷大小。
- **RAR / CBR（不推荐流式存放）**：漫画胶囊对 RAR/CBR 采用先下载到本地再解压的流程，放网盘里点开需要先整包拉取并留出本地空间；**7Z** 目前暂不支持。
- **零散图片文件夹（几百张 JPG 裸放）**：WebDAV 刷新目录和封面时需要逐个发 HTTP 请求，文件夹里图片太多会显著拖慢列表加载速度。

## 如何保证 AList / OpenList 的 WebDAV 外网连接安全？

如果只是在家里局域网用，保持内网 IP 访问最安全；若需要在外网连回家里的 AList/OpenList，请遵循三条底线：

1. **开启 HTTPS 或走异地组网**：公网裸跑 HTTP 明文传输容易泄露 WebDAV 密码和 Cookie；建议套 Nginx 反向代理加 HTTPS 证书，或者直接走 Tailscale 虚拟内网连接。
2. **使用独立子账号和强密码**：不要直接把拥有删除和后台管理权限的 AList Admin 账号填进移动端，在用户管理里给 WebDAV 分配仅可读对应漫画目录的子账号。
3. **避免暴露不必要的管理端口**：仅放行需要的反向代理端口，定期更新 AList / OpenList 版本。

---

[前往 App Store 查看漫画胶囊](https://apps.apple.com/cn/app/id6737119574)。延伸阅读：[飞牛 NAS 漫画阅读指南](/zh/fnos-manga-reader/)、[WebDAV 与 NAS 配置教程](/zh/blog/webdav-smb-nas-manga-tutorial)、[百度网盘漫画直读方案](/zh/blog/baidu-pan-manga-ipad)。
