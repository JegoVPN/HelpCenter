---
jegoSupport: supported
tool: sing-boxforandroid
clientKind: null
minimumOs: []
architectures: []
subscriptionFormats: []
lifecycle: current
recommendation: recommended
securityStatus: needs-review
supportedVersions: []
replacements: []
officialSources: [https://github.com/SagerNet/sing-box, https://play.google.com/store/apps/details?id=io.nekohasekai.sfa]
translationKey: tool-sing-boxforandroid
contentType: tool-guide
product: subscription-service
productArea: tools
uiSurface: null
locale: en
status: current
owner: docs
reviewStatus: needs-review
lastVerified: 2026-07-10
platforms: [android]
tools: [sing-boxforandroid]
appliesTo: []
sources: [https://github.com/SagerNet/sing-box, https://play.google.com/store/apps/details?id=io.nekohasekai.sfa]
title: sing-box for Android - Tools & Software
description: sing-box for Android, abbreviated as SFA, is a graphical interface client officially launched by sing-box, open source, free and ad-free.
---

# sing-box for Android

sing-box for Android, abbreviated as SFA, is a graphical interface client officially launched by sing-box, open source, free and ad-free.

## <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FX6LBfzRlMdWyQVvPC9eg_2Fimage_1.png" width="26" height="26" alt="sing-box icon"> Get sing-box for Android

Android users with Google Play can install sing-box for Android through Play

* [Play Store](https://play.google.com/store/apps/details?id=io.nekohasekai.sfa)
* [Play Store (Beta)](https://play.google.com/apps/testing/io.nekohasekai.sfa)

Android users without Google Play can download and install sing-box for Android through Github

* [GitHub Releases](https://github.com/SagerNet/sing-box/releases)

Additional explanation:

* SFA is the abbreviation of sing-box for Android.

## Copy the subscription URL

In the **Jego Dashboard**, click **Mobile Proxy** in the left navigation bar and copy the first row, **Universal (all apps)**. It detects your client automatically and returns the matching format. If the universal URL imports no nodes or fails to update, copy the **Sing-Box** row instead.

<img src="/images/subscription-universal/subscription-urls-en.png" alt="Subscription URL list on the Mobile Proxy page, with Universal (all apps) in the first row">

<div class="tip custom-block" style="padding-top: 8px">

You can also get the subscription URL on your phone: open <https://jego.us> in the phone browser and sign in to copy it.

</div>

## sing-box for Android Usage Tutorial

### Add Subscription

The sing-box interface changed in version 1.13. Check whether the bottom bar has a `Profiles` tab, then follow the matching steps.

**No Profiles tab (1.13 and later):**

1. Open the sing-box client and stay on the <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Dashboard</span> page. On the **Profiles** card, tap <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">＋</span> in the top-right corner.
2. Select <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Create Manually</span>.
3. Enter `Jego` in **Name**, select `Remote` for **Type**, and paste the subscription URL copied from Jego in **URL**.
4. Leave everything else as it is and tap <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Create</span>.

**With a Profiles tab (1.12 and earlier):** go to `Profiles -> New Profile -> Create Manually` and fill in the form as shown. The screenshots below all show this earlier interface.

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FRsirhK17unPD2bwSZu8I_2FScreenshot_2025-07-30-08-16-51-152_io_nekohasekai_sfa_1.jpg" alt="Create configuration 1" width="300"> <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FdSI01lsngpzA8cjod7zZ_2FScreenshot_2025-07-30-08-17-06-236_io_nekohasekai_sfa_2.jpg" alt="Create configuration 2" width="300">

1. Fill in `Jego` in Name
2. Select `Remote` for Type
3. Paste the subscription URL copied from Jego in URL
4. Don't change anything else, just click `Create`

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2Fsl4SHLXeYbC8vhLnqFNM_2FScreenshot_2025-07-30-08-17-51-367_io_nekohasekai_sfa_3.jpg" alt="Configuration settings" width="300">

### Enable sing-box

Click `Dashboard`, make sure Profile selects the Jego just created, then click the ` ▶ ` button in the bottom right corner to enable sing-box.

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FBQfwN7xlCao01P3bCfBM_2FScreenshot_20250728_173617_com_android_vpndialogs_1.jpg" alt="VPN permission" width="300"> <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2Fq5glu31ZimAgjcxXLi5E_2FScreenshot_20250728_173755_io_nekohasekai_sfa_2.jpg" alt="sing-box running" width="300">

The first time you start, you'll also be prompted for VPN permission, just click OK.

#### Select internet mode

1.13 and later: after starting, choose a mode on the **Mode** card of the **Dashboard** page. 1.12 and earlier: use the Overview tab.

Reminder: The first time you use it, all three modes may not be selected. It's recommended to click on `Rule`.

- `Rule`: smart routing — chooses direct or proxy automatically based on rules
- `Direct`: direct connection — no traffic goes through the proxy
- `Global`: global proxy — all traffic goes through the proxy

#### Switch node servers

1.13 and later: after starting, tap the folder icon with a number in the status bar at the bottom to open **Groups**. 1.12 and earlier: tap the Groups tab.

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2F4cQ0AKNudR808MoJ1zOt_2FScreenshot_2025-07-30-08-18-21-604_io_nekohasekai_sfa_1.jpg" alt="Node selection 1" width="300"> <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2F8rR5ZcKgpR3OQPVHoAPx_2FScreenshot_2025-07-30-08-18-27-812_io_nekohasekai_sfa_2.jpg" alt="Node selection 2" width="300">

The default is auto-select. Here auto-select is on the `🇸🇬 Direct｜Singapore Four` server. Click `Auto Select` to manually select other servers.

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
