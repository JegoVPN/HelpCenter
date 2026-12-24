---
translationKey: devices-tvos
contentType: device-guide
product: subscription-service
productArea: device-selection
uiSurface: clash-tvos
locale: en
status: current
owner: docs
reviewStatus: verified
lastVerified: 2026-12-25
dateModified: 2026-12-25
platforms: [tvos]
tools: [clash]
appliesTo: [jego-subscription]
sources: [https://clash.md/platforms/tvos, https://clash.md/guide/tvos, https://apps.apple.com/app/id6794257189?platform=tv]
title: tvOS Proxy Guide - Apple TV Device Support
description: Install Clash on Apple TV, enter the Jego subscription URL or restore from iCloud, then start, choose nodes, and update.
---

# tvOS Proxy Guide

The currently recommended Apple TV client is the native [Clash tvOS app](https://clash.md/platforms/tvos). [Download Clash from the App Store](https://apps.apple.com/app/id6794257189?platform=tv), then follow the steps below to add a Jego subscription and start it.

## Copy the subscription URL

1. Sign in to the [Jego Dashboard](https://jego.us) on a phone or computer.
2. Open **Mobile Proxy**.
3. Copy the first row, **Universal (all apps)**. If it imports no nodes, copy the **Mihomo** row instead.

<img class="jego-wide-screenshot" src="/images/subscription-universal/subscription-urls-en.png" alt="Subscription URL list on the Mobile Proxy page, with Universal (all apps) in the first row" loading="lazy">

## Add a profile and start

The red circles show what to select. When there are numbers, select in that order.

<div class="clash-step-grid clash-step-grid--wide">
  <figure>
    <img src="/images/clash-apple/tvos/01-welcome-en.webp" alt="The Clash welcome page on Apple TV with Add a profile circled in red" loading="lazy">
    <figcaption>1. Select Add a profile on the first launch.</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/tvos/02-add-profile-en.webp" alt="The add profile page on Apple TV with the profile URL and the add button circled in order" loading="lazy">
    <figcaption>2. Enter the subscription URL under Profile URL, keep Default Rules, then select Add profile at the bottom. The name is optional. The rest of the URL is blurred in this picture.</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/tvos/03-home-ready-en.webp" alt="Clash Home on Apple TV with the START button circled in red" loading="lazy">
    <figcaption>3. Back on Home, check that the Jego profile is in use and the outbound mode is Rule, then select START.</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/tvos/04-home-running-en.webp" alt="Clash running on Apple TV with the STOP button, connected time, and speed" loading="lazy">
    <figcaption>4. When the button changes to STOP and the line below says Connected, Clash is running.</figcaption>
  </figure>
</div>

Allow the VPN configuration when tvOS asks on the first start.

You do not have to type the long URL with the remote. Select the field, open the keyboard notification on a nearby iPhone, and paste the URL there.

## Restore from iCloud

If Clash on your iPhone, iPad, or Mac already has the Jego profile, you can sync it to Apple TV:

1. In Clash on that device, open **Profiles**, then **iCloud Backup & Restore**, and turn on **Sync Profiles to Apple TV**.
2. Make sure Apple TV is signed in to iCloud.
3. Select **Restore from iCloud** on the Apple TV welcome page. If you already have a profile, select its name on Home to find the same option in the list.

## Choose a node

<div class="clash-step-grid clash-step-grid--wide">
  <figure>
    <img src="/images/clash-apple/tvos/05-nodes-en.webp" alt="The nodes page on Apple TV with a policy group and a node circled in order" loading="lazy">
    <figcaption>Select the current node on Home, or open Utilities → Nodes. Choose a policy group on the left, then a node on the right.</figcaption>
  </figure>
</div>

With Default Rules, the policy groups are PROXY and AUTO. With Profile's own rules, they come from your subscription. Node names come from your subscription; the ones shown are examples. **Test all** at the top right measures latency for the current group. Use **Rule** mode every day. No nodes in Direct mode is normal.

::: tip Apple TV has no Reject QUIC option
When a node does not support UDP, QUIC traffic bypasses the proxy and connects directly, which may show your real IP. On Apple TV, choose a node that supports UDP, such as a Hysteria2 or TUIC node. iPhone, iPad, and Mac [have the option built in](/en/guide/clash-ios#reject-quic).
:::

## Update the profile URL

Select the profile name on Home, open the Jego profile, then select **Update now**.

## If Clash does not start

1. Open the Jego profile and check that it says **In use**.
2. If the START button changes to one that mentions the VPN profile, select it, allow the VPN configuration when asked, then select **START**.
3. If it still fails, select **Edit** in the profile and enter the subscription URL from the Jego Dashboard again.

See the [official Clash tvOS guide](https://clash.md/guide/tvos) for more interface details.

For another Apple device, return to [Clash for Apple Platforms](/en/guide/clash-apple) and choose iOS or macOS.
