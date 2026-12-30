---
id: "release-log-1.48"
title: "Manga Capsule 1.48 Released: Auto Page Turn, Custom Folder Covers, Quick Privacy Toggle & Format Fixes"
excerpt: "Manga Capsule 1.48 adds hands-free Auto Page Turn, custom folder covers, a long-press sidebar logo shortcut for Privacy Mode, Aliyun Drive sorting and streaming fixes, plus ZIP64, EPUB, PDF and reading progress improvements."
category: "Public"
readTime: "3 min read"
date: "2026-12-30"
tags: ["Release Notes", "Manga Reader", "iPad", "iOS", "Comic Reader", "Tools"]
image: "https://mangacapsule.com/images/blog-release-log.jpg"
author:
  name: "Rainy"
  avatar: "https://mangacapsule.com/images/rainyavatar.jpg"
  role: "Developer"
---

## Manga Capsule 1.48 Released~

Happy New Year! Thank you for spending another year reading with Manga Capsule, and for all your support~

Our first update of the year focuses on the small everyday things: Auto Page Turn so your hands can rest, custom folder covers, a quick Privacy Mode toggle on the sidebar logo, plus Aliyun Drive and comic format fixes. Let's dig in~

### Read Hands-Free with Auto Page Turn

Readers kept asking: when eating, lounging, or keeping hands warm in winter, can the app turn pages on its own? It's finally here.

- iPhone: while reading, open the bottom settings bar → **More Options** (•••) → **Auto Page Turn** slider;
- iPad / Mac: open the reader settings panel → expand **More Options** at the bottom → **Auto Page Turn** slider.

Interval 0–15 seconds in 0.5-second steps (0 = off). Pan and page-curl modes turn single/double pages automatically, waiting for the current image to finish loading before restarting the full interval so you never land on a blank page. Continuous scroll (vertical/horizontal webtoon) and PDF slice mode advance smoothly by about 4/5 of a screen (80%) each time.

- After setting an interval it starts paused; closing the panel shows a translucent card with **Resume**, **Open Menu**, and **Turn Off Auto Page Turn**;
- Tap anywhere on screen to pause instantly—no accidental page turn, no menu popping up;
- The screen stays awake while active and pauses automatically in the background;
- At the end of a book it turns off without covering **Next Book**; opening the next book resumes with the same interval.

Auto Page Turn is free for everyone—no membership required.

### Custom Covers for Your Folders

Default folder covers get stale and are hard to tell apart. Now you can customize them:

1. Long-press a folder to enter multi-select → tap **Set Cover** in the bottom toolbar → **Choose Photo**, or pick an existing cover from a comic/subfolder inside that folder;
2. Open the folder, long-press a comic → tap **Parent Cover** in the bottom toolbar to use its cover for the folder.

The crop frame is fixed at 1:1.55, with pinch-to-zoom, drag to reposition, and 90° rotation.

- Works with Local shelves and non-OPDS storage (SMB, WebDAV, iCloud, Aliyun Drive, Baidu Netdisk, Quark Drive, 123 Cloud Drive, Dropbox, Google Drive); OPDS (Komga / Kavita) is not supported yet;
- Stored locally on this device only: clearing cache won't remove it, renaming a disk migrates it automatically, but there is no cross-device sync yet;
- No separate "Restore Default Cover" button in this version—pick a new image to overwrite it.

We also fixed same-named folders on different disks showing the wrong cover.

### Quick Privacy Mode Toggle from the Sidebar Logo

The 1.47 Home Screen shortcut (long-press the app icon → enter Privacy Mode) remains, but iOS Face ID App Lock can restrict that quick-action menu. So 1.48 adds a sidebar shortcut.

Open the bookshelf's left sidebar (drawer sidebar on iPhone, left sidebar on iPad) and long-press the **Manga Capsule** logo at the top for about 0.6 seconds:
- Locked: the logo gently shakes with haptic feedback and opens the gesture password screen. Once verified, hidden items appear and a subtle eye badge shows at the logo's bottom-right;
- Unlocked: long-press again to exit and re-lock immediately, no password needed (a hidden folder sends you back to a safe place);
- Privacy Mode off: long-press does nothing and leaves no hint.

New to Privacy Mode? See our [Privacy Mode guide](/en/blog/hide-manga-privacy-mode-ipad).

### Smoother Aliyun Drive Sorting & Loading

- File name/created date (asc/desc) sorting now uses Aliyun Drive's server-side paginated sort parameters—no more jumping order or mixed pages;
- Fixed skipped pages when background refresh/prefetch overwrote the pagination cursor;
- Fixed single-page refresh deleting local records for other books in the same folder (progress, favorites, custom covers);
- Hardened HTTP Range streaming with dedicated connections, response validation, and coalesced concurrent direct-link refreshes.

Setting up Aliyun Drive for the first time? See our [setup guide](/en/blog/aliyun-drive-manga-ipad).

### Better Compatibility Across Comic Formats

- ZIP / CBZ now supports ZIP64 streaming for huge archives, breaking the classic 4GB / 65,535-file limits; unsupported encrypted archives show a clearer message;
- EPUB multi-image collections fixed: all pages in a chapter now show in reading order instead of only the first;
- PDF webtoon slice mode can open the next book directly, resetting reading mode and direction after switching;
- Long-image/webtoon scroll anti-mistouch: tap-to-turn is disabled while scrolling vertically (external keyboards and volume keys still work);
- Double-page split and spread merge polish: split detection moved to the background to cut opening lag, and an occasional upward shift when merging the next page is fixed. The iPhone bookshelf now locks to portrait to prevent accidental rotation (reader, Cover Showcase, and landscape on iPad / Mac / Duo are unaffected).

See our [double-page split & merge guide](/en/blog/manga-double-page-split-merge) for the full walkthrough, and this [PDF webtoon reader comparison](/en/blog/best-pdf-webtoon-ios-reader) if you read webtoons as PDFs.

### Reading Progress & Other Fixes

- Fixed reading progress occasionally missing after the first read of a new book returns to the shelf;
- Fixed root-directory book path misalignment; manual **Clear Cache** now merges and cleans historical duplicates while keeping progress, favorites, and custom covers;
- Fixed stale tasks from the previous session clearing pages after switching books;
- **Next Book** now skips subfolders, loose images, and books hidden in Privacy Mode;
- Mac settings hides the inapplicable custom icon entry, plus minor polish to storage icons and Quark Drive prompts.

We'll keep polishing at our own pace in the new year, hoping every update makes reading a little nicer. If 1.48 feels good to use, a five-star review on the App Store would mean a lot; and if you find a bug or have an idea, send it via in-app feedback anytime. Sending love ❤️
