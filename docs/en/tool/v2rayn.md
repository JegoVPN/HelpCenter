---
jegoSupport: supported
tool: v2rayn
clientKind: null
minimumOs: []
architectures: []
subscriptionFormats: []
lifecycle: current
recommendation: advanced
securityStatus: needs-review
supportedVersions: []
replacements: []
officialSources: [https://github.com/2dust/v2rayN]
translationKey: tool-v2rayn
contentType: tool-guide
product: subscription-service
productArea: tools
uiSurface: null
locale: en
status: current
owner: docs
reviewStatus: needs-review
lastVerified: 2026-11-04
platforms: [windows]
tools: [v2rayn]
appliesTo: []
sources: [https://github.com/2dust/v2rayN]
title: v2rayN - Tools & Software
description: Install v2rayN 6.32 or later on Windows, import the Jego universal subscription, and choose nodes from its proxy groups.
---

# v2rayN

v2rayN is a v2ray Windows client that is relatively friendly to beginners on PC platforms.

::: tip Version requirement
Use v2rayN 6.32 or later. In v2rayN, the Jego subscription is imported as one custom configuration that runs on the mihomo core and includes all nodes and routing rules. Versions earlier than 6.32 can use only some of the nodes.
:::

## <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2F7qSsONFAwi0T78ewIQku_2Fimage_2.png" width="26" height="26" alt="v2rayN icon"> Get v2rayN

**v2rayN official website** download address: [https://github.com/2dust/v2rayN/releases](https://github.com/2dust/v2rayN/releases)

Choose the stable build marked `Latest`.

## Installation Tutorial

#### Software Directory

After downloading, find a suitable directory, it's recommended to install on a non-system drive, extract the compressed package, the directory after extraction is as shown in the figure below.

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FJCnIbRW02Nt9hR7tbUM6_2F1706546502-v2rayN-Floder_3.jpg" alt="v2rayN folder">

Find the main program `v2rayN.exe` and double-click the left mouse button to start using. After the program starts, it will minimize to the tray in the bottom right corner of the taskbar. Double-click the blue `V` small icon with the mouse to open the main interface of the software.

## **Add Subscription:**

In the **Jego Dashboard**, click **Mobile Proxy** in the left navigation bar and copy the first row, **Universal (all apps)**. It detects your client automatically and returns the matching format. If the universal URL imports no nodes or fails to update, copy the **Mihomo** row instead.

After import, v2rayN shows the Jego subscription as one custom configuration that runs on the mihomo core instead of listing each node. Choose nodes from that configuration's proxy groups. If you set a specific core (Xray or sing-box) for this subscription, the configuration fails to load, so change the subscription's core setting back to the default.

<img src="/images/subscription-universal/subscription-urls-en.png" alt="Subscription URL list on the Mobile Proxy page, with Universal (all apps) in the first row">

<div class="tip custom-block" style="padding-top: 8px">

You can also get the subscription URL on your phone: open <https://jego.us> in the phone browser and sign in to copy it.

</div>

Click on `Subscription Group` in the software main interface, `Click Subscription Group Settings`, as shown in the figure below:

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FbI3ynYxOFBiJyBoHiEaB_2F1706686626-v2rayN-Subscription-Group_2.jpg" alt="Subscription group settings">

Click Add in the popup window, as shown in the figure below:

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FoftpupjU8cmPHFFG0Ix3_2F1706686733-v2rayN-Subscription-Group-Settings_3.jpg" alt="Add subscription">

Then in the popup window, enter an alias, paste the subscription address in the `Optional Address (Url)` section, click Add, then click OK, as shown in the figure below:

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FIUElXpZQESJuNS10100K_2F1706686836-v2rayN-Subscription-Group-Settings-add-Subcription_1.jpg" alt="Add subscription address">

After adding, click on `Subscription Group` in the software main interface, then click Update All Subscriptions (Without Proxy) to successfully use the subscription address to add node information, as shown in the figure below:

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FP9Dz5MSCGgBZm9CdeXVA_2F1706687443-v2rayN-Subscription-Group-Update-Subscription-without-Proxy_2.jpg" alt="Update subscription">

## Usage Tutorial

After updating the subscription, select the Jego configuration and enable the system proxy to start browsing, as described in **Select Node** and **System Proxy** below.

#### Select Node

After the subscription updates, the server list shows one configuration named after the alias you entered. Select it, right-click, and choose **Set as active server**, or double-click it.

Once it starts, the main window shows a **Proxies** tab with the Jego proxy groups and nodes. In a proxy group, right-click the node you want and choose **Select active node**, or double-click the node, to switch.

#### System Proxy

After configuring the server (node) according to the configuration tutorial above, you need to set the system proxy to enable the browser to support internet access function. Find the software icon in the system tray in the bottom right corner of the taskbar, **right-click the mouse** on the icon, click **Auto Configure System Proxy**, at this time the software icon will turn **red**, and you can start using it. Open [Google](https://www.google.com/) to try if you can access it.

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FA0Vf9GqfeMmbnnhENII8_2F1706695100-v2rayN-enable-System-Proxy_1.jpg" alt="Enable system proxy">

#### Routing Mode

The Jego subscription includes its own routing rules, so you do not need to choose a v2rayN routing mode. v2rayN's whitelist, blacklist, and other routing settings do not apply to this configuration.

To send all websites through the proxy temporarily, switch the mode from **Rule** to **Global** on the **Proxies** tab.

#### Icon Description

The icon color of the software is different in different states, refer to the icon color description in the table below.

| Icon | Software Status | Description |
|------|----------------|-------------|
| <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FKdVrQZoCQwhREOCayEWl_2F1706696938-v2rayN-Notify-Icon-1-32px_3.jpg" alt="Clear system proxy"> | Clear System Proxy | Every time the service is started/restarted, forcibly clear the proxy of the windows system (ie). |
| <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2Fmuvj47GfgR17S3hUg7js_2F1706696935-v2rayN-Notify-Icon-2-32px_1.jpg" alt="Auto configure system proxy"> | Auto Configure System Proxy | Every time the service is started/restarted, forcibly set the proxy of the windows system (ie). |
| <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FurrzQD1yNOx0QKSJYQkc_2F1706696937-v2rayN-Notify-Icon-3-32px_2.jpg" alt="Don't change system proxy"> | Don't Change System Proxy | Every time the service is started/restarted, do nothing. The function is to preserve the proxy set by other software. |

### Common Issues

#### Core type differences

The Jego subscription uses the mihomo core automatically. Do not change the subscription or configuration to another core such as Xray or sing-box, or the configuration will fail to load.

#### Supported protocols

<img src="/images/image_1655215063-favicon-70x70_3.png" alt="v2rayN" width="30">VMess, VLESS, Trojan, Socks, Shadowsocks, Hysteria2, Tuic and other proxy protocols.

#### Relationship with v2rayNG

<img src="/images/image_1707374615-v2rayNG-150x150_1.png" alt="v2rayNG" width="30">The Android version of v2rayN is called v2rayNG, but the Jego subscription does not work in v2rayNG. On Android, use [sing-box for Android](/en/subscription/clients/sing-boxforandroid) or [FlClash](/en/subscription/clients/flclash) instead.
