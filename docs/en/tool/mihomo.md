---
jegoSupport: supported
tool: mihomo
clientKind: null
minimumOs: []
architectures: []
subscriptionFormats: []
lifecycle: current
recommendation: advanced
securityStatus: needs-review
supportedVersions: []
replacements: []
officialSources: [https://github.com/MetaCubeX/mihomo, https://mihomo.party/]
translationKey: tool-mihomo
contentType: tool-guide
product: subscription-service
productArea: tools
uiSurface: null
locale: en
status: current
owner: docs
reviewStatus: needs-review
lastVerified: 2026-07-10
platforms: [windows, macos, linux, android]
tools: [mihomo]
appliesTo: []
sources: [https://github.com/MetaCubeX/mihomo, https://mihomo.party/]
title: Mihomo Series - Tools & Software
description: Learn about Mihomo clients and open the matching device guide for installation and subscription steps.
---

# Mihomo Series Software

MetaCubeX launched a brand new Mihomo kernel based on the Clash core, and the team continues to maintain and update in the open source community. The ecosystem has launched clients including Windows, Android, macOS and Linux.

<img src="/images/Mihomo-logo.png" width="38" height="38" alt="Mihomo">

### Mihomo Introduction

Mihomo was originally called Clash Meta, a network proxy tool based on the popular open source network proxy tool Clash.

Mihomo not only inherits Clash's core functions, but also adds some unique features, such as support for more outbound transmission protocols and complex rule control.

### Protocols Supported by Mihomo

Mihomo supports a wide range of proxy protocols and can meet the needs of most users. The supported proxy protocols include: HTTP, SOCKS, Shadowsocks, V2Ray(VMess, VLESS), Trojan, Hysteria(Hysteria, Hysteria2), TUIC, WireGuard.

### Mihomo Features

* **Proxy Module**: Supports multiple protocols such as VLESS XTLS, Trojan XTLS, etc., implements health checks (such as urltest/fallback) and concurrent processing of TCP connections.
* **Rule Module**: Provides detailed traffic routing rules, supports multi-condition control of SRC-PORT and DST-PORT, supports separate TCP/UDP settings.
* **DNS Module**: Enhanced domain name sniffer function, supports using proxy to resolve IP and DNS over QUIC and other technologies.
* **TUN Module**: Supports running on macOS, Linux and Windows platforms, with built-in necessary drivers.

## Download Clients Based on Mihomo Kernel

::: info iOS Product Note
Note: There are currently no good iOS products in the Mihomo ecosystem
:::

### Recommended to Use the Following Software

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2Fu2sHeQjHJurcgVhJB1zO_2Ficon_2.png" width="26" height="26" alt="FlClash icon"> [FlClash](/en/subscription/clients/flclash)

FlClash is a multi-platform proxy client based on Mihomo (formerly ClashMeta), simple to use, open source and ad-free.

<img src="/images/clashvergelogo.png" width="26" height="26" alt="Clash Verge Rev"> [Clash Verge Rev](/en/subscription/clients/clashverge)

Clash Verge Rev is a multi-platform proxy client based on Mihomo (formerly ClashMeta) kernel, supporting Alpha version kernel switching. Clean and beautiful user interface with customizable theme colors.

---

### The Following Software Can Be Used But Not Recommended:

### <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FbeA5N21M1iATQm5HiGND_2Fwin_1.svg" width="38" height="28" alt="Windows icon"> Windows

[Clash Nyanpasu](https://github.com/libnyanpasu/clash-nyanpasu) is a proxy client using the Mihomo core, developed based on tarui. Simple interface, user-friendly operation.

[Mihomo Party](https://mihomo.party/) is a proxy client using the Mihomo core, simpler and easier to use.


[Clash N](https://github.com/2dust/clashN) is a proxy client based on the Mihomo core, developed by the author of v2rayN, also simple and easy to use.

### <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FrUGve1gm2gP1sXdvgjCw_2Fapple_1.svg" width="38" height="28" alt="macOS icon"> macOS

[Clash Nyanpasu](https://github.com/libnyanpasu/clash-nyanpasu) is a proxy client using the Mihomo core, developed based on tarui. Simple interface, user-friendly operation.

[Mihomo Party](https://mihomo.party/) is a proxy client using the Mihomo core, simpler and easier to use.

[ClashX.Meta](https://github.com/MetaCubeX/ClashX.Meta) aims to provide a simple and lightweight proxy client.

### <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FJJlooO6sJC8xrcR6vqGj_2Flinux_1.svg" width="38" height="28" alt="Linux icon"> Linux

[Clash Nyanpasu](https://github.com/libnyanpasu/clash-nyanpasu) is a proxy client using the Mihomo core, developed based on tarui. Simple interface, user-friendly operation.

[Mihomo Party](https://mihomo.party/) is a proxy client using the Mihomo core, simpler and easier to use.

### <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2F7Hh3XGbbAH0jtCKDKIF6_2Fandroid_3.svg" width="38" height="28" alt="Android icon"> Android

[Clash Meta for Android](https://github.com/MetaCubeX/ClashMetaForAndroid) is a version based on Mihomo core modified from Clash for Android, with a simple and easy-to-use interface.

### Mihomo configuration safety

An older revision linked an unverified third-party “lazy configuration.” A remote configuration can change traffic routing and DNS behavior, so that URL has been neutralized. Import only the subscription URL generated for your account in the Jego Dashboard, or a configuration you have reviewed and maintain using Mihomo's official documentation.

## Mihomo Subscription Address

#### **Add Subscription:**

In the **Jego Dashboard**, click **Mobile Proxy** in the left navigation bar and copy the first row, **Universal (all apps)**. It detects your client automatically and returns the matching format. If the universal URL imports no nodes or fails to update, copy the **Mihomo** row instead.

<img src="/images/subscription-universal/subscription-urls-en.png" alt="Subscription URL list on the Mobile Proxy page, with Universal (all apps) in the first row">

<div class="tip custom-block" style="padding-top: 8px">

You can also get the subscription URL on your phone: open <https://jego.us> in the phone browser and sign in to copy it.

</div>

## On Computer: Mihomo Party video tutorial

<YouTube videoId="jmnSpxgcbAI" title="Mihomo Party video tutorial" />

A video walkthrough recorded by the Jego team.

## On Mobile: Clash Meta for Android and FlClash video tutorial

<YouTube videoId="HtZWdMHui6I" title="Clash Meta for Android and FlClash video tutorial" />
