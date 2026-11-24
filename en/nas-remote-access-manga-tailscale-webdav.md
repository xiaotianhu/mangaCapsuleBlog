---
id: nas-remote-access-manga-tailscale-webdav
title: >-
  How to Safely Connect iPad to Home NAS to Read Manga When Away from Home?
  Tailscale, WebDAV, and 445 Port Pitfalls Q&A
excerpt: >-
  Why you can connect to NAS at home but it drops when you're out, why you
  should never expose SMB port 445 to the public internet, and how to choose
  between Tailscale mesh networking or public HTTPS WebDAV for reading manga
  without a public IP.
category: Q&A
readTime: 6 min read
date: 2026年11月21日
dateModified: '2026-11-21'
tags:
  - NAS
  - 外网访问
  - Tailscale
  - WebDAV
  - 问答
image: 'https://mangacapsule.com/images/blog/ipad-nas-tutorial_0.jpg'
author:
  name: Rainy
  avatar: 'https://mangacapsule.com/images/rainyavatar.jpg'
  role: Developer
---

**To safely connect your iPad to your home NAS for manga reading when away from home, without a public IP, the best choice is Tailscale (or ZeroTier) to set up a mesh network and then use internal SMB/WebDAV; if you have a public IP or domain, it's recommended to enable HTTPS WebDAV via a reverse proxy, and absolutely never map SMB port 445 directly to the public internet.**

This article is maintained by the Manga Capsule development team and was updated in November 2026. The following instructions are based on the current version's capabilities; button names and locations may be adjusted according to system and version changes.

## Why can I connect to my NAS with iPad at home, but when I go out and use cellular, I can't connect?

Because the `192.168.x.x` or `10.0.x.x` you fill in for LAN connections are private internal IP addresses. Once you leave your home Wi-Fi, your iPad is no longer on the same router subnet, so naturally it cannot find your home NAS via the internal address.

To continue reading away from home, you must establish a **cross-network reachable path** and **encrypted transmission link**, rather than repeatedly reconnecting to the original internal network shelf.

## Why you should never expose SMB port 445 directly to the public internet?

Exposing port 445 to the public internet is equivalent to opening the NAS sharing door wide open to all internet scanners. It's not only extremely vulnerable to weak password brute-force and ransomware attacks, but most domestic ISPs will also directly block port 445, making connection impossible anyway.

- **SMB protocol was designed for internal network sharing**: It lacks the strong isolation needed for external exposure.
- **Changing the port doesn't mean it's secure**: If the public port mapping still uses plaintext SMB, protocol vulnerabilities and login credentials remain exposed.
- **Correct approach**: Use SMB only on your home LAN or within a VPN/Tailscale encrypted tunnel. For external connections, prioritize **Tailscale mesh networking** or **HTTPS WebDAV**.

## If I don't have a public IP, how can I use Tailscale to let iPad connect directly to NAS from the internet?

When you don't have a public IP, using **Tailscale** to bring your home NAS and outgoing iPad into the same encrypted virtual network is the most hassle-free solution, and you hardly need to change your home modem's bridge settings:

1. **Install and log into Tailscale on your NAS**: Synology, QNAP, fnOS (FeiNiu), Ugreen, etc., mostly have packages or Docker support; note down the NAS's assigned `100.x.y.z` static virtual IP.
2. **Install the Tailscale App on your iPad**: Log in with the same account and keep the background VPN toggle on (you can just turn it on when you need to connect from outside).
3. **Create a new network shelf in Manga Capsule**: In the SMB or WebDAV connection settings, replace the original `192.168.x.x` with the NAS's `100.x.y.z` IP (or simply create a dedicated shelf marked "External Network"), verify account/password, and you can browse and read.

If you feel the connection switch is still noticeable when outside, you can keep two network shelf entries in Manga Capsule—"LAN" and "Tailscale External"—and tap the appropriate one when at home or away for fastest access.

## Which should I choose: Tailscale mesh networking or public HTTPS WebDAV?

The two secure routes have different focuses; just choose based on your home broadband and NAS capabilities:

| Comparison | Tailscale + SMB / WebDAV | Public Domain + Reverse Proxy HTTPS WebDAV |
|---|---|---|
| **Need public IP / domain?** | No | Usually requires public IP (or Cloudflare Tunnel / VPS relay) |
| **Encryption & security** | High (WireGuard end-to-end encrypted tunnel, no exposed ports) | High (standard TLS encryption, but need to manage strong passwords and anti-brute-force) |
| **Ease of use when away** | Need to toggle Tailscale on iPad first | Zero pre-toggle: open Manga Capsule and read directly |
| **Direct connection speed limit** | Fast via direct hole punching; slow if going through overseas DERP relay nodes | Depends on home upload bandwidth and public link quality |

> Tip: If Tailscale fails to establish a direct NAT hole-punch and goes through slower relay servers, consider switching to self-hosted relay or reverse proxy HTTPS WebDAV instead. Also, when enabling HTTPS on your NAS, use port 443 or a non-default port, and enable login failure lockout policies.

## Does reading manga over cellular data consume a lot of data? How to combine offline caching for more peace of mind?

Streaming reading only fetches the current page and preloaded cache; a single compressed black-and-white manga page is often only a few hundred KB, but **color manga, high-resolution scans, and single pages over 10MB** can quickly eat several hundred MB to several GB of data when reading dozens of chapters outside.

- **Long commutes / before flights**: In Manga Capsule, while on home Wi-Fi, go to the NAS-mounted directory, long-press the manga cover you want to read and download it in advance to your local device shelf. Then you can read with zero delay even when offline or without data.
- **RAR / CBR and some PDF caveats**: These file types in Manga Capsule need to be fully downloaded before unzipping or parsing. **It's highly not recommended to open a few hundred MB CBR over cellular or slow external network**; prioritize converting to CBZ/ZIP or caching them in advance while at home.

---

[View Manga Capsule on the App Store](https://apps.apple.com/cn/app/id6737119574). Further reading: [NAS Manga Reader Guide](/zh/nas-manga-reader/), [Complete iPad NAS Connection Tutorial](/en/blog/ipad-nas-manga-tutorial), [WebDAV Configuration Guide](/en/blog/webdav-smb-nas-manga-tutorial).
