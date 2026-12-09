---
id: quark-115-alist-webdav-manga-ipad
title: 夸克網盤、115 網盤裡的漫畫怎麼在 iPad 上直接看？AList / OpenList 掛載 WebDAV 問答
excerpt: >-
  夸克網盤和 115 網盤沒有原生直連入口時，如何透過 AList / OpenList 或飛牛 fnOS 轉成 WebDAV 掛載到 iPad
  漫畫膠囊，兼顧限速、格式選型與安全建議。
category: 問答
readTime: 5 min read
date: 2026年11月21日
dateModified: '2026-12-09'
tags:
  - 夸克网盘
  - 115网盘
  - AList
  - WebDAV
  - 问答
image: 'https://mangacapsule.com/images/cloud-folder.webp'
author:
  name: Rainy
  avatar: 'https://mangacapsule.com/images/rainyavatar.jpg'
  role: Developer
---

**想在 iPad 上直接看夸克網盤或 115 網盤裡的漫畫，核心思路是在 NAS、電腦或伺服器上用 AList / OpenList（或飛牛 NAS）把網盤轉成標準 WebDAV 服務，再用支援 WebDAV 的漫畫膠囊掛載書架。**這樣 ZIP、CBZ、EPUB 等漫畫不必整包下載到 iPad，按需載入翻頁即可。

本文由漫畫膠囊開發團隊維護，2026 年 12 月更新。以下說明基於目前版本能力，按鈕名稱和位置可能隨系統與版本調整。

> **2026 年 12 月更新提示**：漫畫膠囊 **1.47 版本**已新增「夸克網盤（測試版）」原生直連入口，無需架設 AList 即可在 App 內掃碼掛載串流閱讀（詳見 [夸克網盤 iPad/iPhone 原生直讀教學](/zh-TW/blog/quark-drive-manga-ipad)）。如果你使用的是 **115 網盤**，或希望在 NAS 上把多個網盤聚合成統一目錄，仍可繼續參考下方的 AList / OpenList WebDAV 方案。

## 為什麼夸克網盤、115 網盤不能在 iPad 漫畫 App 裡直接登入閱讀？

夸克網盤和 115 網盤目前沒有像百度網盤、阿里雲盤、123 雲盤那樣向第三方閱讀器開放穩定公開的檔案目錄與直鏈授權介面，網盤官方 App 自身也主要是通用網盤視圖，對日漫從右向左翻頁、跨頁拼接、去白邊、CBZ/EPUB 章節目錄支援非常有限。

因此更穩妥的做法是透過 **WebDAV 中轉層**：把夸克或 115 掛載到 AList / OpenList（或者支援網盤掛載的飛牛 fnOS）裡，對外暴露標準 WebDAV 介面，讓 iPad 端的漫畫膠囊以網路書架方式讀取。

## 怎麼用 AList / OpenList 或飛牛 fnOS 把夸克、115 轉成 WebDAV？

先部署中轉端，再在漫畫膠囊填入 WebDAV 地址即可完成掛載，整體只需要三步：

| 方案路線 | 適合人群 | 部署位置 | WebDAV 路徑習慣 |
|---|---|---|---|
| **飛牛 NAS（fnOS）+ WebDAV / AList** | 家裡已有 NAS 或舊電腦裝飛牛 | 本地 NAS 常開 | 飛牛自帶 WebDAV 或容器埠 `5244/dav` |
| **電腦 / 雲伺服器跑 AList / OpenList** | 暫無 NAS，電腦或輕量雲常開 | Windows / Mac / Linux | `http(s)://你的地址:5244/dav` |

