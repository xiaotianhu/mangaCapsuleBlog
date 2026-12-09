---
id: "kavita-ios-client"
title: "Kavita有iOS客戶端嗎？iPhone/iPad連接Kavita漫畫伺服器串流與進度同步教學（2026）"
excerpt: "Kavita 沒有官方 iOS App，漫畫膠囊 1.47 現已原生支援 Kavita OPDS：支援帳號密碼直連、HTTP Range 大檔案串流秒開與閱讀進度自動回寫。"
category: "教學"
readTime: "5 min read"
date: "2026年12月9日"
tags: ["Kavita", "Komga", "NAS", "OPDS", "CBZ", "教學"]
image: "https://mangacapsule.com/images/blog/komga-ios-client_0.jpg"
author:
  name: "Rainy"
  avatar: "https://mangacapsule.com/images/rainyavatar.jpg"
  role: "Developer"
---

# Kavita 有 iOS 客戶端嗎？iPhone/iPad 連接 Kavita 漫畫伺服器方案

先說結論：**Kavita 官方目前沒有推出原生 iOS / iPadOS App**，官方建議的行動端方式是瀏覽器網頁版或支援 OPDS 的第三方閱讀器。不過網頁版在 iPad 上缺少離線快取、端側 AI 超解析度放大、自動裁白邊，以及針對雙頁掃漫的拆頁與平移半頁手勢；而傳統 OPDS 客戶端又常卡在「點開一本書必須等整包下載完」和「讀完進度無法同步回伺服器」這兩個痛點。

在 **漫畫膠囊 1.47 版本**中，我們針對 Kavita 完成了原生專項適配：**不僅支援直接填帳號密碼自動連線，還補齊了 HTTP Range 按需分段串流閱讀與 Kavita 閱讀進度自動回寫**。以下把兩種連線方案與選型建議一次整理給你。

> 說明：漫畫膠囊是純粹的個人本機與私有雲漫畫閱讀器，不提供任何漫畫資源下載。OPDS / SMB / WebDAV 網路書架連線屬於 Pro 會員功能。

## 方案一：透過 OPDS 原生接入 Kavita（1.47 專項最佳化）

如果你已經在 Kavita 裡整理好了系列（Series）、卷冊與閱讀清單，走 OPDS 接入可以完整保留你在 Kavita 裡的書庫結構，而且現在設定非常省事。

在漫畫膠囊（1.47 及以上版本）打開書架側邊欄，選擇 **新增網路書架 → 新增 OPDS (Komga / Kavita)**，任選以下一種填法即可：

### 填法 A：直接填伺服器網址 + 使用者名稱與密碼（最推薦）
1. **伺服器位址**：直接填入你的 Kavita 根網址，例如 `http://192.168.1.100:5000`（`5000` 是 Kavita 預設連接埠，若有設反向代理或 HTTPS 域名請填實際網址）。
2. **使用者名稱與密碼**：填入你平時登入 Kavita 網頁版的帳號和密碼。
3. 點擊連線，漫畫膠囊會自動向 Kavita 完成登入驗證並換取對應的 OPDS API Key，直接掛載書庫目錄。

### 填法 B：直接貼上 Kavita 的 OPDS 專屬連結
1. 登入 Kavita 網頁版後台，在右上角個人設定（User Settings → 3rd Party Clients）複製你的 **OPDS URL**（格式如 `http://你的位址:5000/api/opds/xxxx-api-key`）。
2. 將這串完整連結直接貼到漫畫膠囊的**伺服器位址**欄位——此時**使用者名稱與密碼留空即可**，直接儲存就能連上。

### 1.47 針對 Kavita 解決了哪兩個老痛點？

過去許多朋友不習慣用 OPDS 看大體積漫畫，主要是因為傳統 OPDS v1 連結給的是整本檔案下載流。這次 1.47 專門做了兩項底層改造：

- **HTTP Range 按需分段串流秒開**：即使伺服器端未提供逐頁串流擴充（PSE），只要漫畫是標準的 `ZIP / CBZ / EPUB / PDF`，漫畫膠囊也能透過 HTTP Range 只拉取中央目錄索引與目前閱讀的這幾頁，幾百 MB 的單行本點開即讀，退出閱讀時也會乾淨取消請求，不會在背景留下孤兒下載任務。
- **閱讀進度自動回寫 Kavita**：在 iPad 或 iPhone 上翻頁閱讀後，目前頁碼進度會自動同步回寫給 Kavita 伺服器；下次你在電腦瀏覽器打開 Kavita 網頁端，進度能無縫接續。

