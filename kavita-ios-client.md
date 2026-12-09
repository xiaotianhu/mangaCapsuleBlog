---
id: "kavita-ios-client"
title: "Kavita有iOS客户端吗？iPhone/iPad连接Kavita漫画服务器方案（2026）"
excerpt: "Kavita没有官方iOS客户端，漫画胶囊 1.47 现已原生适配 Kavita OPDS：支持账号密码直连、HTTP Range 大文件流式秒开与阅读进度自动回写。"
category: "教程"
readTime: "5 min read"
date: "2026年12月9日"
tags: ["Kavita", "Komga", "NAS", "OPDS", "CBZ", "教程"]
image: "https://mangacapsule.com/images/blog/komga-ios-client_0.jpg"
author:
  name: "Rainy"
  avatar: "https://mangacapsule.com/images/rainyavatar.jpg"
  role: "Developer"
---

# Kavita 有 iOS 客户端吗？iPhone/iPad 连接 Kavita 漫画服务器方案

先说结论：**Kavita 官方目前没有推出原生 iOS / iPadOS 客户端**，官方推荐的移动端方式是浏览器网页端或支持 OPDS 的第三方阅读器。不过网页端在 iPad 上缺少离线缓存、端侧 AI 超分、自动裁白边以及针对双页扫漫的拆页/平移半页手势；而传统 OPDS 客户端往往又卡在「点开一本书必须等整包下载完」和「读完进度不同步」这两个痛点上。

在 **漫画胶囊 1.47 版本**中，我们针对 Kavita 做了完整的原生专项适配：**不仅支持直接填账号密码自动连接，还补齐了 HTTP Range 按需分块流式阅读与 Kavita 阅读进度自动回写**。下面把两种连接方案和选型建议一次讲清。

> 说明：漫画胶囊是纯粹的个人本地与私有云漫画阅读器，不提供任何漫画资源下载。OPDS / SMB / WebDAV 网络书架连接属于 Pro 会员功能。

## 方案一：通过 OPDS 原生接入 Kavita（1.47 专项优化）

如果你已经在 Kavita 里整理好了系列（Series）、卷册与阅读列表，走 OPDS 接入可以完整保留你在 Kavita 里的书库结构，而且现在配置非常省事。

在漫画胶囊（1.47 及以上版本）中打开书架侧边栏，选择 **添加网络书架 → 添加 OPDS (Komga / Kavita)**，任选以下一种填法即可：

### 填法 A：直接填服务器地址 + 用户名密码（最省事）
1. **服务器地址**：直接填你的 Kavita 访问根地址，例如 `http://192.168.1.100:5000`（`5000` 是 Kavita 默认端口，套了反向代理或 HTTPS 的填实际地址即可）。
2. **用户名与密码**：填入你登录 Kavita 网页端的账号和密码。
3. 点击连接，漫画胶囊会自动向 Kavita 完成登录校验并换取对应的 OPDS API Key，直接打开书库目录。

### 填法 B：直接粘贴 Kavita 的 OPDS 专属链接
1. 登录 Kavita 网页端后台，在右上角个人设置（User Settings → 3rd Party Clients）中复制你的 **OPDS URL**（形如 `http://你的地址:5000/api/opds/xxxx-api-key`）。
2. 将这条完整链接直接粘贴到漫画胶囊的**服务器地址**栏——此时**用户名和密码留空即可**，直接点保存就能连上。

### 1.47 针对 Kavita 解决了哪两个老痛点？

以前很多朋友不太爱用 OPDS 看大体积漫画，主要是因为传统 OPDS v1 链接给的是整本文件下载流。这次 1.47 专门做了两项底层改造：

- **HTTP Range 按需流式秒开**：即使服务端没有开启逐页流式扩展（PSE），只要漫画是标准的 `ZIP / CBZ / EPUB / PDF`，漫画胶囊也能通过 HTTP Range 只拉取目录索引和当前看的这几页，几百 MB 的单行本点开就读，退出阅读时也会干净取消请求，不会在后台留孤儿下载任务。
- **阅读进度自动回写 Kavita**：在 iPad 或 iPhone 上翻页阅读后，当前页码进度会自动同步回写给 Kavita 服务端；下次你在电脑浏览器打开 Kavita 网页端，进度能无缝接上。

## 方案二：直接用 SMB / WebDAV 挂载底层漫画文件夹