1. **在 AList / OpenList 新增儲存**：按官方文件填入夸克網盤或 115 網盤的 Cookie / Refresh Token，確認能在網頁端正常列出漫畫資料夾並預覽圖片。
2. **開啟並測試 WebDAV 帳號**：記住 WebDAV 入口（通常帶 `/dav` 後綴）、使用者名稱與密碼；建議新建一個唯讀許可權的專用帳號供 iPad 使用。
3. **在漫畫膠囊掛載網路書架**：開啟漫畫膠囊書架側邊欄，選擇**新增網路書架 → WebDAV**，填入伺服器地址（區分 `http://` 與 `https://` 及連線埠號）、路徑、帳號和密碼，連線後即可直接瀏覽書架封面與目錄。

> 注意：網路書架（WebDAV/SMB 等）屬於 Pro 會員功能，免費版可先每週體驗 5 本本地匯入漫畫，具體價格以應用內購買頁為準。

## WebDAV 直讀夸克或 115 網盤會被限速嗎，需要網盤會員嗎？

是否限速主要取決於**網盤服務端的策略、網盤會員身分以及 AList/OpenList 是否開啟了代理或 302 重新導向**，而不是漫畫閱讀器本身。

- **夸克網盤**：普通免費使用者單次並發拉取大量小圖片時容易觸發頻寬波動或臨時風控，有網盤會員且在 AList 側啟用合適直鏈策略時，翻單頁 JPG/PNG 或按需讀取 ZIP/CBZ 體驗會明顯順滑。
- **115 網盤**：單次請求頻繁翻頁建議把預載入和縮圖掃庫控制得克制一些，避免短時間密集拉取幾十個大壓縮包封面觸發帳戶風控。
- **需要提前下載嗎**：如果網盤目前網路抖動或你在高鐵、飛機上，長按漫畫封面先下載到本地書架離線看，比線上硬扛限速省心得多。

## 網盤裡的散圖資料夾、ZIP/CBZ、RAR/CBR 哪種格式最流暢？

在 WebDAV 掛載情境下，**整理規範的單卷 `.cbz` 或 `.zip` 壓縮包流暢度最高**，散圖資料夾和 `.rar`/`.cbr` 都有明顯短板：

- **ZIP / CBZ（優先推薦）**：只需讀取檔案索引即可按需拉取目前頁及後幾頁快取，不用等整本傳完；單本建議控制在幾十 MB 到幾百 MB 的單卷大小。
- **RAR / CBR（不推薦串流存放）**：漫畫膠囊對 RAR/CBR 採用先下載到本地再解壓的流程，放網盤裡點開需要先整包拉取並留出本地空間；**7Z** 目前暫不支援。
- **零散圖片資料夾（幾百張 JPG 裸放）**：WebDAV 重新整理目錄和封面時需要逐個發 HTTP 請求，資料夾裡圖片太多會顯著拖慢清單載入速度。

## 如何保證 AList / OpenList 的 WebDAV 外網連線安全？

如果只是在家裡區域網路用，保持內網 IP 存取最安全；若需要在外網連回家裡的 AList/OpenList，請遵循三條底線：

1. **開啟 HTTPS 或走異地組網**：公網裸跑 HTTP 明文傳輸容易洩露 WebDAV 密碼和 Cookie；建議套 Nginx 反向代理加 HTTPS 憑證，或者直接走 Tailscale 虛擬內網連線。
2. **使用獨立子帳號和強密碼**：不要直接把擁有刪除和後台管理許可權的 AList Admin 帳號填進行動端，在使用者管理裡給 WebDAV 分配僅可讀對應漫畫目錄的子帳號。
3. **避免暴露不必要的管理連線埠**：僅放行需要的反向代理連線埠，定期更新 AList / OpenList 版本。

---

[前往 App Store 檢視漫畫膠囊](https://apps.apple.com/cn/app/id6737119574)。延伸閱讀：[飛牛 NAS 漫畫閱讀指南](/zh/fnos-manga-reader/)、[WebDAV 與 NAS 配置教學](/zh-TW/blog/webdav-smb-nas-manga-tutorial)、[百度網盤漫畫直讀方案](/zh-TW/blog/baidu-pan-manga-ipad)。
