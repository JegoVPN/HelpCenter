---
translationKey: guide-clash-ios
contentType: how-to
product: subscription-service
productArea: tools
uiSurface: clash-ios
locale: en
status: current
owner: docs
reviewStatus: verified
lastVerified: 2026-12-25
dateModified: 2026-12-25
platforms: [ios, ipados]
tools: [clash]
appliesTo: [jego-subscription]
sources: [https://clash.md/platforms/ios, https://clash.md/guide/ios, https://apps.apple.com/app/id6794257189?platform=iphone, https://clash.md/guide/udp-fallback]
title: Clash for iOS - Jego Subscription Guide
description: Install Clash on iPhone or iPad, paste the Jego subscription URL to add a profile, then start, choose nodes, and update.
---

# Clash for iOS

This guide covers iPhone and iPad. Install the native Apple version from the [Clash iOS website](https://clash.md/platforms/ios) or the [App Store](https://apps.apple.com/app/id6794257189?platform=iphone).

## Copy the subscription URL

1. Sign in to the [Jego Dashboard](https://jego.us).
2. Open **Mobile Proxy**.
3. Copy the first row, **Universal (all apps)**. If it imports no nodes, copy the **Mihomo** row instead.

<img class="jego-wide-screenshot" src="/images/subscription-universal/subscription-urls-en.png" alt="Subscription URL list on the Mobile Proxy page, with Universal (all apps) in the first row" loading="lazy">

This page follows Clash 1.0.22. If the App Store does not offer 1.0.22 yet, see [1.0.21 and earlier](#older-versions) below.

## iPhone: add a profile and start

<div class="clash-step-grid clash-step-grid--phone">
  <figure>
    <img src="/images/clash-apple/iphone/01-home-empty-en.webp" alt="Clash Home on a fresh iPhone install, showing No Profile Yet and the Add Profile field" loading="lazy">
    <figcaption>1. Open Clash. Home shows No Profile Yet. Tap the paste button beside the field, and Clash downloads and adds the profile.</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/iphone/02-home-ready-en.webp" alt="Clash Home on iPhone with 无忧行 JegoVPN.com at the top and a blue START button" loading="lazy">
    <figcaption>2. The new profile is selected for you and its name appears at the top. Keep Outbound Mode on Rule and tap START.</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/iphone/03-home-running-en.webp" alt="Clash running on iPhone with a green STOP button" loading="lazy">
    <figcaption>3. A green STOP button with the connected time below the name means Clash is connected.</figcaption>
  </figure>
</div>

On the first start, iOS asks whether Clash may add a VPN configuration. Tap **Allow**.

If you type the URL by hand, tap **Done** on the keyboard to start adding it.

## Add another profile {#add-another}

<div class="clash-step-grid clash-step-grid--phone">
  <figure>
    <img src="/images/clash-apple/iphone/04-add-menu-en.webp" alt="The Profiles tab on iPhone with the plus menu open and Paste Link first" loading="lazy">
    <figcaption>1. Tap Profiles at the bottom, tap + at the top right, then choose Paste Link.</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/iphone/05-paste-link-en.webp" alt="The Paste Link page on iPhone with the paste button beside the field" loading="lazy">
    <figcaption>2. Tap the paste button beside the field. The page closes once the profile is added.</figcaption>
  </figure>
</div>

Back in the list, tap the new row to switch to it. The profile in use has a checkmark.

## iPad: add a profile and start

The steps match iPhone, with Profiles and Proxies in the sidebar.

<div class="clash-step-grid">
  <figure>
    <img src="/images/clash-apple/ipad/01-home-empty-en.webp" alt="Clash Home on a fresh iPad install, with Home, Proxies, Rules, Activity, and Profiles in the sidebar" loading="lazy">
    <figcaption>1. When Home shows No Profile Yet, tap the paste button beside the field.</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/ipad/02-home-ready-en.webp" alt="Clash Home on iPad with 无忧行 JegoVPN.com at the top and a blue START button" loading="lazy">
    <figcaption>2. Check that the new profile is at the top, keep Outbound Mode on Rule, and tap START.</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/ipad/04-add-menu-en.webp" alt="The Profiles page on iPad with the plus menu open" loading="lazy">
    <figcaption>3. To add another one later, open Profiles in the sidebar, tap + at the top right, then choose Paste Link.</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/ipad/05-proxies-en.webp" alt="Policy groups and nodes on iPad after opening Proxies from the sidebar" loading="lazy">
    <figcaption>4. To choose a node, open Proxies in the sidebar and tap a node in a group.</figcaption>
  </figure>
</div>

In Split View, or when the window is narrow, the interface switches to the same bottom tabs as iPhone. The steps do not change.

## Choose a node

<div class="clash-step-grid clash-step-grid--phone">
  <figure>
    <img src="/images/clash-apple/iphone/03-home-running-en.webp" alt="Connected Clash Home on iPhone with the Proxies card" loading="lazy">
    <figcaption>1. Tap the Proxies card on Home.</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/iphone/06-proxies-en.webp" alt="The Proxies page on iPhone with the node in use checked inside an expanded group and latency on the right" loading="lazy">
    <figcaption>2. Open a group, then tap a node. The checkmark is the node in use, the number is its latency, and a red dot means the test failed.</figcaption>
  </figure>
</div>

Group names and counts come from your subscription; PROXY and AUTO in the screenshots are examples. A group marked **Fastest, tested** picks a low-latency node for you. To stay in one region, tap a specific node in a **Manual choice** group.

Once connected, tap the lightning button at the top right to test every node. Low latency does not always mean high speed, so try another node if one feels slow.

## Outbound mode

The **Outbound Mode** card on Home has three options:

- **Rule**: the rules in the profile decide what uses the proxy and what goes direct. Use this every day.
- **Global**: sends all traffic through the node selected in the GLOBAL group.
- **Direct**: turns the proxy off. An empty Proxies page is normal in this mode.

## Reject QUIC (recommended) {#reject-quic}

Claude, ChatGPT, other AI apps, and browsers prefer QUIC (UDP port 443). When the current node does not support UDP, this traffic bypasses the proxy and connects directly, so the destination site may see your real IP. Clash has a built-in **Reject QUIC** option. It is off by default; once it is on, websites switch to the proxy on their own.

<div class="clash-step-grid clash-step-grid--phone">
  <figure>
    <img src="/images/clash-apple/iphone/08-client-settings-en.webp" alt="Client Settings on iPhone with UDP Fallback set to Off" loading="lazy">
    <figcaption>1. Tap More at the bottom, open Client Settings, then tap UDP Fallback. On iPad, More is in the sidebar.</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/iphone/09-udp-fallback-en.webp" alt="The UDP Fallback page on iPhone with Reject QUIC checked" loading="lazy">
    <figcaption>2. Tap Reject QUIC. A checkmark means it is on.</figcaption>
  </figure>
</div>

The choice takes effect right away, applies to every profile, and stays on after you update a profile. It does not affect nodes that support UDP.

**Reject QUIC** only covers web traffic. When a node does not support UDP, games, FaceTime, and voice calls still connect directly and show your real IP. To stop that too, choose **Reject all UDP that can't use the proxy**. The trade-off is that games and calls stop working on nodes without UDP.

## Update the profile URL

When Jego changes its nodes, update once to get the latest ones.

<div class="clash-step-grid clash-step-grid--phone">
  <figure>
    <img src="/images/clash-apple/iphone/07-row-menu-en.webp" alt="The menu shown after touching and holding a profile on iPhone, with Update and Copy Link" loading="lazy">
    <figcaption>Tap Profiles at the bottom, touch and hold the Jego row, then choose Update. To update every profile at once, tap Update All below the list.</figcaption>
  </figure>
</div>

## No nodes after adding

1. On the Profiles tab, touch and hold the profile and choose **Update**.
2. If there are still no nodes, copy the URL again with the **Copy** button in the Jego Dashboard. Selecting the text by hand often drops characters.
3. If the Universal URL does not work, copy the **Mihomo** row and add it with [the steps above](#add-another).

## 1.0.21 and earlier {#older-versions}

If there is no Profiles tab at the bottom of the iPhone screen, you have 1.0.21 or earlier. Tap the profile name at the top left of Home to add a profile, then return to Home and tap **START**.

After updating to 1.0.22 in the App Store, follow the steps above.

See the [official Clash iOS guide](https://clash.md/guide/ios) for more interface details.

For another Apple device, return to [Clash for Apple Platforms](/en/guide/clash-apple) and choose macOS or tvOS.
