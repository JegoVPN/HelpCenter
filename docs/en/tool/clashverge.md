---
jegoSupport: supported
tool: clashverge
clientKind: null
minimumOs: []
architectures: []
subscriptionFormats: []
lifecycle: current
recommendation: recommended
securityStatus: needs-review
supportedVersions: []
replacements: []
officialSources: [https://github.com/clash-verge-rev/clash-verge-rev]
translationKey: tool-clashverge
contentType: tool-guide
product: subscription-service
productArea: tools
uiSurface: null
locale: en
status: current
owner: docs
reviewStatus: needs-review
lastVerified: 2026-07-10
platforms: [windows, macos, linux]
tools: [clashverge]
appliesTo: []
sources: [https://github.com/clash-verge-rev/clash-verge-rev]
title: Clash Verge Rev - Tools & Software
description: Install Clash Verge Rev, import the Jego subscription, and start the connection.
---

# Clash Verge Rev

::: info Welcome
This guide covers Clash Verge Rev 2.2 to 2.6. Some screenshots come from an earlier version, so details may look slightly different from yours. Follow the button names in the text.
:::

Clash Verge Rev is the continuation of Clash Verge, a multi-platform proxy client developed based on Tauri using the Mihomo (formerly ClashMeta) kernel, supporting Alpha version kernel switching. It features a clean and beautiful user interface with customizable theme colors, proxy group/tray icons, and CSS Injection. Configuration file management and enhancement (Merge and Script), configuration file syntax hints. System proxy and guard, TUN (virtual network card) mode. Visual node and rule editing. WebDav configuration backup and synchronization.

## <img src="/images/clashvergelogo.png" width="26" height="26" alt="Clash Verge Rev"> Download Clash Verge Rev

### Github release
[https://github.com/clash-verge-rev/clash-verge-rev/releases/latest](https://github.com/clash-verge-rev/clash-verge-rev/releases/latest)

After opening the Github Release page, you'll see many installation packages. Don't worry, just download and install according to your operating system.

#### Windows
Windows 7 users should upgrade to Win10/11 first.

If you're unsure about your computer's system architecture, download the x64 architecture file (currently used by most Windows computers).

#### macOS
macOS 10 is not supported, please upgrade macOS to version 11 or higher.

On Apple silicon (M-series) download the aarch64 dmg; on Intel download the x64 dmg.

### Operation Interface

<img src="/images/screenshot-20250807-123729.png" alt="Desktop version">

## Adding Subscription

In the **Jego Dashboard**, click **Mobile Proxy** in the left navigation bar and copy the first row, **Universal (all apps)**. It detects your client automatically and returns the matching format. If the universal URL imports no nodes or fails to update, copy the **Mihomo** row instead.

<img src="/images/subscription-universal/subscription-urls-en.png" alt="Subscription URL list on the Mobile Proxy page, with Universal (all apps) in the first row">

<div class="tip custom-block" style="padding-top: 8px">

You can also get the subscription URL on your phone: open <https://jego.us> in the phone browser and sign in to copy it.

</div>

Open Clash Verge Rev and click **Import Profiles** in the top-left corner of the main content area on the homepage. The app takes you to the **Profiles** page. If the homepage doesn't show this entry, click **Profiles** on the left instead.

<img src="/images/screenshot-20250807-121741.png" alt="Import Subscription">

On the **Profiles** page, click <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">New</span> in the top-right corner. In the **Create Profile** window, the **Type** defaults to `Remote`, **Name** should be `Jego`, description can be left blank, **Subscription Link** should be the subscription URL copied from the Jego Dashboard, **Update Interval** should be changed to `1440` minutes, then click **Save**.

<img src="/images/screenshot-20250807-121847.png" alt="Edit Configuration">

Click the **refresh icon** in the top-right corner of the Jego **subscription card** to download the subscription. When the update time on the card changes to **a few seconds ago**, the update worked. Earlier versions also show a green success message in the top-right corner, as in the image below; newer versions don't, and that is normal.

<img src="/images/screenshot-20250807-121933.png" alt="Update Subscription">

## Enable Proxy

Then return to the homepage: turn on **System Proxy** and **TUN Mode** to enable the proxy. The node server defaults to automatic selection, but you can also select from the **Current Node** card. See the demonstration video below.

<video src="/videos/20250807-122133.mp4" controls></video>

### Clash Verge Rev interface when running successfully:

1. The IP in the IP information card changes from China to overseas
2. The website test card shows latency for Google and Youtube

<img src="/images/screenshot-20250807-130145.png" alt="Running Successfully">

## Block QUIC (Recommended) {#block-quic}

Claude and other AI apps, as well as browsers, prefer QUIC (UDP port 443). When the current node does not support UDP, this traffic bypasses the proxy and connects directly, so the destination site sees your real IP. After you add a prepend rule that blocks QUIC, these apps switch to TCP and the traffic keeps going through the proxy.

1. Open the <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Profiles</span> page on the left, right-click the Jego profile card, and select <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Edit Rules</span>.
2. In the **Edit Rules** window, set **Rule Type** to `Logical AND (AND)`, enter `((NETWORK,UDP),(DST-PORT,443))` in **Rule Content**, and set **Proxy Policy** to `Intercepts requests (REJECT)`. Earlier versions show only `AND` and `REJECT`.
3. Click <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Prepend Rule</span>. The rule appears at the top of the list. Then click <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Save</span>.

After you save, the current profile is reactivated automatically. Open the <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Rules</span> page: if the first rule has type `AND` and policy `REJECT`, it is working. The rule is stored with this profile, so it stays in place after subscription updates; if you import another profile later, add it to that profile too.

This rule only blocks UDP port 443, so voice calls, games, and other UDP connections are unaffected.

::: warning Don't add it with Extend Config
Some older guides tell you to put `prepend-rules` in the global Extend Config (Merge) file. The current version of Clash Verge Rev ignores that field, so the rule never takes effect. Use **Edit Rules** as shown above.
:::

## Set a Rule for One Website or App (2.6.0 and Later) {#connection-rule}

To make a website or app always use the proxy or always connect directly, set a rule from its connection record. You don't need to write the rule by hand.

1. Open the website or app first so that it creates a connection. Then open the <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Connections</span> page on the left and click that connection to see its details.
2. Click <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Configure rule…</span>. Under **Match by**, choose `Domain` for a website or `Process` for an app. For a domain, you can also choose `Only this domain` or `This domain and all its subdomains`.
3. Under **Proxy Policy**, choose a proxy group to use the proxy, or `Data goes directly outbound (DIRECT)` to connect without it.
4. Click <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Add and apply</span>. If the rule already exists, the button reads **Save and apply**.

The rule applies only to new connections, so refresh the page or restart the app afterwards. It works only in **Rule** mode and is stored with the current profile, so set it again if you switch to another profile.

Version 2.5 and earlier don't have this entry. Update the app first, or add the rule manually with **Edit Rules** as shown above.

## Select Proxy Mode

### **Rule Mode: Only proxy overseas traffic**

Suitable for users who use both domestic and international services.

In Rule mode, mainland-China traffic connects directly and does not go through the proxy server.

When querying IP on mainland websites, you get the local IP address.

When querying IP on overseas websites, you get the proxy IP address.

Traffic routing rules cannot be comprehensive and have timeliness. If you encounter the following situations, try global proxy.

* Unable to open international websites;
* Slow loading of international websites;

### **Global Mode: Proxy all traffic**

All traffic goes through the proxy server, suitable for scenarios requiring global proxy access, users who don't rely on mainland services.

In Global mode, foreign traffic goes through the proxy as usual; mainland traffic also goes through the proxy server — it works, but noticeably slower.

### **Direct Mode: No proxy for any traffic**

Selecting this mode will route all traffic without going through proxy server nodes, but through the Mihomo kernel to forward to the target server, which will result in inability to bypass restrictions, same effect as not using VPN.
