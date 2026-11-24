---
id: chunky-panels-comicshare-alternative-ipad
title: >-
  Chunky Discontinued, Panels Subscription Expensive? Q&A on Alternatives for
  Reading Local and NAS Manga on iPad in 2026
excerpt: >-
  Addressing the discontinuation of Chunky Comic Reader, Panels subscription
  costs, and limitations of legacy apps like ComicShare, this objectively
  compares alternative manga readers for iPad in 2026 covering local storage,
  SMB, WebDAV, cloud drives, and Komga.
category: Q&A
readTime: 6 min read
date: 2026年11月21日
dateModified: '2026-11-21'
tags:
  - Chunky替代
  - Panels替代
  - ComicShare
  - 选购指南
  - 问答
image: 'https://mangacapsule.com/images/blog/ios-reader-top5_0.jpg'
author:
  name: Rainy
  avatar: 'https://mangacapsule.com/images/rainyavatar.jpg'
  role: Developer
---

**If your Chunky Comic Reader faces compatibility issues due to discontinuation, you find Panels' premium subscription too expensive, or you want to migrate from legacy clients, there are two main paths on iPad: for pure local + overseas cloud drives/OPDS, choose Panels or YACReader/KMReader; for heavy reliance on SMB/WebDAV direct NAS connections, domestic cloud drives (Baidu/Ali/123), AI upscaling for older manga, and cross-device resume reading, Manga Capsule or Keda Reader is more convenient.**

This article is maintained by the Manga Capsule development team, updated November 2026. The following comparison only addresses publicly known common capabilities; actual feature details are subject to each app's current version and App Store descriptions.

## After Chunky Comic Reader stopped updating, what should you use for local and SMB manga on iPad?

Veteran users liked Chunky for three core reasons: reliable import of local CBZ/CBR/PDF, direct SMB connection to NAS folders, and a clean, uncluttered interface. Among today's iOS readers, the ones closest to this original folder-based workflow while maintaining frequent system adaptations (including iPadOS split view and new device resolutions) are **Manga Capsule**, **ComicGlass**, and **Keda Reader**.

## Who do Panels, ComicShare, Keda Reader, and Manga Capsule suit respectively?

These four products, which appear most frequently on Tieba, Reddit, and Xiaohongshu, have completely different focuses. Simply match them to your source location and habits:

| Aspect | Panels | ComicShare | Keda Reader | Manga Capsule |
|---|---|---|---|---|
| **UI aesthetics & local western manga/CBZ experience** | Excellent, modern beautiful bookshelf | More utilitarian tool style | Feature-dense, practical | Modern bookshelf with custom covers |
| **NAS direct connection (SMB / WebDAV)** | Pro subscription focuses on cloud drives/OPDS | Legacy support for SMB / WebDAV | Supports multiple remote protocols and cloud drives | Native support for **SMB / WebDAV** direct network bookshelf |
| **Domestic cloud drive support (Baidu/Ali/123)** | Essentially missing | Some cloud drives require tinkering | Broad support | Native support for direct connection to Baidu, Ali, and 123 cloud drives |
| **AI upscaling enhancement** | No on-device upscaling | None | Built-in Waifu2x and other enhancements | Built-in on-device **CoreML + RealESRGAN** local upscaling |
| **Komga (OPDS) support** | Good support | Limited | Partial support | Adapted OPDS catalog and pagination for **Komga** |
| **Free experience boundary** | Basic usable, advanced requires subscription | Paid unlock for full features | Basic free, advanced paid | Free to read 5 local manga per week, online/Pro features available on demand |

## What if you just want to directly connect to NAS folders (SMB / WebDAV) on iPad without running a server?

Many users don't want to install Docker, configure scraping, and enforce directory naming conventions on their Synology or UGREEN NAS just to read manga; in this scenario, **directly using an SMB or WebDAV client that supports native file directory mapping** saves the most time.

After adding a SMB or WebDAV network bookshelf directly in Manga Capsule, you can browse book covers by the folder hierarchy you originally organized on your hard drive; **ZIP / CBZ, EPUB, and most PDFs support on-demand streaming loading** (still using local cache), while **RAR / CBR and some PDFs require full download to local storage before decompression or reading**—if you notice that large archives take time to open when migrating from Chunky, first check if it's a `.cbr`/`.rar` file.

## If you're already running Komga on your NAS, how to choose a client on iPad?

If you've already set up Komga on your NAS and completed series/volume metadata scraping:

- **Prefer lightweight English-native / pure Komga client**: consider **Panels**, open-source **KMReader**, or directly use the Safari web app PWA.
- **Also need to connect to Baidu/Ali/123 cloud drives, plus loose SMB folders not in Komga**: **Manga Capsule** combines Komga (OPDS) with native SMB / WebDAV, local import, and AI upscaling in one app, reducing switching costs.

## Before migrating to a new reader, how to ensure tens or hundreds of GB of manga files stay organized without duplicate storage?

The biggest fear when switching software is copying hundreds of manga into duplicate copies on the iPad itself. I suggest these 3 steps for a painless switch:

1. **Keep original archives uniformly on NAS / cloud drive / external hard drive**: don't store only in the old app's sandbox; ensure you have an original library independent of the Files app or on your NAS.
2. **First test with 3–5 representative formats**: choose 1 single-volume CBZ, 1 PDF, 1 EPUB (or an additional CBR if you have many) to verify page-turn direction, double-page alignment, and online loading in Manga Capsule; confirm it feels right before switching your daily main library.
3. **Delete the old app's local cache after verification**: once you confirm the old reader on iPad is no longer needed, uninstall it to instantly free up tens of GB of local storage.

---

[View Manga Capsule on the App Store](https://apps.apple.com/cn/app/id6737119574). Further reading: [5 iOS manga reader comparisons](/en/blog/ios-manga-reader-recommendations), [Keda vs Manga Capsule comparison](/en/blog/keda-vs-manga-capsule-comparison), [Komga connection guide](/en/blog/komga-ios-client).
