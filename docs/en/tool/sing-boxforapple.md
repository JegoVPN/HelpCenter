---
jegoSupport: supported
tool: sing-boxforapple
clientKind: null
minimumOs: []
architectures: []
subscriptionFormats: []
lifecycle: current
recommendation: recommended
securityStatus: needs-review
supportedVersions: []
replacements: []
officialSources: [https://github.com/SagerNet/sing-box, https://apps.apple.com/app/sing-box-mt/id6785326793]
translationKey: tool-sing-boxforapple
contentType: tool-guide
product: subscription-service
productArea: tools
uiSurface: null
locale: en
status: current
owner: docs
reviewStatus: needs-review
lastVerified: 2026-07-10
platforms: [macos, ios, ipados, tvos]
tools: [sing-boxforapple]
appliesTo: []
sources: [https://github.com/SagerNet/sing-box, https://apps.apple.com/app/sing-box-mt/id6785326793]
title: sing-box for Apple platforms - Tools & Software
description: Install and use sing-box on Apple devices. Get sing-box MT for iPhone, iPad, and Apple TV, or install the Mac app with Homebrew or from GitHub.
---

# sing-box for Apple platforms

sing-box for Apple platforms is the Apple-platform client from the sing-box project. The iOS, iPadOS, and tvOS app is listed as sing-box MT in the App Store. Verify current protocols, price, and availability on the official project and store pages.

## <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FX6LBfzRlMdWyQVvPC9eg_2Fimage_1.png" width="26" height="26" alt="sing-box icon"> Get sing-box for Apple platforms

### iPhone, iPad, and Apple TV

Install **sing-box MT** from the App Store. It requires iOS / iPadOS 15 or tvOS 17 and later. It isn't available in the mainland China App Store, so you need an Apple Account from another region.

* [App Store: sing-box MT](https://apps.apple.com/app/sing-box-mt/id6785326793)

::: warning If you already have sing-box VT
sing-box VT has been removed from the App Store and no longer gets updates. Install the new sing-box MT app, then add your subscription again with the steps below.
:::

::: info Account safety
Use only an Apple Account you legitimately own. Do not buy or share accounts or falsify region, phone, or billing details. If the app is unavailable, choose a supported tool offered in your current region.
:::

### Mac

The Mac app is no longer offered on the App Store. Install it in either of these ways; it requires macOS 13 or later.

* [GitHub Releases](https://github.com/SagerNet/sing-box/releases): download the `.pkg` installer whose name starts with `SFM-`
* Command line: `brew install sfm`

Additional explanation:

* SFI is the abbreviation of sing-box for iOS;
* SFM is the abbreviation of sing-box for macOS;
* SFT is the abbreviation of sing-box for tvOS.

## Copy the subscription URL

In the **Jego Dashboard**, click **Mobile Proxy** in the left navigation bar and copy the first row, **Universal (all apps)**. It detects your client automatically and returns the matching format. If the universal URL imports no nodes or fails to update, copy the **Sing-Box** row instead.

<img src="/images/subscription-universal/subscription-urls-en.png" alt="Subscription URL list on the Mobile Proxy page, with Universal (all apps) in the first row">

<div class="tip custom-block" style="padding-top: 8px">

You can also get the subscription URL on your phone: open <https://jego.us> in the phone browser and sign in to copy it.

</div>

## sing-box for macOS / SFM Usage Tutorial

### Add Subscription

The sing-box interface changed in version 1.13. Check whether the left sidebar has a `Profiles` item, then follow the matching steps.

**No Profiles item (1.13 and later):** open the client and stay on the <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Dashboard</span> page. On the **Profile** card, click <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">＋</span> in the top-right corner, then select <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Create Manually</span>.

**With a Profiles item (1.12 and earlier):** open the client, go to `Profiles`, then click `New Profile`.

The form is the same in both versions. The screenshots show the earlier interface:

1. Fill in `Jego` in Name
2. Select `Remote` for Type
3. Paste the subscription URL copied from Jego in URL
4. Don't change anything else, just click `Create`

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FUVouSyaeUPhkLV9rNm2A_2Fimage_1.png" alt="macOS configuration settings">

### Enable sing-box

Click Dashboard, make sure Profile selects the Jego just created, then click the `start button` in the red circle (in newer versions it is in the toolbar at the top of the window). If the page shows <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Install System Extension</span>, click it first and allow the extension when macOS asks.

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FFn3jEa3uWX1o2927aGHo_2Fimage_2.png" alt="macOS enable sing-box">

#### Select internet mode {#macos-mode}

1.13 and later: after starting, choose a mode on the **Mode** card of the **Dashboard** page. 1.12 and earlier: use Overview.

Reminder: The first time you use it, all three modes may not be selected. It's recommended to click on `Rule`.

- `Rule`: smart routing — chooses direct or proxy automatically based on rules
- `Direct`: direct connection — no traffic goes through the proxy
- `Global`: global proxy — all traffic goes through the proxy

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FOHCHUCUIQ4chAL7HNnPm_2Fimage_3.png" alt="macOS internet mode">

#### Switch node servers {#macos-groups}

After starting, click **Groups** in the left sidebar.

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2F1pikxhPrKq6ac7M6ltdW_2Fimage_1.png" alt="macOS node selection">

On this page, you can manually choose the node server you want to use.

## sing-box for iOS / SFI Usage Tutorial

### Add Subscription

The sing-box interface changed in version 1.13. Check whether the bottom bar has a `Profiles` item, then follow the matching steps.

**No Profiles item (1.13 and later):** open the client and stay on the <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Dashboard</span> page. On the **Profile** card, click <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">＋</span> in the top-right corner, then select <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Create Manually</span>.

**With a Profiles item (1.12 and earlier):** open the client, go to `Profiles`, then click `New Profile`.

The form is the same in both versions. The screenshots show the earlier interface:

1. Fill in `Jego` in Name
2. Select `Remote` for Type
3. Paste the subscription URL copied from Jego in URL
4. Don't change anything else, just click `Create`

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FAmFAcPyKVpuBQXXrvZKK_2F20250714-162644_2.png" alt="iOS configuration settings 1" width="300"> <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2Ff2h51eKe6LMghnHdmdzl_2F20250714-162647_3.png" alt="iOS configuration settings 2" width="300">

### Enable sing-box

Click `Dashboard`, make sure Profile selects the Jego just created, then start it: in 1.13 and later, tap the `▶` button at the bottom (on iPad it may be in the top-left corner); in 1.12 and earlier, turn on the `Enabled` switch. The first time, allow the VPN configuration when iOS asks.

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FxZVgmsq4OQLsT2eLghMZ_2F20250714-162650_1.png" alt="iOS enable sing-box 1" width="300">

The usage logic is similar to macOS above, using the same UI framework.

#### Select internet mode {#ios-mode}

1.13 and later: after starting, choose a mode on the **Mode** card of the **Dashboard** page. 1.12 and earlier: use the Overview tab.

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2Fu0p5d9m5Kv1ZFfm2hvm8_2F20250715-064637_2.png" alt="iOS enable sing-box 2" width="300">
Reminder: The first time you use it, all three modes may not be selected. It's recommended to click on `Rule`.

- `Rule`: smart routing — chooses direct or proxy automatically based on rules
- `Direct`: direct connection — no traffic goes through the proxy
- `Global`: global proxy — all traffic goes through the proxy

#### Switch node servers {#ios-groups}

1.13 and later: after starting, tap the **Groups** icon in the status bar at the bottom, next to the connections icon; on iPad it may be in the sidebar. 1.12 and earlier: tap the Groups tab.

<img src="/images/singbox-ios-groups.png" alt="sing-box groups" width="300">

On this page, you can manually choose the node server you want to use.

After connecting, open www.google.com or another overseas site — if it loads, the setup works.

## sing-box Common Issues

### Only mainland China websites open

**🟡 Situation 1: Just started**

For a minute or two after startup, the client may still be testing nodes or downloading rule files, so some sites temporarily fail to open. Wait a moment, or pick a node manually as described below.

> ✅ Solution: If you don't want to wait for the speed test process, you can manually select an available node, so you can immediately access foreign websites.

**🟡 Situation 2: Same problem occurs during use**

If you also suddenly cannot access foreign websites during use, it's likely that the currently selected node is unavailable or has poor connection quality.

> ✅ Solution: Please check the connectivity of the current node, and manually switch to a stable available node when necessary to restore access.

---

**💡** Note: This problem will not affect access to domestic websites, nor will it affect the use of services based on foreign IP (such as Telegram), only affecting access to foreign domain name websites.

### ⚠️ Report "Service Error", cannot start service

If you encounter the error shown in the image below when starting:

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FI7tmp4qdI0FYxbbPmGdN_2F20250720133807_3.jpg" alt="Service error" width="300">

```xml
(packet-tunnel) error: start service: initialize rule-set[2]: initial rule-set: geosite-geolocation-cn: Get "https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-geolocation-cn.srs": context deadline exceeded | initialize rule-set[2]: initial rule-set: geoip-cn: Get "https://raw.githubusercontent.com/SagerNet/sing-geoip/rule-set/geoip-cn.srs": initialize rule-set[2]: initial rule-set: geosite-geolocation-cn: Get "https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-geolocation-cn.srs": context deadline exceeded | initialize rule-set[2]: initial rule-set: geosite-geolocation-!cn: Get "https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-geolocation-!cn.srs": initialize rule-set[2]: initial rule-set: geosite-geolocation-cn: Get "https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-geolocation-cn.srs": context deadline exceeded
```

**🟡 Problem cause:** This is because your network environment cannot access GitHub, causing the rule files to fail to load.

✅ **Solution:** Please try switching networks, such as:

* Switch to other Wi-Fi
* Switch to mobile network (such as 4G/5G)
* Change network operator (such as from China Telecom to China Unicom, ask friends for hotspot)

**💡** Note: Once the rule files are successfully loaded once, this error will not appear again.