和 Komga 一样，Kavita 底层读取的也是你 NAS（群晖、绿联、极空间、飞牛 fnOS、Unraid 等）上的漫画文件夹。如果你平时原本就是按「作品名 / 第 01 卷.cbz」的目录树整理漫画，也可以直接跳过服务端，在「添加网络书架」里选 **SMB** 或 **WebDAV** 直挂对应的共享目录（局域网内还会自动通过 Bonjour 扫描发现设备）。

## 两个方案怎么选？

| 对比维度 | 1.47 OPDS 连 Kavita | SMB / WebDAV 直挂目录 |
|---|---|---|
| **书库分类与系列元数据** | ✅ 保留 Kavita 书库、合集与系列层级 | 按 NAS 原始文件夹层级展示 |
| **与 Kavita 网页端同步进度** | ✅ 支持自动回写阅读进度 | ❌ 仅在苹果多设备间通过 iCloud 同步 |
| **大体积 ZIP/CBZ 打开速度** | ✅ 1.47 支持 HTTP Range 流式秒开 | ✅ 原生流式秒开 |
| **NAS 新增漫画可见速度** | 需等 Kavita 完成扫库索引 | ✅ 放进文件夹刷新即见 |
| **对服务端在线的依赖** | 依赖 Kavita 容器正常运行 | 仅依赖 NAS 基础文件共享服务 |

简单来说：**重度使用 Kavita 管理书库、且经常在电脑网页端和 iPad 之间切换阅读的朋友，直接用 1.47 的 OPDS 连 Kavita 体验最完整**；如果只是单纯在苹果全家桶（iPhone / iPad / Mac）上看 NAS 文件夹里的漫画，SMB 或 WebDAV 直挂链路更短。两者也可以同时挂载在侧边栏，互不冲突。

## FAQ 常见问题

### 为什么有的书在 Kavita 里点开还是会提示先下载整本？
这取决于服务端上那本漫画的原始打包格式。`ZIP / CBZ / EPUB / PDF` 支持通过 HTTP Range 按需分块流式读取；但如果你的书库里存的是 `RAR / CBR` 或 `MOBI`，受压缩格式本身固实/顺序结构限制，阅读器必须先将完整文件拉取到本地缓存后才能解压渲染。日常自建书库强烈建议统一整理为 `.cbz` 或 `.zip`（参考 [CBZ 与 CBR 格式阅读指南](/zh/cbz-cbr-reader/)）。

### 出门在外怎么用 iPad 远程连家里的 Kavita 服务器？
最省心且安全的方式是用 **Tailscale** 或 WireGuard 异地组网，组网后在漫画胶囊里直接填虚拟内网 IP 和 `5000` 端口就能像在家里一样流式看书（详见 [Tailscale 外网连 NAS 漫画问答](/zh/blog/nas-remote-access-manga-tailscale-webdav)）；如果你走公网域名端口转发，请务必配好 HTTPS 证书保护账号与 API Key 安全。

### 除了 Kavita，漫画胶囊也支持 Komga 和隐私隐藏吗？
全部支持。同一个 `OPDS (Komga / Kavita)` 入口会优先自动探测 OPDS v2（新版 Komga），不匹配时自动完成 Kavita 登录探测或标准 OPDS v1 回退（Komga 用户可看 [Komga iOS 客户端连接指南](/zh/blog/komga-ios-client)）。如果你想把自建的 Kavita 书库隐藏起来，还可以开启 1.47 新增的 [无痕隐私模式](/zh/blog/hide-manga-privacy-mode-ipad) 一键整盘隐身。

---

> 📥 [App Store 下载 / 更新漫画胶囊](https://apps.apple.com/cn/app/%E6%BC%AB%E7%94%BB%E8%83%B6%E5%9B%8A-nas-%E6%9C%AC%E5%9C%B0%E6%BC%AB%E7%94%BB%E9%98%85%E8%AF%BB%E5%99%A8/id6737119574?ppid=a6c5ba86-6cba-430d-907c-bbdb1455847b)
>
> 🔗 相关阅读：
> - [漫画胶囊 1.47 版本更新说明](/zh/blog/release-log-1.47)
> - [Komga 有 iOS 客户端吗？iPhone/iPad 连接方案](/zh/blog/komga-ios-client)
> - [WebDAV 与 SMB 连 NAS 看漫画配置排错指南](/zh/blog/webdav-smb-nas-manga-tutorial)
> - [OPDS 漫画阅读指南](/zh/opds-manga-reader/)
