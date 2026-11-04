---
jegoSupport: supported
tool: surfboard
clientKind: null
minimumOs: []
architectures: []
subscriptionFormats: []
lifecycle: current
recommendation: not-recommended
securityStatus: needs-review
supportedVersions: []
replacements: []
officialSources: [https://github.com/getsurfboard/surfboard]
translationKey: tool-surfboard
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
tools: [surfboard]
appliesTo: []
sources: [https://github.com/getsurfboard/surfboard]
title: Surfboard - Tools & Software
description: Surfboard is a network proxy tool that runs on Android systems.
---

# Surfboard

Surfboard is a network proxy tool that runs on Android systems.

## <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FIywLDSGlP6GDDb2QtWh5_2Fsurfboard_3.png" width="26" height="26" alt="Surfboard icon"> Get Surfboard

1. Official source repository: [https://github.com/getsurfboard/surfboard](https://github.com/getsurfboard/surfboard)
2. Official GitHub Releases: [https://github.com/getsurfboard/surfboard/releases/latest](https://github.com/getsurfboard/surfboard/releases/latest)

Do not install packages from APK aggregators or chat-forwarded links. Before download, confirm that the repository owner matches the official source above.

## Add Subscription

In the **Jego Dashboard**, click **Mobile Proxy** in the left navigation bar and copy the first row, **Universal (all apps)**. It detects your client automatically and returns the matching format. If the universal URL imports no nodes or fails to update, copy the **Surfboard** row instead.

<img src="/images/subscription-universal/subscription-urls-en.png" alt="Subscription URL list on the Mobile Proxy page, with Universal (all apps) in the first row">

<div class="tip custom-block" style="padding-top: 8px">

You can also get the subscription URL on your phone: open <https://jego.us> in the phone browser and sign in to copy it.

</div>

## Surfboard Usage Tutorial

## Configure Subscription

Open the Surfboard main interface, switch to the configuration tab, click the add subscription button in the bottom right, select "Import from URL", paste the Surfboard subscription URL you just copied in the popup input box. After clicking import, Surfboard will download the subscription link.

<img src="/images/Screenshot_2025-08-04-00-49-02-803_com.getsurfboard.jpg" alt="Add subscription" width="300">

When you need to update the subscription, click the "Check for updates" option below the subscription, and Surfboard will update the subscription link.

Since Surfboard doesn't support automatic subscription updates, when your service suddenly becomes unavailable, please update the subscription first and try changing nodes.

## Node Selection

Switch to the proxy tab in Surfboard to select node servers.

<img src="/images/Screenshot_2025-08-04-00-59-49-871_com.getsurfboard.jpg" alt="Proxy" width="300">

### Advanced Policy Groups

Power users can customize:

You need to edit the configuration file to implement that each policy group corresponds to what nodes should be used to access different types of websites. Generally, you only need to assign nodes to the "Line Selection" or "Proxies" policy groups. Find the policy group that needs to be set, click on the node you want to use to let that policy group use the selected node for connection.

## Final Step

Switch to the "Dashboard" tab, click the start button in the bottom right corner to start using our service.

<img src="/images/Screenshot_2025-08-04-00-49-30-667_com.getsurfboard.jpg" alt="Start Surfboard" width="300">

If it's the first time using it, the Android system will pop up an authorization prompt asking whether to authorize Surfboard to get VPN permissions, please select Allow.

Surfboard supports setting proxy mode to Global, Direct, and Rule-Based modes.
