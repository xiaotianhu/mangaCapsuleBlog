---
id: manga-archive-page-order-password-rar-fix
title: >-
  How to Fix Manga Archive Page Order Chaos (1, 10, 11, 2), Encrypted Files Not
  Opening, or RAR Crashing?
excerpt: >-
  In-depth answers on manga archive page order chaos on iPad, differences
  between ZipCrypto and AES-256 encrypted ZIPs, RAR/CBR download and extraction
  limits, and troubleshooting for 7Z, nested archives, and split volumes that
  won't open.
category: Q&A
readTime: 6 min read
date: 2026年11月21日
dateModified: '2026-11-21'
tags:
  - CBZ
  - CBR
  - ZIP
  - 加密压缩包
  - 问答
image: 'https://mangacapsule.com/images/brokenfile.jpg'
author:
  name: Rainy
  avatar: 'https://mangacapsule.com/images/rainyavatar.jpg'
  role: Developer
---

**Page order chaos on iPad (e.g., `1, 10, 11, 2`) occurs because the original files lack zero-padded naming; for password-protected archives, Manga Capsule supports traditional ZipCrypto encrypted ZIPs with a password prompt and save, but AES-256 encrypted ZIPs and encrypted RARs are not yet supported; for large RAR/CBR archives that open slowly or crash, we recommend repacking them into single-volume CBZ/ZIP to avoid exhausting memory during full extraction.**

This article is maintained by the Manga Capsule development team and was updated in November 2026. The instructions below are based on the current version's capabilities; button names and locations may vary with system and version updates.

## Why does page order become 1, 10, 11, 2 instead of sequential?

This is because most archives sort images by pure string order or natural lexicographic order. If files are named like `1.jpg, 2.jpg ... 10.jpg`, character-by-character comparison places `"10"` before `"2"`.

- **Prevention and fix**: In a desktop renaming tool (such as macOS Finder batch rename, Windows PowerRename, or a manga organizer script), rename the images in a copy to zero-padded fixed-width numbers, e.g., `001.jpg`, `002.jpg` ... `010.jpg`, `120.jpg` (if more than 999 pages, use 4 digits like `0001.jpg`).
- **Same for chapter subdirectories**: If a volume collection contains subdirectories like `第1话`, `第2话` ... `第10话`, rename them to `001话`, `002话` ... `010话` to avoid chapter misordering.

## Can password-protected encrypted ZIP and RAR files be opened directly in Manga Capsule on iPad?

It depends on the archive's encryption algorithm and format:

| Archive type and encryption | Current support in Manga Capsule | Recommended action |
|---|---|---|
| **Standard ZipCrypto encrypted ZIP / CBZ** | **Supported**: On first open, a prompt asks for the password; once verified, the password for that book is remembered and stored encrypted | Confirm the password is correct; if you changed the password of the original file on cloud storage, simply re-enter it |
| **AES-256 (AES strong encryption) ZIP / CBZ** | **Not supported**: Opening is blocked with a message that the encryption method is unsupported | On a computer, use an extraction tool with the password to extract and recompress as an unencrypted or standard ZIP |
| **Encrypted RAR / CBR** | **Not supported** | First decrypt and extract on a computer, then repack into a regular ZIP/CBZ and import |

> Additional note: If you download a `.zip` encrypted with a third-party new algorithm from some site, and it extracts fine on Mac/Windows but reports an unsupported encryption method on mobile, it's likely because "AES-256 encryption" was selected. Repack it as an unencrypted or standard ZipCrypto ZIP.

## Why do RAR/CBR files from a few hundred MB to over 1 GB open slowly on iPad and even crash often?

Because the format characteristics differ: in Manga Capsule, **ZIP/CBZ support on-demand reading of the directory and individual page images**, resulting in very low memory usage; however, **RAR/CBR require a full download to the device and a local extraction process**. With large RAR collections using "solid compression (Solid Archive)", reading later pages may require sequentially decompressing a large amount of preceding data from the beginning.

If a single-file CBR over 1 GB is opened directly on an older iPad and exhausts memory, the system will force a crash. **The best practice is to keep original archives only on your computer; before transferring to NAS or an iPad, split them by volume into regular CBZ/ZIP files of 100–300 MB each** (disable solid compression; since images are already compressed, choosing "Store" for packaging actually gives the fastest reading).

## Why can't 7Z, split archives (e.g., .part1.rar), and multi-layer nested archives be opened?

These three types of file structures are beyond the direct parsing capabilities of mobile readers; they all need to be processed on a computer first:

1. **7Z / CB7 format**: Manga Capsule currently **does not support 7Z format**; renaming the extension to `.cbz` will not help. Please extract on a computer and repack as `.zip`/`.cbz`.
2. **Split archives (e.g., `.part1.rar`, `.z01`, `.7z.001`)**: A single split part lacks the full directory or requires multiple files to be reassembled; opening them individually on a mobile reader will inevitably cause errors. Place all related parts in the same directory on a computer, extract the actual files, then repack them.
3. **Multi-layer nested archives**: For example, a `合集.zip` containing dozens of `第01卷.zip` or `第01话.epub` files. Manga Capsule by default only recognizes image pages or one level of chapter directories inside an archive. Please extract the outer collection first, then import each volume individually.

## How to troubleshoot "file corrupted" errors after importing from cloud storage or the Files app?

The most common cause is that the file hasn't been fully downloaded. Follow these 4 steps to determine whether the source is corrupted or the import method is incorrect:

1. **Check the actual file size**: If a manga that should be 200 MB shows only a few KB after import, it's usually because the cloud drive only shared a shortcut (e.g., certain early cloud export methods). Download the full file from the cloud drive app first, then tap "Open with another app → Manga Capsule".
2. **Verify it's not an incomplete iCloud placeholder file**: In the Files app, check if there's a cloud download arrow next to the file icon; wait for the download spinner to finish before importing.
3. **Verify archive integrity on a computer**: Use an extraction software on your computer to run a "Test archive" to rule out corruption from an interrupted download.
4. **Watch for hidden system junk files**: Manga Capsule automatically filters out `__MACOSX` and hidden metadata files starting with `.`. If the archive contains no regular images like JPG/PNG/WebP, it will appear empty when opened.

---

[View Manga Capsule on the App Store](https://apps.apple.com/cn/app/id6737119574). Further reading: [CBZ/CBR Reader Guide](/zh/cbz-cbr-reader/), [Steps to Open CBZ/CBR on iPhone/iPad](/en/blog/cbz-cbr-open-iphone-ipad), [Common Causes of File Corruption](/en/blog/broken-file-faq).
