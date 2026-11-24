---
id: nas-manga-smb-webdav-slow-buffering-fix
title: >-
  How to Fix iPad SMB/WebDAV NAS Manga Lag, White Screen, or Spinner? Protocol
  Selection and Speed-Up Q&A
excerpt: >-
  Troubleshoot the real bottlenecks behind iPad mounting NAS to read manga with
  page-turn spinning, white screens, or slow loading; sort out the speed
  differences between SMB, WebDAV, and Komga (OPDS); clarify the streaming
  on-demand read boundaries for ZIP/CBZ, RAR/CBR, and PDF.
category: Q&A
readTime: 6 min read
date: 2026年11月21日
dateModified: '2026-11-21'
tags:
  - SMB
  - WebDAV
  - NAS
  - 卡顿排查
  - 问答
image: 'https://mangacapsule.com/images/stream-load.webp'
author:
  name: Rainy
  avatar: 'https://mangacapsule.com/images/rainyavatar.jpg'
  role: Developer
---

**When an iPad connected to NAS experiences spinning, white screens, or page-turn lag while reading manga, eight out of ten issues come from three places: the router is still on 2.4GHz Wi-Fi / NAS mechanical hard drive sleep wake-up latency, single images or entire volume files being too large, or mistakenly treating RAR/CBR that must be downloaded in full as a format that can be opened instantly on demand; organizing books into single-volume ZIP/CBZ, switching the iPad to 5GHz Wi-Fi, and using SMB on the LAN can significantly boost speed.**

This article is maintained by the Manga Capsule development team, updated November 2026. The following instructions are based on the current version's capabilities; button names and positions may change with system and version updates.

## Why does connecting to NAS to read manga still cause spinning or white screens even on the home LAN?

Feeling slow under the same home Wi-Fi? Typically there are four overlooked hardware and file reasons:

1. **Connected to 2.4GHz Wi-Fi or signal attenuation through walls**: The actual throughput of 2.4GHz is often only a few tens of Mbps and it is easily disturbed by Bluetooth and neighbor routers; make sure the iPad is connected to the router's 5GHz / Wi-Fi 6 band, and the speed difference will be immediately noticeable.
2. **NAS mechanical hard drive sleep wake-up**: If the book library is usually not accessed, the first wake-up after the hard drive sleeps will take 5–10 seconds for the spindle to spin up; during this time, refreshing covers and opening the first page will just wait and spin.
3. **Excessive single-page image resolution**: Some high-res doujinshi or original scans have single PNG images up to 15MB–30MB; turning a page is like instantly transmitting a large RAW photo; ordinary JPG/WebP images at 2000–3000px height are usually only 500KB–1.5MB, so the smoothness is on a completely different level.
4. **Format triggers full download instead of on-demand reading**: If you open `.rar` / `.cbr`, the reader must first download the entire file to the iPad before it can decompress the first page; the spinning is just waiting for the download.

## SMB, WebDAV, and Komga (OPDS) – which is faster for reading manga?

Choose based on usage location and library size; there is no single correct answer:

| Connection Method | Home LAN Recommendation | Remote/External Network Recommendation | Key Features |
|---|---|---|---|
| **SMB (Samba)** | **First choice (most direct)** | Only recommended within Tailscale or similar mesh networks | Lowest LAN transfer overhead, extremely fast on-demand reads for ZIP/CBZ |
| **WebDAV** | Recommended | **First choice (with HTTPS)** | Based on HTTP/HTTPS, easy to pass through reverse proxies and external firewalls, good compatibility |
| **Komga (OPDS)** | Recommended (strong for large libraries) | Recommended (with HTTPS / mesh) | Server-side pre-scraping generates small covers and catalogs, fastest for browsing thousands of books |

> A real boundary note on OPDS: Currently Manga Capsule has made relatively complete OPDS directory and pagination adaptations mainly for **Komga**; other third-party library servers have significantly different OPDS dialects. If you mainly organize manga by folder structure, directly mounting SMB or WebDAV is usually more convenient and less troublesome.

## Why can some compressed files or PDFs be opened instantly on NAS while others require constant waiting?

Because different formats have different underlying read strategies in Manga Capsule:

- **ZIP / CBZ, EPUB, and most PDFs that support Range requests**: Support on-demand chunked reading of index and current page data, and with preloading, you can basically "open and see the first few pages, then load subsequent pages while flipping." (Of course, streaming does not mean zero caching; it still occupies a small amount of local cache, and if the NAS server does not support HTTP Range for WebDAV, it will fall back to full-file fetching.)
- **RAR / CBR and some special-layout PDFs / iCloud Drive files**: You need to fully download the file to local before decompression or rendering; **especially for single RAR/CBR collections of several GB, the waiting time on NAS depends on the time to download the entire file over the LAN**.

## How to organize hundreds of GB of manga by directory and single volumes for smooth browsing?

Two simple organizational habits can boost loading speed several times:

1. **Avoid piling thousands of files into a single directory**: Every time NAS opens a folder, it must traverse the directory list and attempt to generate covers. It is recommended to create a second-level subdirectory like `MangaName/VolumeXX.cbz`; keep each folder within a few dozen to a hundred-plus files, and entering the directory will refresh quickly.
2. **Use single-volume CBZ/ZIP instead of huge collections of several GB**: Splitting into single volumes (about 50MB–300MB each) not only makes on-demand loading and partial offline downloads on NAS easier, but if one volume becomes corrupted, you only need to re-download that volume.

## How to tell whether the lag is from the NAS side, Wi-Fi speed, or iPad reader side?

Use a 1-minute three-step comparison to pinpoint the bottleneck:

1. **First, long-press the same file to download it to Manga Capsule's local bookshelf, then open it**: If flipping pages is instant locally, the reader's decoding is fine, and the bottleneck is in the network link or NAS transfer.
2. **Use the system's "Files" app to mount the same path and copy a 500MB file to the iPad**: If the transfer speed is significantly lower than 10–20MB/s, check whether the router is connected to 2.4GHz, whether the Ethernet cable is on a 100Mbps port, or whether the NAS CPU is running background transcoding/verification tasks.
3. **Compare with a standard ZIP/CBZ of the same size**: If ZIP is extremely fast and only a specific PDF or scan package lags, then that file itself has oversized single-page images or complex structure causing decoding delays.

---

[Go to the App Store to view Manga Capsule](https://apps.apple.com/cn/app/id6737119574). Further reading: [NAS Manga Reader Special](/zh/nas-manga-reader/), [Streaming Large Manga Collections on NAS](/en/blog/nas-stream-large-manga-ipad), [Komga Connection Guide](/en/blog/komga-ios-client).