## 方案二：直接用 SMB / WebDAV 掛載底層漫畫資料夾

和 Komga 一樣，Kavita 底層讀取的也是你 NAS（Synology 群暉、綠聯、極空間、飛牛 fnOS、Unraid、TrueNAS 等）上的漫畫資料夾。如果你平時原本就是按「作品名 / 第 01 卷.cbz」的資料夾樹整理漫畫，也可以跳過伺服器軟體，直接在「新增網路書架」裡選 **SMB** 或 **WebDAV** 直掛共用資料夾（區域網路內還會透過 Bonjour 自動掃描發現設備）。

## 兩個方案怎麼選？

| 對比維度 | 1.47 OPDS 連 Kavita | SMB / WebDAV 直掛資料夾 |
|---|---|---|
| **書庫分類與系列中繼資料** | ✅ 保留 Kavita 書庫、合集與系列層級 | 依 NAS 原始資料夾層級展示 |
| **與 Kavita 網頁端同步進度** | ✅ 支援自動回寫閱讀進度 | ❌ 僅在 Apple 多裝置間透過 iCloud 同步 |
| **大體積 ZIP/CBZ 打開速度** | ✅ 1.47 支援 HTTP Range 串流秒開 | ✅ 原生串流秒開 |
| **NAS 新增漫畫可見速度** | 需等 Kavita 完成掃庫索引 | ✅ 放進資料夾重新整理即見 |
| **對服務容器在線的依賴** | 依賴 Kavita 容器正常運作 | 僅依賴 NAS 基礎檔案共用服務 |

簡單來說：**重度使用 Kavita 管理書庫、且常在電腦網頁端與 iPad 之間切換閱讀的朋友，直接用 1.47 的 OPDS 連 Kavita 體驗最完整**；如果只是單純在 Apple 生態系（iPhone / iPad / Mac）上看 NAS 資料夾裡的漫畫，SMB 或 WebDAV 直掛鏈路更短。兩者也可以同時掛在側邊欄互不衝突。

## FAQ 常見問題

### 為什麼有些書在 Kavita 裡點開還是會先下載整本？
這取決於伺服器上那本漫畫的原始封裝格式。`ZIP / CBZ / EPUB / PDF` 支援透過 HTTP Range 按需分段串流讀取；但如果你的書庫裡存的是 `RAR / CBR` 或 `MOBI`，受壓縮格式本身固實與順序結構限制，閱讀器必須先將完整檔案拉取到本機快取後才能解壓渲染。日常自建書庫強烈建議統一整理為 `.cbz` 或 `.zip`（參考 [CBZ 與 CBR 格式閱讀指南](/zh-TW/cbz-cbr-reader/)）。

### 出門在外怎麼用 iPad 遠端連家裡的 Kavita 伺服器？
最省心且安全的方式是使用 **Tailscale** 或 WireGuard 異地組網，連上虛擬內網後直接填寫 Tailscale IP 與 `5000` 連接埠就能像在家裡一樣串流看書（詳見 [Tailscale 外網連 NAS 漫畫問答](/zh-TW/blog/nas-remote-access-manga-tailscale-webdav)）；若走公網網域連接埠轉發，請務必設定 HTTPS 憑證以保護帳號與 API Key 安全。

### 除了 Kavita，漫畫膠囊也支援 Komga 和隱私隱藏嗎？
全部支援。同一個 `OPDS (Komga / Kavita)` 入口會優先自動探測 OPDS v2（新版 Komga），不匹配時自動完成 Kavita 登入探測或標準 OPDS v1 回退（Komga 用戶可參考 [Komga iOS 客戶端連線教學](/zh-TW/blog/komga-ios-client)）。如果你想把自建的 Kavita 書庫藏起來，也能搭配 1.47 新增的 [無痕隱私模式](/zh-TW/blog/hide-manga-privacy-mode-ipad) 一鍵整盤隱身。

---

> 📥 [前往 App Store 下載 / 更新漫畫膠囊](https://apps.apple.com/tw/app/id6737119574)
>
> 🔗 延伸閱讀：
> - [漫畫膠囊 1.47 版本更新說明](/zh-TW/blog/release-log-1.47)
> - [Komga 有 iOS 客戶端嗎？iPhone/iPad 連線方案](/zh-TW/blog/komga-ios-client)
> - [WebDAV 與 SMB 連 NAS 看漫畫設定排錯指南](/zh-TW/blog/webdav-smb-nas-manga-tutorial)
> - [NAS 漫畫閱讀器完整指南](/zh-TW/nas-manga-reader/)
