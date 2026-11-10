---
jegoSupport: supported
tool: shadowrocket
clientKind: null
minimumOs: []
architectures: []
subscriptionFormats: []
lifecycle: current
recommendation: recommended
securityStatus: needs-review
supportedVersions: []
replacements: []
officialSources: [https://apps.apple.com/us/app/shadowrocket/id932747118]
translationKey: tool-shadowrocket
contentType: tool-guide
product: subscription-service
productArea: tools
uiSurface: null
locale: en
status: current
owner: docs
reviewStatus: needs-review
lastVerified: 2026-07-10
platforms: [ios, ipados, macos, tvos]
tools: [shadowrocket]
appliesTo: []
sources: [https://apps.apple.com/us/app/shadowrocket/id932747118]
title: Shadowrocket - Tools & Software
description: Shadowrocket is a fully-featured iOS proxy tool client that supports most common connection protocols.
---

# Shadowrocket

Shadowrocket is a fully-featured iOS proxy tool client that supports most common connection protocols. Macs with Apple silicon (M-series) can also install it from the App Store; the steps on this page apply there as well.

## <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2F7AV6HDd5wUpQFm7nVO7V_2Fshadowrocket_1.png" width="26" height="26" alt="Shadowrocket icon"> Get Shadowrocket

Shadowrocket is not listed in the mainland China App Store, so you need a US Apple ID to download it. If you do not have one yet, follow the [US Apple ID Registration Guide](/en/subscription/devices/us-apple-id). Do not buy or borrow a shared account.

## Download Shadowrocket

Sign in to the App Store with your US Apple ID, then buy and install it from the [Shadowrocket App Store page](https://apps.apple.com/us/app/shadowrocket/id932747118). Shadowrocket is a paid app. If your balance is too low, add funds first by following [Recharge with a Gift Card](/en/subscription/devices/us-apple-id#recharge-with-a-gift-card) in the registration guide.

## Add Subscription

In the **Jego Dashboard**, click **Mobile Proxy** in the left navigation bar and copy the first row, **Universal (all apps)**. It detects your client automatically and returns the matching format. If the universal URL imports no nodes or fails to update, copy the **Shadowrocket** row instead.

<img src="/images/subscription-universal/subscription-urls-en.png" alt="Subscription URL list on the Mobile Proxy page, with Universal (all apps) in the first row">

<div class="tip custom-block" style="padding-top: 8px">

You can also get the subscription URL on your phone: open <https://jego.us> in the phone browser and sign in to copy it.

</div>

Open **Shadowrocket**, click the **＋** in the upper right corner, select "**Subscribe** (Subscription)" for type. Paste the subscription link into URL, then click "**Done**" in the upper right corner, and Shadowrocket will get nodes from the subscription link.

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FOBAhmS7As9DK6SaRhEkD_2Fimage_3.png" alt="Add subscription">

## Select Node

Select the node you want to use, turn on the **switch** in the upper right corner, click "**Allow**" in the popup "**Add VPN Configuration**", enter the iOS device password and automatically return to Shadowrocket to connect successfully.

::: info Node Selection
If you feel the node speed is slow, just change the node below. In global routing, the configuration mode will automatically proxy most foreign websites. If the website you're accessing is still slow, please switch to proxy mode.
:::

## <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2F4lRzV037szhl6p8vID4X_2Fimage_1.png" alt="Connection interface">

## **Auto Update**

Open Shadowrocket, click "**Settings**" in the bottom navigation bar to enter the settings page, click "**Subscription**" below, turn on "**Update when opened**" and "**Auto background update**", the software will automatically update subscriptions in the background, saving you trouble.

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FnkMkolFKD3sT6aZExoM3_2Fimage_2.png" alt="Auto update">

## Select Proxy Mode

Tap "**Home**" > "**Global Routing**", select the proxy mode according to your needs:

### **Config: Only proxy foreign traffic**

Do not import a third-party remote configuration whose source, maintenance state, and content have not been verified. For rule routing, prefer the matching subscription URL exposed by the Jego Dashboard and confirm that its domain belongs to your account before importing it.

Suitable for users who use both domestic and foreign services.\
In Config mode, mainland-China traffic connects directly and does not go through the proxy server.\
When querying IP on mainland websites, you get the local IP address.\
When querying IP on foreign websites, you get the proxy IP address.\
Traffic routing rules cannot be comprehensive and have timeliness. If you encounter the following situations, try global proxy.

* Unable to open international websites;
* Slow loading of international websites;

### **Proxy: Proxy all traffic**

Suitable for users who do not rely on mainland services.

In Proxy mode, foreign traffic goes through the proxy as usual; mainland traffic also goes through the proxy server — it works, but noticeably slower.

### **Direct: Do not proxy any traffic**

Choosing this mode will result in inability to bypass restrictions, with the same effect as turning off VPN.

### **Scene: Proxy traffic according to scenarios**

You can customize the required network, routing, nodes and other proxy conditions according to your own needs.
