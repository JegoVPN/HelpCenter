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
sources: [https://clash.md/platforms/macos, https://clash.md/guide/macos, https://apps.apple.com/app/id6794257189?platform=mac]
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

This page follows Clash 1.0.22.

<div class="clash-step-grid clash-step-grid--wide">
  <figure>
    <img src="/images/clash-apple/macos/01-profiles-empty-en.webp" alt="The Clash Profiles page on Mac before any profile is added, with the Add Profile card at the top" loading="lazy">
    <figcaption>1. Open Profiles in the sidebar. Under Add Profile, click the paste button beside the field, and Clash downloads and adds the profile.</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/macos/02-profiles-en.webp" alt="The Profiles page on Mac with the circle beside 无忧行 JegoVPN.com checked" loading="lazy">
    <figcaption>2. Check that the circle to the left of the Jego row is checked. If it is not, click it.</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/macos/03-home-ready-en.webp" alt="Clash Home on Mac with 无忧行 JegoVPN.com at the top and a blue START button" loading="lazy">
    <figcaption>3. Return to Home, keep Outbound Mode on Rule, and click START at the top right.</figcaption>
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
    <img src="/images/clash-apple/macos/05-proxies-en.webp" alt="The Proxies page on Mac with the node in use highlighted in blue inside an expanded group" loading="lazy">
    <figcaption>Open Proxies in the sidebar, expand a group, and click a node. The node in use is highlighted in blue.</figcaption>
  </figure>
</div>

Group names and counts come from your subscription; PROXY and AUTO in the screenshot are examples. Once connected, click **Test All** to compare latency.

The menu bar icon can also start, stop, switch the outbound mode, change profiles, and choose nodes without opening the main window. Use **Rule** mode every day.

## Update the profile URL

On the **Profiles** page, click ⋯ at the right of the Jego row and choose **Update**. The ⟳ button at the top right updates every profile at once.

If there are still no nodes, copy the subscription URL again from the Jego Dashboard and add it again. If the Universal URL does not work, use the **Mihomo** row.

## 1.0.21 and earlier

Profiles are in the same place, under **Profiles** in the sidebar. The main differences are that the network tools are under **Utilities** in the sidebar, and client settings are in **More** › **App Settings**.

See the [official Clash macOS guide](https://clash.md/guide/macos) for more interface details.

For another Apple device, return to [Clash for Apple Platforms](/en/guide/clash-apple) and choose iOS or tvOS.
