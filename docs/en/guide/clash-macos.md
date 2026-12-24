---
translationKey: guide-clash-macos
contentType: how-to
product: subscription-service
productArea: tools
uiSurface: clash-macos
locale: en
status: current
owner: docs
reviewStatus: verified
lastVerified: 2026-12-25
dateModified: 2026-12-25
platforms: [macos]
tools: [clash]
appliesTo: [jego-subscription]
sources: [https://clash.md/platforms/macos, https://clash.md/guide/macos, https://apps.apple.com/app/id6794257189?platform=mac, https://clash.md/guide/udp-fallback]
title: Clash for macOS - Jego Subscription Guide
description: Install Clash on Mac, paste the Jego subscription URL to add a profile, then start, choose nodes, and update.
---

# Clash for macOS

Install the native Apple version from the [Clash macOS website](https://clash.md/platforms/macos) or the [App Store](https://apps.apple.com/app/id6794257189?platform=mac).

## Copy the subscription URL

1. Sign in to the [Jego Dashboard](https://jego.us).
2. Open **Mobile Proxy**.
3. Copy the first row, **Universal (all apps)**. If it imports no nodes, copy the **Mihomo** row instead.

<img class="jego-wide-screenshot" src="/images/subscription-universal/subscription-urls-en.png" alt="Subscription URL list on the Mobile Proxy page, with Universal (all apps) in the first row" loading="lazy">

## Add a profile and start

This page follows Clash 1.0.22. The red circles show where to click. When there are numbers, click in that order.

<div class="clash-step-grid clash-step-grid--wide">
  <figure>
    <img src="/images/clash-apple/macos/01-profiles-empty-en.webp" alt="The Profiles page on Mac before any profile is added, with Profiles and the paste button circled in order" loading="lazy">
    <figcaption>1. Click Profiles in the sidebar, then click the paste button to the right of the box. The URL you copied fills in, and Clash downloads and adds the profile. The rest of the URL is blurred in this picture.</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/macos/02-profiles-en.webp" alt="The Profiles page on Mac with the circle beside the Jego profile marked in red" loading="lazy">
    <figcaption>2. Check that the circle to the left of the Jego profile is selected. If not, click it.</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/macos/03-home-ready-en.webp" alt="Clash Home on Mac with Home and the START button circled in order" loading="lazy">
    <figcaption>3. Click Home in the sidebar, leave the outbound mode on Rule, then click START at the top right.</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/macos/04-home-running-en.webp" alt="Clash running on Mac with a green STOP button" loading="lazy">
    <figcaption>4. A green STOP button with the connected time means Clash is connected.</figcaption>
  </figure>
</div>

On the first start the button may say **Set Up** or **Activate**. Click it, then allow the VPN configuration when macOS asks.

If you type the URL by hand, press Return to start adding it.

## Choose a node

<div class="clash-step-grid clash-step-grid--wide">
  <figure>
    <img src="/images/clash-apple/macos/05-proxies-en.webp" alt="The Proxies page on Mac with Proxies and a node circled in order" loading="lazy">
    <figcaption>Click Proxies in the sidebar, expand a policy group, then click a node. The node in use is highlighted in blue.</figcaption>
  </figure>
</div>

Group names and counts come from your subscription; PROXY and AUTO in the screenshot are examples. Once connected, click **Test All** to compare latency.

The menu bar icon can also start, stop, switch the outbound mode, change profiles, and choose nodes without opening the main window. Use **Rule** mode every day.

## Reject QUIC (recommended) {#reject-quic}

Claude, ChatGPT, other AI apps, and browsers prefer QUIC (UDP port 443). When the current node does not support UDP, this traffic bypasses the proxy and connects directly, so the destination site may see your real IP. Clash has a built-in **Reject QUIC** option. It is off by default; once it is on, websites switch to the proxy on their own.

<div class="clash-step-grid clash-step-grid--wide">
  <figure>
    <img src="/images/clash-apple/macos/07-more-en.webp" alt="The More page on Mac with More and Client Settings circled in order" loading="lazy">
    <figcaption>1. Click More in the sidebar, then Client Settings.</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/macos/08-client-settings-en.webp" alt="Client Settings on Mac with UDP Fallback circled in red" loading="lazy">
    <figcaption>2. Click UDP Fallback.</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/macos/06-udp-fallback-en.webp" alt="The UDP Fallback window on Mac with the checked Reject QUIC option circled in red" loading="lazy">
    <figcaption>3. Click Reject QUIC. A checkmark means it is on. Click ✕ at the top right to close the window.</figcaption>
  </figure>
</div>

The choice takes effect right away, applies to every profile, and stays on after you update a profile. It does not affect nodes that support UDP.

**Reject QUIC** only covers web traffic. When a node does not support UDP, games, FaceTime, and voice calls still connect directly and show your real IP. To stop that too, choose **Reject all UDP that can't use the proxy**. The trade-off is that games and calls stop working on nodes without UDP.

## Update the profile URL

<div class="clash-step-grid clash-step-grid--wide">
  <figure>
    <img src="/images/clash-apple/macos/09-profile-more-en.webp" alt="The Profiles page on Mac with Profiles and the more button of the Jego profile circled in order" loading="lazy">
    <figcaption>Click Profiles in the sidebar, click ⋯ to the right of the Jego profile, then choose Update.</figcaption>
  </figure>
</div>

The ⟳ button at the top right updates every profile at once.

If there are still no nodes, copy the subscription URL again from the Jego Dashboard and add it again. If the Universal URL does not work, use the **Mihomo** row.

## 1.0.21 and earlier

Profiles are in the same place, under **Profiles** in the sidebar. The main differences are that the network tools are under **Utilities** in the sidebar, and client settings are in **More** › **App Settings**.

See the [official Clash macOS guide](https://clash.md/guide/macos) for more interface details.

For another Apple device, return to [Clash for Apple Platforms](/en/guide/clash-apple) and choose iOS or tvOS.
