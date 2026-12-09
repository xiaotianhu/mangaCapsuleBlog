---
id: "kavita-ios-client"
title: "Kavita iOS App & iPad Client: Stream CBZ/EPUB via OPDS with Progress Sync (2026)"
excerpt: "Looking for a native Kavita iOS app? Manga Capsule 1.47 adds dedicated Kavita OPDS integration on iPad and iPhone with direct username/password login, HTTP Range streaming, and automatic reading progress sync."
category: "Tutorial"
readTime: "5 min read"
date: "2026-12-09"
tags: ["Kavita", "Komga", "NAS", "OPDS", "CBZ", "iPad", "Tutorials"]
image: "https://mangacapsule.com/images/blog/komga-ios-client_0.jpg"
author:
  name: "Rainy"
  avatar: "https://mangacapsule.com/images/rainyavatar.jpg"
  role: "Developer"
---

# Kavita iOS App & iPad Client: How to Stream Your Kavita Manga Server on iPhone & iPad

**Kavita does not have an official native iOS or iPadOS app**—its built-in option is the mobile web reader or third-party OPDS clients. While the web UI works in Safari, it lacks offline caching, on-device Waifu2X AI upscaling, auto margin cropping, and native double-page spread splitting; meanwhile, generic OPDS readers usually force you to wait for an entire 500 MB CBZ to download before opening page 1 and fail to sync reading progress back to Kavita.

Starting in **Manga Capsule 1.47**, we added **native Kavita integration** on iOS and iPadOS: supporting **direct username/password login**, **HTTP Range on-demand streaming** (instant page-by-page opening without PSE), and **automatic reading progress write-back to your Kavita server**.

> Note: Manga Capsule is a personal local and self-hosted server manga reader and does not provide any manga content. Network bookshelves (OPDS / SMB / WebDAV) are part of Manga Capsule Pro.

## Option 1: Connect Kavita Natively via OPDS (Upgraded in 1.47)

Connecting via OPDS preserves the exact Libraries, Series, Volumes, and Reading Lists you curated inside Kavita.

Update Manga Capsule to **1.47 or later**, open the Bookshelf sidebar, tap **Add Network Bookshelf → Add OPDS (Komga / Kavita)**, and use either connection method below:

### Method A: Server Root URL + Username & Password (Recommended)
1. **Server URL**: Enter your Kavita base address, e.g. `http://192.168.1.100:5000` (`5000` is Kavita's default port, or use your HTTPS reverse-proxy domain).
2. **Username & Password**: Enter your regular Kavita web login credentials.
3. Tap Connect—Manga Capsule automatically authenticates with Kavita, retrieves your OPDS API key behind the scenes, and mounts your catalog.

### Method B: Paste Your Full Kavita OPDS API Key URL
1. In the Kavita web interface, open **User Settings → 3rd Party Clients** and copy your **OPDS URL** (`http://your-host:5000/api/opds/your-api-key`).
2. Paste that full URL into the **Server URL** field in Manga Capsule—you can **leave Username and Password blank** and save directly.

### What Manga Capsule 1.47 Fixes Over Standard OPDS Readers

Traditional OPDS v1 acquisition links serve whole-file downloads, which made large manga archives painful on iPad. Version 1.47 solves both long-standing bottlenecks:

- **HTTP Range On-Demand Streaming**: Even when a book has no Page Streaming Extension (PSE), Manga Capsule uses HTTP Range requests on `ZIP / CBZ / EPUB / PDF` archives to fetch only the central directory index and the pages you are actively viewing. Multi-hundred-megabyte volumes open in seconds, and closing a book cleanly cancels in-flight requests with zero orphan background downloads.
- **Automatic Reading Progress Sync**: As you flip pages on your iPad or iPhone, Manga Capsule writes your current page progress back to Kavita automatically—so opening Kavita in your desktop browser picks up right where you left off.

## Option 2: Mount the Underlying NAS Folder Directly via SMB or WebDAV

Like Komga, Kavita indexes manga folders stored on your NAS (Synology, Unraid, TrueNAS, UGREEN, fnOS, etc.). If your files are already neatly organized in `Series Name / Vol.01.cbz` folders, you can also mount the share directly via **SMB** or **WebDAV** (with automatic local Bonjour discovery).

## Kavita OPDS vs. Direct SMB/WebDAV Mount: Which Should You Choose?

| Feature | Kavita OPDS (1.47 Native) | Direct SMB / WebDAV Mount |
|---|---|---|
| **Kavita Series, Collections & Metadata** | ✅ Preserves Kavita library hierarchy | Uses raw NAS folder hierarchy |
| **Two-Way Progress Sync with Kavita Web** | ✅ Syncs reading progress back to Kavita | ❌ Syncs across Apple devices via iCloud only |
| **Large CBZ / ZIP Opening Speed** | ✅ Instant HTTP Range streaming | ✅ Instant native streaming |
| **Visibility of Newly Added Files** | Appears after Kavita library scan | ✅ Immediate upon folder refresh |
| **Server Dependency** | Requires Kavita container online | Only requires NAS file sharing |

In short: **if you actively curate metadata in Kavita and switch between Kavita's desktop web UI and your iPad, use Option 1 (OPDS)**. If you purely read across Apple devices (iPhone, iPad, Mac) from simple folders, SMB/WebDAV is just as fast—and you can mount both side by side.

## FAQ

### Why do some archives in Kavita still download the entire file before opening?
Streaming behavior depends on the archive container format. **`ZIP`, `CBZ`, `EPUB`, and `PDF`** support random-access HTTP Range streaming so pages load immediately. **`RAR / CBR` and `MOBI`** formats cannot be randomly streamed page-by-page over HTTP due to solid/sequential compression structures, so the app downloads the full file to local cache first. Converting RAR libraries to `.cbz` gives the fastest iPad streaming experience (see our [CBZ & CBR Reader Guide](/en/cbz-cbr-reader/)).

### How can I safely access my home Kavita server on iPad outside my home Wi-Fi?
The easiest zero-port-forwarding setup is **Tailscale** or WireGuard mesh VPN—once connected, your home Tailscale IP (`http://100.x.y.z:5000`) works anywhere just like local Wi-Fi (see [Remote NAS Manga Access with Tailscale](/en/blog/nas-remote-access-manga-tailscale-webdav)). If you expose Kavita publicly via a custom domain, always enforce HTTPS via a reverse proxy to protect your credentials and OPDS API key.

### Does Manga Capsule support Komga and hiding private Kavita libraries too?
Yes to both. The unified `OPDS (Komga / Kavita)` entry automatically probes OPDS v2 for [Komga](/en/blog/komga-ios-client) first, then seamlessly detects Kavita or standard OPDS v1 servers. You can also combine Kavita with 1.47's [Stealth Privacy Mode](/en/blog/hide-manga-privacy-mode-ipad) (`⋯ → Hide Disk`) so your self-hosted library stays completely invisible until unlocked from the Home Screen.

---

> 📥 [Download Manga Capsule on the App Store](https://apps.apple.com/us/app/id6737119574)
>
> 🔗 Related Guides:
> - [Manga Capsule 1.47 Release Notes](/en/blog/release-log-1.47)
> - [Komga iOS Client & iPad Setup Guide](/en/blog/komga-ios-client)
> - [WebDAV & SMB NAS Manga Streaming Tutorial](/en/blog/webdav-smb-nas-manga-tutorial)
> - [OPDS Manga Reader Overview](/en/opds-manga-reader/)
