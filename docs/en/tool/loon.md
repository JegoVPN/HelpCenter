---
jegoSupport: unsupported
tool: loon
clientKind: null
minimumOs: []
architectures: []
subscriptionFormats: []
lifecycle: current
recommendation: not-recommended
securityStatus: needs-review
supportedVersions: []
replacements: [sing-boxforapple, shadowrocket, surge, quantumult-x]
officialSources: [https://apps.apple.com/us/app/loon/id1373567447, https://nsloon.app/docs/intro]
translationKey: tool-loon
contentType: tool-guide
product: subscription-service
productArea: tools
uiSurface: null
locale: en
status: current
owner: docs
reviewStatus: needs-review
lastVerified: 2026-07-10
platforms: [ios, ipados, tvos]
tools: [loon]
appliesTo: []
sources: [https://apps.apple.com/us/app/loon/id1373567447, https://nsloon.app/docs/intro]
title: Loon - Tools & Software
description: Loon install and subscription guide for Apple platforms, plus currently supported alternative clients.
---

# Loon

::: danger Not Recommended
The third-party Loon project may still be maintained, but Jego no longer supports its current subscription protocol and therefore does not recommend it for Jego.

Please use [Jego's recommended clients](/en/subscription/#_1-about-which-client-to-use)
:::

## <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FrQykYPazvOUVLyWMmu7C_2Floon_2.png" width="26" height="26" alt="Loon icon"> Get Loon

Use an account you legitimately own and the official store; do not buy or share accounts. Jego no longer supports Loon’s current subscription protocol, so use a supported client instead.

## Download Loon

If the [official Loon App Store page](https://apps.apple.com/us/app/loon/id1373567447) is available for your legitimate account region, install it from the store. Jego users should prefer the recommended client linked in the notice at the top.

## Add Subscription

In the **Jego Dashboard**, click **Mobile Proxy** in the left navigation bar and copy the first row, **Universal (all apps)**. It detects Loon automatically and returns a node list. Loon can read only some of the lines, so if no usable nodes appear after import, switch to a recommended client from the notice at the top.

<img src="/images/subscription-universal/subscription-urls-en.png" alt="Subscription URL list on the Mobile Proxy page, with Universal (all apps) in the first row">

<div class="tip custom-block" style="padding-top: 8px">

You can also get the subscription URL on your phone: open <https://jego.us> in the phone browser and sign in to copy it.

</div>

Open Loon and tap **Profile** -> **All Nodes** -> :heavy_plus_sign: to reach the screen shown below. Paste the copied subscription address into the address bar, give it a name, then tap the confirm button in the upper-right corner to finish.

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FEYFUwKu3KY9d1JL8NVE2_2Fimage_1.png" alt="Add subscription" width="300">

### Update Subscription

Please follow the path **Profile** -> **All Nodes**, find the update button as shown in the image below, click to update, to ensure the Jego subscription is in the latest state.

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FIhCrOe98FALWFYmAurzq_2Fimage_2.png" alt="Update subscription" width="300">

## **Connect to Server**

Click the switch in the upper right corner of the Loon homepage to connect to the server. When first started, it will request VPN permissions, and you need to click OK to allow.

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FxLdRMzAXNoPRs46OFvAY_2Fimage_3.png" alt="Connect to server" width="300">

## Traffic Mode Selection

Tap the small text below LOON in the upper-right corner of the homepage; the traffic modes shown below will appear and you can pick one:

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FpJrQaTyQ0miteU5xrNGH_2Fimage_1.png" alt="Traffic mode" width="300">

* Global Direct (Global direct connection, equivalent to not going through proxy)
* Rule Base (Rule-based selective direct connection and proxy)
* Global Proxy (Global proxy, equivalent to all going through proxy)

## Common Issues

**When the profile is ready and VPN is on but websites still do not connect**

A: Check if the proxy server IP in your configuration is correct; check in phone settings whether Loon's **WLAN and Cellular Network** is checked.
