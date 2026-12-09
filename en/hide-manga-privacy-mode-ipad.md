---
id: "hide-manga-privacy-mode-ipad"
title: "How to Hide Manga Folders on iPad & iPhone: Stealth Privacy Mode Guide (2026)"
excerpt: "Want a private manga reader on iPad or iPhone without an obvious lock screen? Learn how Manga Capsule 1.47's Stealth Privacy Mode hides specific folders, books, or entire NAS/cloud drives behind a Home Screen shortcut."
category: "Tutorial"
readTime: "4 min read"
date: "2026-12-09"
tags: ["Privacy Mode", "Hide Manga", "iPad", "iOS", "Local", "NAS", "Tutorials"]
image: "https://mangacapsule.com/images/privacy-mode-guide.jpg"
author:
  name: "Rainy"
  avatar: "https://mangacapsule.com/images/rainyavatar.jpg"
  role: "Developer"
---

# How to Hide Manga Folders on iPad & iPhone: Stealth Privacy Mode Guide

**To hide private manga volumes, specific folders, or entire NAS and cloud bookshelves on iPad or iPhone, enable "Privacy Mode" in Manga Capsule 1.47 or later.** Unlike conventional locked apps that block the screen with a suspicious passcode prompt on launch, Manga Capsule opens directly into a normal, clean bookshelf by default. To reveal hidden content, **long-press the Manga Capsule icon on your Home Screen, tap "Enter Privacy Mode"**, and verify your gesture password.

> Note: Manga Capsule is a personal local and private-cloud manga reader and does not provide manga content. Your salted SHA-256 gesture hash and hidden item list are stored strictly locally inside the app's private iOS sandbox—never uploaded to external servers.

## Why Traditional App Lock Screens Feel Awkward on a Shared iPad

Most password-protected comic readers put a giant keypad or Face ID gate right at the front door. The moment a family member borrows your living-room iPad, or a friend glances over while you open the app, a locked manga app practically announces that you are hiding adult or private reading material.

Manga Capsule 1.47 uses a **hidden compartment (stealth)** approach instead:
- **Normal tap from the Home Screen**: No password prompt appears. The app opens smoothly and displays only your everyday, non-hidden manga collection.
- **Private unlock when you want full access**: Triggered discreetly from the iOS/iPadOS Home Screen quick-action menu with your gesture pattern, bringing hidden network drives and folders back into view for the current session.

![](https://mangacapsule.com/images/privacy-mode-guide.jpg)

## 3 Steps to Set Up Stealth Privacy Mode

Update **Manga Capsule** to **version 1.47+** from the App Store, then follow these steps:

### Step 1: Enable Privacy Mode & Draw Your Gesture Password
1. Open Manga Capsule and go to **My → General Settings**.
2. Toggle on **Privacy Mode** and draw a gesture pattern connecting at least 4 dots twice to confirm.
3. An interactive 3-scene guide card confirms that stealth protection is active.

### Step 2: Hide Entire NAS/Cloud Disks or Specific Folders & Books
Choose between two levels of hiding depending on how you organize your library:

| Hiding Scope | Exact Menu Path | Best Use Case |
|---|---|---|
| **Hide Entire Network Disk** | Open Bookshelf Sidebar → Tap **`⋯`** next to an SMB / WebDAV / OPDS / Cloud source → **Hide Disk** | You keep private manga on a dedicated NAS share, [Kavita](/en/blog/kavita-ios-client) / [Komga](/en/blog/komga-ios-client) library, or cloud drive |
| **Hide Specific Books or Folders** | **Long-press** books or folders on any bookshelf to enter multi-select → Tap **Hide** on the bottom toolbar | Your main local or network bookshelf mixes everyday series with specific folders or volumes you want hidden |

*Tip: While unlocked in Privacy Mode, hidden disks and book covers display a small eye badge so you can tell at a glance what is hidden and tap **Unhide** anytime.*

### Step 3: Re-lock Automatically & Unlock via Home Screen Long-Press
- **Automatic re-locking**: Swipe Manga Capsule closed from the app switcher. Every cold launch automatically starts in the **locked (hidden) state**—hidden items stay invisible across bookshelves, search results, and recent reading lists.
- **Unlocking**: Return to your iPhone or iPad Home Screen, **long-press the Manga Capsule app icon**, tap **Enter Privacy Mode**, and draw your gesture password.

## FAQ

### Are locally hidden manga files still visible inside Apple's built-in "Files" app?
Files imported into the Local bookshelf live inside `On My iPad / On My iPhone → Manga Capsule` so you can easily manage transfers via USB or the iOS Files app. If you want **zero trace inside the iOS Files app as well**, store your private manga on a network source (SMB, WebDAV, [Kavita OPDS](/en/blog/kavita-ios-client), or a cloud drive) and use **Hide Disk**—keeping raw archive files completely off local public folders.

### Do global search or "Recent Reading" accidentally expose hidden manga?
No. Whenever Privacy Mode is in its default locked state, directory listings, keyword search results, and recent reading history all pass through the privacy filter in real time. Hidden folders, subfolders, and network drives will never appear until unlocked.

### What happens if I turn off Privacy Mode temporarily or forget my gesture password?
To turn off Privacy Mode, go to **My → General Settings**, toggle off **Privacy Mode**, and verify your current gesture once (your hidden item markers are preserved so re-enabling Privacy Mode later restores them automatically). Please remember your pattern carefully: because the gesture is hashed locally with a random salt (SHA-256) and no server account backdoor exists, our team cannot remotely reset a forgotten password.

### Does Privacy Mode work on Mac (Apple Silicon)?
Yes. When running Manga Capsule on an M-series Mac, you can configure your gesture password in General Settings and right-click the Manga Capsule icon in the macOS Dock to access the **Enter Privacy Mode** quick action.

---

> 📥 [Download Manga Capsule on the App Store](https://apps.apple.com/us/app/id6737119574)
>
> 🔗 Related Guides:
> - [Manga Capsule 1.47 Release Notes](/en/blog/release-log-1.47)
> - [How to Read Local Manga on iPad & iPhone](/en/blog/how-to-read-local-manga-with-manga-capsule)
> - [WebDAV & SMB NAS Manga Streaming Tutorial](/en/blog/webdav-smb-nas-manga-tutorial)
> - [Complete iPad Manga Reader Guide](/en/ipad-manga-reader/)
