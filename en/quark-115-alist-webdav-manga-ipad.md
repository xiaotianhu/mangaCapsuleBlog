---
id: quark-115-alist-webdav-manga-ipad
title: >-
  How to directly view comics in Quark Netdisk and 115 Netdisk on iPad?
  AList/OpenList WebDAV mounting Q&A
excerpt: >-
  When Quark Netdisk and 115 Netdisk lack a native direct connection, how to use
  AList/OpenList or fnOS to convert to WebDAV and mount to Manga Capsule on
  iPad, covering throttling, format selection, and security advice.
category: Q&A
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

**The core idea for directly viewing comics from Quark Netdisk or 115 Netdisk on iPad is to use AList / OpenList (or fnOS NAS) on a NAS, computer, or server to turn the cloud drive into a standard WebDAV service, then mount it as a bookshelf using Manga Capsule which supports WebDAV.** This way, ZIP, CBZ, EPUB and other comics don't need to be fully downloaded to the iPad; you can load and turn pages on demand.

This article is maintained by the Manga Capsule development team, updated December 2026. The following instructions are based on the current version's capabilities; button names and positions may change with system and version updates.

> **December 2026 Update**: **Manga Capsule 1.47** now includes native **Quark Drive (Beta)** mounting—scan a QR code inside the app to stream without setting up AList (see our [Quark Drive Native iPad Streaming Guide](/en/blog/quark-drive-manga-ipad)). If you use **115 Drive** or prefer aggregating multiple clouds on a home NAS, continue with the AList / OpenList WebDAV guide below.

## Why can't Quark Netdisk and 115 Netdisk be logged in directly in iPad manga apps?

Quark Netdisk and 115 Netdisk currently do not offer stable, public file listing and direct link authorization APIs to third-party readers like Baidu Netdisk, Aliyun Drive, or 123 Cloud Drive do. Their official apps also primarily provide a generic cloud drive view, with very limited support for right-to-left page turning, double-page stitching, white border removal, and CBZ/EPUB table of contents.

Therefore, a more reliable approach is to use a **WebDAV relay**: mount Quark or 115 into AList / OpenList (or fnOS which supports drive mounting), expose a standard WebDAV interface, and let Manga Capsule on iPad read it as a network bookshelf.

## How to use AList / OpenList or fnOS to convert Quark and 115 to WebDAV?

First deploy the relay, then fill in the WebDAV address in Manga Capsule to complete the mount. It only takes three steps in total:

| Plan Route | Target Users | Deployment Location | WebDAV Path Habit |
|---|---|---|---|
| **fnOS NAS + WebDAV / AList** | Already have a NAS at home or an old PC running fnOS | Local NAS always on | fnOS built-in WebDAV or container port `5244/dav` |
| **Computer / Cloud server running AList / OpenList** | No NAS yet, computer or lightweight cloud always on | Windows / Mac / Linux | `http(s)://your-address:5244/dav` |

1. **Add storage in AList / OpenList**: Follow the official docs to enter the Quark Netdisk or 115 Netdisk Cookie / Refresh Token, and confirm that the comic folders can be listed and images previewed in the web interface.
2. **Enable and test the WebDAV account**: Remember the WebDAV endpoint (usually with `/dav` suffix), username, and password; it's recommended to create a dedicated read-only sub-account for iPad.
3. **Mount a network bookshelf in Manga Capsule**: Open the bookshelf sidebar in Manga Capsule, choose **Add Network Bookshelf → WebDAV**, enter the server address (distinguish `http://` and `https://` and port number), path, account, and password. After connecting, you can directly browse the bookshelf covers and directories.

> Note: Network bookshelf (WebDAV/SMB, etc.) is a Pro member feature. The free version allows experiencing 5 locally imported comics per week. The specific price is subject to the in-app purchase page.

## Will WebDAV direct reading of Quark or 115 netdisk be limited in speed, and is a netdisk membership required?

Whether throttling occurs mainly depends on **the netdisk server's policy, netdisk membership, and whether AList/OpenList enables proxy or 302 redirect**, not the comic reader itself.

- **Quark Netdisk**: When regular free users concurrently fetch many small images at once, they may trigger bandwidth fluctuations or temporary risk control. With a netdisk membership and appropriate direct link strategy on the AList side, single-page JPG/PNG or on-demand ZIP/CBZ reading will be noticeably smoother.
- **115 Netdisk**: For frequent page flipping in a single session, it's advisable to keep prefetching and thumbnail scanning restrained to avoid intensive fetching of dozens of large archive covers in a short time, which could trigger account risk control.
- **Do you need to download in advance?**: If the netdisk network is unstable or you are on a high-speed rail or airplane, long-press the comic cover to download it to the local bookshelf for offline reading. This is much more reliable than struggling with throttling online.

## Which format, scattered image folders, ZIP/CBZ, or RAR/CBR, is the smoothest in a netdisk?

In a WebDAV mount scenario, **well-organized single-volume `.cbz` or `.zip` archives offer the best smoothness**, while scattered image folders and `.rar`/`.cbr` have notable drawbacks:

- **ZIP / CBZ (recommended)**: You only need to read the file index to pull the current page and a few following pages on demand, without waiting for the whole book to download. It's recommended to keep each volume between tens of MB and hundreds of MB.
- **RAR / CBR (not recommended for streaming)**: Manga Capsule uses a process of downloading to local first and then decompressing for RAR/CBR. Opening them from the netdisk requires downloading the entire package and having enough local space. **7Z** is currently not supported.
- **Scattered image folders (hundreds of JPGs)**: When refreshing the directory and covers via WebDAV, individual HTTP requests are sent for each image. Too many images in a folder will significantly slow down list loading.

## How to ensure the security of AList / OpenList WebDAV external connections?

If you only use it within a home LAN, keeping internal IP access is the safest. If you need to connect to your home AList/OpenList from the external network, follow these three ground rules:

1. **Enable HTTPS or use a virtual private network**: Running plain HTTP over the public internet can leak WebDAV passwords and cookies. It's recommended to set up Nginx reverse proxy with HTTPS certificates, or use Tailscale for a virtual LAN connection.
2. **Use a dedicated sub-account and strong password**: Do not directly use the AList Admin account (which has delete and backend management privileges) in your mobile app. In user management, assign a WebDAV sub-account with read-only access to the relevant comic directories.
3. **Avoid exposing unnecessary management ports**: Only forward the required reverse proxy ports, and regularly update AList / OpenList versions.

---

[Visit the App Store to see Manga Capsule](https://apps.apple.com/cn/app/id6737119574). Further reading: [fnOS NAS Manga Reading Guide](/zh/fnos-manga-reader/), [WebDAV and NAS Configuration Tutorial](/en/blog/webdav-smb-nas-manga-tutorial), [Baidu Netdisk Manga Direct Reading Solution](/en/blog/baidu-pan-manga-ipad).
