---
jegoSupport: supported
tool: flclash
clientKind: null
minimumOs: []
architectures: []
subscriptionFormats: []
lifecycle: current
recommendation: recommended
securityStatus: needs-review
supportedVersions: []
replacements: []
officialSources: [https://github.com/chen08209/FlClash]
translationKey: tool-flclash
contentType: tool-guide
product: subscription-service
productArea: tools
uiSurface: null
locale: en
status: current
owner: docs
reviewStatus: needs-review
lastVerified: 2026-07-10
platforms: [windows, macos, linux, android]
tools: [flclash]
appliesTo: []
sources: [https://github.com/chen08209/FlClash]
title: FlClash - Tools & Software
description: A multi-platform proxy client based on Mihomo (formerly ClashMeta), simple to use, open source and ad-free.
---

# FlClash

A multi-platform proxy client based on Mihomo (formerly ClashMeta), simple to use, open source and ad-free.

::: info Versions covered
This guide follows FlClash 0.9.7, and the steps note where older versions differ. Some screenshots come from an earlier version, so follow the button names and positions in the text.
:::

FlClash is an open-source client based on Mihomo (formerly Clash Meta), with official builds for Windows, macOS, Linux, and Android.

## <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2Fu2sHeQjHJurcgVhJB1zO_2Ficon_2.png" width="26" height="26" alt="FlClash icon"> Get FlClash

1. Github release: [https://github.com/chen08209/FlClash/releases](https://github.com/chen08209/FlClash/releases)

After opening the Github Release page, you'll see many installation packages. Don't worry, just download and install according to your operating system.

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FmV6rxFWJRr8WsZsZFpbr_2Fimage_3.png" width="260">

**Download Instructions:**

* Expand the Assets for the intended release and read its notes.
* Select a package that explicitly matches the operating system and CPU architecture.
* Do not mechanically download the first file or use an unofficial mirror.
* If architecture or package format is unclear, consult the project documentation first.

### Operation Interface

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FW2zBR48roOx17y7sNV6x_2Fmobile_1.gif" alt="Mobile version" width="300"> <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FOgxjjepQyUiBKRRpzqkt_2Fdesktop_2.gif" alt="Desktop version">

## Add Subscription

In the **Jego Dashboard**, click **Mobile Proxy** in the left navigation bar and copy the first row, **Universal (all apps)**. It detects your client automatically and returns the matching format. If the universal URL imports no nodes or fails to update, copy the **Mihomo** row instead.

<img src="/images/subscription-universal/subscription-urls-en.png" alt="Subscription URL list on the Mobile Proxy page, with Universal (all apps) in the first row">

<div class="tip custom-block" style="padding-top: 8px">

You can also get the subscription URL on your phone: open <https://jego.us> in the phone browser and sign in to copy it.

</div>

Open FlClash, go to the **Profiles** page, click **Add profile** (the + icon), and choose **Link** (called **URL** in 0.8.99 and earlier). The screenshots below show an older version, so button positions and names differ in newer versions.

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FA1tnxVXgicb51EQ4sbmy_2Fimage_3.png" alt="New Configuration+"> <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FUCyxhXIZubhodcSGWnUg_2Fimage_1.png" alt="URL">

Copy the URL just now into the dialog box, then click submit. After successful import, you'll see the imported proxy configuration on the configuration page.

Click **three dots -> Edit** in the upper right corner of the configuration file. Don't change anything except the name.

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FZ1SIaan4pDUJBVK1Eag5_2Fimage_2.png" alt="Edit configuration">

Click **three dots -> Sync** in the upper right corner of the configuration file, which means updating the subscription file.

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FSUZB0uhm5ulHogGxgLEG_2Fimage_3.png" alt="Update configuration">

### Block QUIC (Recommended)

Browsers and AI apps such as Claude prefer QUIC (UDP port 443). When the current node does not support UDP, this traffic bypasses the proxy and connects directly, exposing your real IP. Add an added rule that blocks QUIC, and these apps switch to TCP and keep going through the proxy.

Check your FlClash version under <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Tools</span> → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">About</span>, then follow the steps for that version:

* **0.9.7 and later**: Open the <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Profiles</span> page, click the <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Profile resources</span> icon in the upper right corner (on a computer, hover over an icon to see its name), then open <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Added rules</span>. Click the <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Quick actions</span> icon in the upper right corner, select <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Block QUIC</span>, then click ✓ in the upper right corner to confirm.
* **0.9.0 to 0.9.6**: Go to <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Tools</span> → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Advanced configuration</span> → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Added rules</span>. Click the <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Quick actions</span> icon in the upper right corner (a lightning bolt in 0.9.0, a card-style icon from 0.9.1), select <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Block QUIC</span>, then click ✓ in the upper right corner to confirm.
* **Earlier versions**: Go to <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Tools</span> → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Advanced configuration</span> → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Added rules</span>. Click <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Add</span>, set **Rule name** to `AND`, enter `((NETWORK,UDP),(DST-PORT,443))` in **Content**, set **Rule target** to `REJECT`, then click <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Confirm</span>.

This rule only blocks UDP port 443, so voice calls, games, and other UDP connections are unaffected. Added rules apply to every profile and stay in place after subscription updates.

### Add Custom Rules (Optional)

If you need to customize proxy behavior for specific domains, add rules on the same page:

1. Open the <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Added rules</span> page:
   * **0.9.7 and later**: <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Profiles</span> → the <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Profile resources</span> icon in the upper right corner → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Added rules</span>
   * **0.9.6 and earlier**: <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Tools</span> → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Advanced configuration</span> → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Added rules</span>
2. Click <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Add</span>
3. Fill in the rule:
   * **Proxy type** (**Rule name** in 0.9.0 and earlier): Click to select, e.g., `DOMAIN-SUFFIX` (domain suffix matching)
   * **Content**: Click to enter, e.g., `example.com` (main domain or subdomain)
   * **Split strategy** (**Rule target** in 0.9.0 and earlier): Click to select, e.g., `DIRECT` (direct connection), `REJECT` (reject)
4. Click ✓ in the upper right corner to save (in 0.9.0 and earlier, click <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Confirm</span>)

::: tip Use Cases
Added rules are suitable for scenarios where specific domains need to go through designated nodes, such as AI development tools, specific website acceleration, etc. See [Vibe Coding Setup Guide](/en/guide/vibe-coding) for details.
:::

## Enable Proxy

Then return to the dashboard: **select Rule for outbound mode**, **turn on TUN (virtual network card)**, then click the **Start button** (▶). In 0.9.1 and later it is on the right side of the status card at the top; in 0.9.0 and earlier it is in the bottom right corner. The screenshot below shows an older version.

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FMsBeIDztWugUwwvG8IFR_2Fimage_1.png" alt="Enable proxy">

### FlClash successful running interface is as follows:

1. The IP detected by the network changes from China to overseas
2. The start button becomes a running time statistics

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FEwI9BEZZXjF4t3HaMnab_2Fimage_2.png" alt="Successfully running">

## Node Selection

::: info Proxy Interface Bug - Restart is the Solution
<img src="/images/FlClash-Config.png" alt="Proxy Selection">
If you encounter an issue where the proxy interface only shows configuration files (without displaying node servers), this is a FlClash interface bug that occurs when adding configuration for the first time. Simply restart FlClash to resolve this issue.
:::

Click on Proxy: Choose according to your actual situation.

Note: latency is only a rough hint — low latency does not guarantee fast browsing, and high latency does not always mean slow. Judge by your actual browsing experience.

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FliJ718yvcBlnxgOf1dw6_2Fimage_3.png" alt="Node selection">

## Select Outbound Mode

### **Rules / Rule: Only proxy foreign traffic**

Suitable for users who use both domestic and foreign services.

In Rule mode, mainland-China traffic connects directly and does not go through the proxy server.

When querying IP on mainland websites, you get the local IP address.

When querying IP on foreign websites, you get the proxy IP address.

Traffic routing rules cannot be comprehensive and have timeliness. If you encounter the following situations, try global proxy.

* Unable to open international websites;
* Slow loading of international websites;

### **Direct / Direct: Do not proxy any traffic**

Choosing this mode will result in inability to bypass restrictions, with the same effect as not using VPN.

### **Global / Global: Proxy all traffic**

Suitable for users who do not rely on mainland services.

In Global mode, foreign traffic goes through the proxy as usual; mainland traffic also goes through the proxy server — it works, but noticeably slower.

## FlClash Mobile Version Usage Tutorial

These steps are for Android phones and follow the 0.9.7 interface. Differences in older versions are noted in parentheses.

1. **Install**: On your phone, open the [FlClash releases page](https://github.com/chen08209/FlClash/releases), expand Assets under the latest version, then download and install the file whose name ends in `android-arm64.apk`. For older 32-bit phones, choose `android-armv7.apk`. On first launch, read the disclaimer and tap <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Agree</span>.
2. **Copy the subscription URL**: Open <https://jego.us> in the phone browser, sign in, and copy the **Universal (all apps)** row under **Mobile Proxy**.
3. **Import the subscription**: Back in FlClash, tap <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Profiles</span> at the bottom, tap <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Add profile</span> in the middle of the page (if you already have a profile, tap the **+** icon), and choose <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Link</span> (called **URL** in 0.8.99 and earlier). Paste the subscription URL and tap ✓ in the upper right corner (<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Submit</span> in 0.9.0 and earlier). The import worked when the new profile appears in the list.
4. **Start**: Tap <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Dashboard</span> at the bottom, set the outbound mode to <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Rule</span>, then tap the Start button ▶ on the right side of the status card (bottom right corner in 0.9.0 and earlier). The first time, the phone asks whether to allow a VPN connection. Tap Allow or OK.
5. **Switch nodes**: Tap <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Proxies</span> at the bottom, open **❇️Manual Select**, and choose a node.

If websites do not open after connecting, switch to another node first. If that does not help, tap **three dots -> Sync** on the profile under <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Profiles</span> to update the subscription, then try again.

You can also watch the video, starting at 2 minutes 04 seconds. It shows an older version, so follow the steps above where button positions differ.

<YouTube videoId="HtZWdMHui6I" title="FlClash Usage Tutorial Video" />
