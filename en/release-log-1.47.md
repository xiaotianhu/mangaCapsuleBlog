---
id: "release-log-1.47"
title: "Manga Capsule 1.47 Released: Stealth Privacy Mode, Cover Showcase, Kavita Sync & Mac Fixes"
excerpt: "Manga Capsule 1.47 brings a stealth Privacy Mode for hiding manga folders and NAS disks, a Cover Showcase screensaver, native Kavita OPDS streaming with progress sync, Quark Drive beta, and Mac reader improvements."
category: "Public"
readTime: "3 min read"
date: "2026-12-09"
tags: ["Release Notes", "Manga Reader", "iPad", "iOS", "Kavita", "Tools"]
image: "https://mangacapsule.com/images/blog-release-log.jpg"
author:
  name: "Rainy"
  avatar: "https://mangacapsule.com/images/rainyavatar.jpg"
  role: "Developer"
---

## Manga Capsule 1.47 Released~

We packed December's update with features you have been asking for—plus one cozy visual feature I couldn't resist building myself. Version 1.47 brings a stealth **Privacy Mode**, a new **Cover Showcase** mode for your bookshelf, **Kavita** OPDS streaming with progress write-back, **Quark Drive (Beta)**, local book export, and a wave of Mac and reader refinements.

### True Stealth "Privacy Mode"

Many readers asked for a password lock, but traditional app locks have an obvious flaw: popping up a passcode screen the moment someone taps the app practically announces *"I'm hiding something in here."*

So we designed **Privacy Mode** around a hidden-compartment concept instead:

Once you enable **Privacy Mode** under **My → General Settings** and draw your gesture password, every normal launch opens a completely clean, ordinary bookshelf. Anything you marked as hidden leaves zero trace—no lock screen prompt, no blurred placeholders, and no leaks in search or recent history.

When you want to access your full library, simply **long-press the Manga Capsule icon on your iOS/iPadOS Home Screen, tap "Enter Privacy Mode"**, and draw your gesture pattern.

![](https://mangacapsule.com/images/privacy-mode-guide.jpg)

You can hide content at two levels:
- **Hide entire network disks**: Tap the `⋯` menu next to any SMB, WebDAV, OPDS, or cloud drive in the sidebar and choose **Hide Disk**.
- **Hide individual books or folders**: Long-press items on your bookshelf to multi-select, then tap **Hide** on the bottom toolbar.

Check out our full [iPad & iPhone Stealth Privacy Mode Setup Guide](/en/blog/hide-manga-privacy-mode-ipad) for step-by-step tips.

### New "Cover Showcase" Mode on the Bookshelf

You will spot a new Play (`▶`) button in the top-right corner of the bookshelf—tap it to enter **Cover Showcase**.

If you have hundreds of manga volumes sitting on a NAS or iPad, 99% of those covers rarely get seen. Cover Showcase turns the current directory into a living cover gallery with **6 layout styles** (Collage Wall, Grid Wall, Stack Gallery, Holo Gallery, 3D Holo Card, and Coverflow Frame), **3 color atmospheres** (Paper, Midnight, Coffee), an optional **raindrop window** overlay, and an editorial desk clock. Prop your iPad on a stand while working and it becomes a digital manga art frame. (Directories with fewer than 5 books automatically preview with built-in demo covers.)

### Native Kavita Support & Local Book Export

Self-hosted manga server fans: alongside Komga, Manga Capsule now natively supports **Kavita**!

Under **Add Network Bookshelf → Add OPDS (Komga / Kavita)**, you can either enter your Kavita server URL + username/password directly (the app automatically exchanges your API key), or paste your `/api/opds/{apiKey}` URL with blank credentials. Even better, 1.47 adds **HTTP Range on-demand streaming** (so large CBZ/ZIP volumes open immediately without waiting for a full download) and **automatic reading progress sync back to Kavita**. Read the full [Kavita iOS & iPad Setup Guide](/en/blog/kavita-ios-client).

In addition, books stored on your **Local** bookshelf can now be multi-selected and exported via the system **Share** sheet (AirDrop, Files, and more).

### Quark Drive Support (Beta)

We added direct **Quark Drive (Beta)** mounting under **Add Network Bookshelf**, complete with an embedded QR login flow and on-demand ZIP/CBZ/EPUB streaming. See our [Quark Drive iPad Streaming Guide](/en/blog/quark-drive-manga-ipad) if you store archives there—and since it is currently in beta, please send feedback if you run into any quirks!

### Reader "More Options" & Mac Fixes

Inside the reader settings panel, a new **More Options** section brings together quick manual **Single / Double Page** layout switching, a **Shift Half-Page** toggle for realigning double-page spreads, and **Upload Cover** directly from your system Photo Library.

For Mac users (running on Apple Silicon), we fixed:
- Full-screen window display glitches;
- Drag-and-drop and "Open With" batch imports (including automatic manga file extension filtering when dropping entire folders);
- Blurry gray overlays on long-press zoom and center-seam lines in double-page panning mode.

### Local Import, Membership Restore & Sync Stability

Finally, we fixed edge-case local file import bugs, rewrote Apple membership restoration (with an extra cloud order verification fallback in the diagnostics log view), hardened iCloud reading progress sync, and turned the in-app release notice card into a 3D animated pixel-matrix flip card as a little year-end Easter egg~

If you enjoy the update, a 5-star review on the App Store means the world to an indie team. Feel free to send bug reports or ideas anytime via in-app feedback! ❤️
