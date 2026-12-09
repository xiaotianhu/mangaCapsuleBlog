---
id: "quark-drive-manga-ipad"
title: "How to Stream Manga from Quark Drive on iPad & iPhone Without Downloading (2026)"
excerpt: "Manga Capsule 1.47 adds native Quark Drive (Beta) mounting on iOS and iPadOS. Scan to authorize without AList and stream ZIP, CBZ, and EPUB manga archives directly on iPad."
category: "Tutorial"
readTime: "4 min read"
date: "2026-12-09"
tags: ["Quark Drive", "Cloud Storage", "CBZ", "iPad", "Manga Reader", "Tutorials"]
image: "https://mangacapsule.com/images/cloud-folder.webp"
author:
  name: "Rainy"
  avatar: "https://mangacapsule.com/images/rainyavatar.jpg"
  role: "Developer"
---

# How to Stream Manga from Quark Drive on iPad & iPhone Without Downloading

**Starting in Manga Capsule 1.47, you can mount Quark Drive (Beta) directly on iPad and iPhone without setting up a separate NAS or AList WebDAV bridge.** After a quick QR authorization, your cloud `ZIP / CBZ / EPUB / PDF` manga folders appear as a visual bookshelf and stream page-by-page on demand without filling up local iPad storage.

> Note: Manga Capsule is a personal local and cloud manga reader and provides no manga content. Cloud bookshelf mounting requires Manga Capsule Pro (the free tier supports 5 local imports per week), and Quark Drive integration is currently in public beta.

## Why Use a Direct-Streaming Reader Instead of the Quark Drive App?

General cloud storage apps are built for file backups rather than comic reading, which causes three common headaches:
1. **Archive friction**: Multi-volume `.zip` and `.cbz` files either require cloud extraction (eating cloud quota) or full local downloads before you can read a single chapter.
2. **Missing manga layout tools**: No right-to-left Japanese manga direction, double-page spread pairing/splitting, or automatic white-margin cropping.
3. **Tight iPad storage**: A single long-running series can easily exceed 20–50 GB on a 64 GB or 128 GB iPad.

With native cloud streaming, archives stay in Quark Drive while Manga Capsule fetches only the archive index and the few pages you are currently reading.

## 3 Steps to Mount Quark Drive in Manga Capsule

Update **Manga Capsule** to **version 1.47+** from the App Store, then connect in under a minute:

1. **Open Network Bookshelves**: From the Bookshelf sidebar, tap **Add Network Bookshelf → Quark Drive (Beta)**.
2. **Authorize via QR Code**:
   - **Two devices (e.g., reading on iPad + Quark app on phone)**: Scan the embedded QR code directly with the Quark mobile app and confirm.
   - **Single device only**: Take a **screenshot** of the QR modal, open the Quark app's QR scanner → **Select from Photos**, confirm login, and switch back to Manga Capsule (an authorization-code paste fallback is also available if redirect is blocked).
3. **Browse & Stream**: Navigate into your manga folders—covers generate automatically, tap any volume to stream immediately, or long-press covers to download for offline flights and commutes.

## Native Quark Mount vs. AList WebDAV Bridge

Before 1.47, reading Quark Drive manga on iPad required self-hosting AList / OpenList (see our [Quark & 115 Drive AList WebDAV Q&A](/en/blog/quark-115-alist-webdav-manga-ipad)). Here is how the two approaches compare today:

| Comparison | 1.47 Native Quark Drive Mount | AList / OpenList WebDAV Bridge |
|---|---|---|
| **Setup Effort** | Zero server setup—scan QR in-app | Requires an always-on NAS, PC, or VPS |
| **Reading Away from Home** | Works anywhere immediately | Requires Tailscale VPN or HTTPS reverse proxy |
| **Multi-Cloud Aggregation** | Listed as a dedicated drive in sidebar | Can merge Quark, 115, and local disks into one tree |
| **Maturity** | Public Beta (actively refined) | Mature standard WebDAV protocol |

## Best Archive Formats for Cloud Manga Streaming

- **Recommended (`ZIP / CBZ` and `EPUB`)**: Supports reading the central directory and fetching individual pages via byte ranges—even 300 MB volumes open within seconds. Pack image files directly inside the ZIP (do **not** nest EPUBs, PDFs, or inner ZIPs inside another ZIP).
- **`PDF`**: Supported via Manga Capsule's streaming PDF pipeline, including vertical webtoon slice-scrolling.
- **Avoid for cloud streaming (`RAR / CBR / MOBI`)**: Due to solid/sequential archive structures, these formats must download completely to local cache before opening. `7Z` is not currently supported on network drives.

## FAQ

### Does Quark Drive streaming work on free Quark accounts, or is VIP required?
Manga Capsule does not restrict your Quark account tier, but download bandwidth and concurrent request limits are controlled by Quark Drive's servers. Smaller volumes work fine on free accounts, while a Quark membership noticeably improves cover scanning and preloading speed on large high-resolution scans.

### Can I hide my mounted Quark Drive bookshelf when someone borrows my iPad?
Yes—pair it with 1.47's new [Stealth Privacy Mode](/en/blog/hide-manga-privacy-mode-ipad). Enable Privacy Mode under **My → General Settings**, then tap **`⋯ → Hide Disk`** next to Quark Drive in the sidebar. Normal app launches will hide the drive completely until you unlock via the Home Screen icon long-press shortcut.

### Is QR authorization safe, and how do I report beta issues?
Login happens directly inside Quark's official web QR component—Manga Capsule never sees your plaintext password and never uploads your manga files to third-party servers. If you encounter directory or streaming issues during the beta, send logs anytime via **My → Feedback** inside the app.

---

> 📥 [Download Manga Capsule on the App Store](https://apps.apple.com/us/app/id6737119574)
>
> 🔗 Related Guides:
> - [Manga Capsule 1.47 Release Notes](/en/blog/release-log-1.47)
> - [Kavita iOS & iPad OPDS Streaming Guide](/en/blog/kavita-ios-client)
> - [123 Cloud Drive iPad Streaming Guide](/en/blog/123pan-manga-ipad)
> - [CBZ & CBR Reader Format Guide](/en/cbz-cbr-reader/)
