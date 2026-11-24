---
id: nas-remote-access-manga-tailscale-webdav
title: 出門在外怎麼用 iPad 安全連家裡 NAS 看漫畫？Tailscale、WebDAV 與 445 端口避坑問答
excerpt: >-
  為什麼在家裡能連 NAS 出門就斷，為什麼千萬別把 SMB 445 端口暴露到公網，以及無公網 IP 走 Tailscale 組網或公網 HTTPS
  WebDAV 看漫畫怎麼選。
category: 問答
readTime: 6 min read
date: 2026年11月21日
dateModified: '2026-11-21'
tags:
  - NAS
  - 外网访问
  - Tailscale
  - WebDAV
  - 问答
image: 'https://mangacapsule.com/images/blog/ipad-nas-tutorial_0.jpg'
author:
  name: Rainy
  avatar: 'https://mangacapsule.com/images/rainyavatar.jpg'
  role: Developer
---

**出門在外用 iPad 安全連家裡 NAS 看漫畫，無公網 IP 首選 Tailscale（或 ZeroTier）異地組網後走內網 SMB/WebDAV；有公網 IP 或域名則建議透過反向代理開啟 HTTPS WebDAV，絕對不要把 SMB 445 端口直接映射到公網。**

本文由漫畫膠囊開發團隊維護，2026 年 11 月更新。以下說明基於當前版本能力，按鈕名稱和位置可能隨系統與版本調整。

## 為什麼在家裡能用 iPad 連 NAS，出門用蜂窩網就連不上了？

因為區域網路連線填寫的 `192.168.x.x` 或 `10.0.x.x` 屬於內網私有 IP，離開家裡 Wi-Fi 後，你的 iPad 不再處於同一路由器網段，自然無法透過內網位址找到家裡的 NAS。

要實現出門續讀，必須把**跨網路可達路徑**和**加密傳輸鏈路**打通，而不是在原內網書架上反覆重連。

## 為什麼千萬不要把 SMB 的 445 端口直接映射到公網？

把 445 端口直接暴露到公網等價於把 NAS 共享大門向全網掃描器敞開，不僅極易遭遇弱口令爆破和勒索病毒攻擊，國內多數電信業者也會直接封鎖 445 端口導致根本連不通。

- **SMB 協議的設計初衷是內網共享**：沒有外網暴露所需的強隔離能力。
- **哪怕改了端口也不等於安全**：公網端口映射如果仍是明文 SMB，依然暴露協議漏洞與登入憑據風險。
- **正確做法**：SMB 只在家裡區域網路或 VPN/Tailscale 加密隧道內部使用，外網連線優先 **Tailscale 組網**或 **HTTPS WebDAV**。

## 沒有公網 IP，怎麼用 Tailscale 讓 iPad 在外網直連 NAS？

沒有公網 IP 時，用 **Tailscale** 把家裡 NAS 和外出的 iPad 拉進同一個加密虛擬內網是最省心的方案，幾乎不用改動家裡光貓橋接設定：

1. **在 NAS 上安裝並登入 Tailscale**：群暉、威聯通、飛牛 fnOS、綠聯等大多有套件或 Docker 支援；記下 NAS 分配到的 `100.x.y.z` 固定虛擬 IP。
2. **在 iPad 上安裝 Tailscale App**：登入同一帳號並保持後台 VPN 開關打開（僅在出門需要連家裡時開啟即可）。
3. **在漫畫膠囊新建網路書架**：在 SMB 或 WebDAV 連線配置裡，把原本的 `192.168.x.x` 換成 NAS 的 `100.x.y.z` IP（或直接建一條專門標註「外網」的書架），驗證帳戶密碼即可瀏覽閱讀。

如果覺得在外面切換連線還是有感知，可以在漫畫膠囊裡保留「區域網路」與「外網 Tailscale」兩個網路書架入口，回家和出門分開點開最快。

## Tailscale 組網和公網 HTTPS WebDAV 該選哪一個？

兩種安全路線側重點不同，按家裡寬頻和 NAS 能力選擇即可：

| 對比項 | Tailscale + SMB / WebDAV | 公網域名 + 反向代理 HTTPS WebDAV |
|---|---|---|
| **是否需要公網 IP / 域名** | 不需要 | 通常需要公網 IP（或 Cloudflare Tunnel / VPS 中轉） |
| **加密與安全性** | 高（WireGuard 端到端加密隧道，不暴露端口） | 高（標準 TLS 加密，但需管好強密碼與防爆破） |
| **出門使用門檻** | 需先打開 iPad 上的 Tailscale 開關 | 零前置開關，打開漫畫膠囊直接讀取 |
| **直連速度上限** | 直連打洞快；若走海外 DERP 中轉節點會變慢 | 取決於家寬上行頻寬與公網鏈路品質 |

> 提示：如果家裡沒有直連 NAT 打洞成功導致 Tailscale 走了較慢的中轉伺服器，可優先考慮切換成自建中轉或反向代理 HTTPS WebDAV，同時建議在 NAS 開啟 HTTPS 時使用 443 或非預設端口並打開登入失敗封鎖策略。

## 外網用蜂窩流量看漫畫費流量嗎，怎麼搭配離線快取更省心？

流式閱讀只拉取當前頁及預載入快取，單張黑白日漫壓縮後往往只有幾百 KB，但**彩漫、高分掃描合輯以及 10MB 以上單頁圖**在外面刷幾十話依然很快會吃掉幾百 MB 到數 GB 流量。

- **長途通勤 / 坐飛機前**：在家裡 Wi-Fi 下進入漫畫膠囊掛載的 NAS 目錄，長按想看的漫畫封面提前下載到本機本地書架，出門斷網或不開流量也能零延遲看。
- **RAR / CBR 與部分 PDF 注意事項**：這兩類檔案在漫畫膠囊裡需要下載完成後再解壓或解析閱讀，**非常不建議在蜂窩流量或慢速外網下點開幾百 MB 的 CBR**，優先提前在家裡轉為 CBZ/ZIP 或先快取好。

---

[前往 App Store 查看漫畫膠囊](https://apps.apple.com/cn/app/id6737119574)。延伸閱讀：[NAS 漫畫閱讀器指南](/zh/nas-manga-reader/)、[iPad 連接 NAS 完整教程](/zh-TW/blog/ipad-nas-manga-tutorial)、[WebDAV 配置指南](/zh-TW/blog/webdav-smb-nas-manga-tutorial)。
