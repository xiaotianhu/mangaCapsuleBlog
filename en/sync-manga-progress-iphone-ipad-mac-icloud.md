---
id: sync-manga-progress-iphone-ipad-mac-icloud
title: >-
  How to Sync Manga Reading Progress on iPhone, iPad, and M-chip Macs?
  Multi-Device Reading Q&A
excerpt: >-
  Explaining how to use Manga Capsule to sync reading progress and bookshelf
  configuration across iPhone, iPad, and M1/M2/M3/M4 chip Macs, comparing
  cross-device experiences of iCloud Drive, NAS, and cloud drives, as well as
  the limits of RAR/iCloud downloads.
category: Q&A
readTime: 6 min read
date: 2026年11月21日
dateModified: '2026-11-21'
tags:
  - 多设备同步
  - iCloud
  - Mac
  - iPad
  - 问答
image: 'https://mangacapsule.com/images/devices-hero.webp'
author:
  name: Rainy
  avatar: 'https://mangacapsule.com/images/rainyavatar.jpg'
  role: Developer
---

**To sync your manga reading progress across iPhone, iPad, and M-series (M1/M2/M3/M4) Macs, two key elements must work together: first, use Manga Capsule's cloud sync to sync reading progress and encrypted storage settings across devices; second, keep manga files on a shared storage source (NAS, cloud drive, or iCloud Drive directory) rather than importing them locally on a single device.**

This article is maintained by the Manga Capsule development team and was updated in November 2026. The following instructions are based on the current version; button names and positions may change with system and version updates.

## Why do many people finish a chapter on iPad, then switch to iPhone or Mac and can't find the last page?

There are two common reasons: either you only used "Import Files" on one device to copy the package into its local sandbox (the other device has no corresponding storage path to match), or the two devices are connected to storage sources with different names/directory structures, or you only browsed locally on an older version without letting the same account's cloud sync pull updates.

## Can M1/M2/M3/M4 chip Macs directly install Manga Capsule and sync reading?

Yes; Macs with Apple Silicon (M1/M2/M3/M4, etc.) support downloading and running the "Designed for iPad" version of Manga Capsule directly from the App Store.

- **Window adaptation and keyboard shortcuts**: Versions 1.45 and later have adapted for window size changes on newer systems, with single/double page switching. On Mac, enlarging the window shows double pages by default, while narrowing it shows single pages; you can also easily turn pages with the keyboard arrow keys.
- **Mac iCloud directory mounting**: Since version 1.45, the issue where Macs couldn't read iCloud directory content in iPad compatibility mode has been fixed, and browsing now works normally.

## What exactly does Manga Capsule's cross-device sync include, and what doesn't it sync?

First, understand the difference between "metadata sync" and "transferring multi-GB manga files" to avoid confusion:

- **Data that syncs automatically**: book reading page progress, recent reading history, and your network storage source configuration (storage settings are encrypted with **AES-GCM** on the client before upload).
- **Files that are not directly transferred between devices**: large local packages (hundreds of MB or several GB) that you transfer via Wi-Fi or copy into the iPad's local sandbox from a computer will not be automatically sent to another iPhone via the sync service. To continue reading on any device at any time, the manga source files themselves need to be stored in a location accessible to all devices.

## For seamless cross-device reading, which is best: NAS, cloud drive, or iCloud Drive?

Each of the three shared storage paths has its own limits; simply choose based on your device and network environment:

| Storage Location | Seamless cross-device reading experience | Streaming on-demand read limits | Best for whom |
|---|---|---|---|
| **NAS (SMB / WebDAV / Komga)** | **Most stable and fastest** (identical directory paths, instant connection across three devices) | ZIP/CBZ/EPUB and most PDFs can be read on demand; RAR/CBR need to be downloaded first | Users with manga collections exceeding 100GB who keep a NAS at home |
| **Cloud drive (Baidu / Alibaba Cloud Drive / 123 Cloud Drive)** | **Convenient across networks** (continue reading on iPhone while on the subway, for example) | Affected by cloud drive bandwidth and speed limits; RAR/CBR etc. still require downloading | Users without a NAS who prefer to keep all manga in cloud drives |
| **iCloud Drive folder** | Natural integration with Apple ecosystem; zero server maintenance | **Note: files connected via iCloud must be fully downloaded before opening**, and you need to consider your iCloud storage quota | Apple enthusiasts with modest libraries (a few GB to tens of GB) who don't want to set up a NAS |

> Additional note: Since network mounting and multi-device cloud services are mostly Pro features, actual availability and regional pricing are subject to the in-app membership interface.

## How to troubleshoot sync failures or missing progress across devices?

If another device doesn't jump to the last page when opened, follow these three steps to check:

1. **Confirm all devices are logged into the same account and have sync enabled**: Check that iPhone, iPad, and Mac are logged in with the same account and that the network can trigger pull and push updates.
2. **Confirm each device opens the same storage source directory**: If you use SMB `192.168.1.10/manga` on iPad, but create a different path with a different name or directory hierarchy on iPhone, the match records may diverge.
3. **Pause a few seconds before closing the reader or switching to background**: Manga Capsule syncs progress after throttling page turns; return to the bookshelf or wait a moment before locking the screen. On the other device, refresh the list page to see the latest progress.

---

[View Manga Capsule on the App Store](https://apps.apple.com/cn/app/id6737119574). Further reading: [iPad manga reader guide](/zh/ipad-manga-reader/), [NAS manga reader guide](/zh/nas-manga-reader/), [All version update logs](/zh/updates/).
