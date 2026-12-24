---
translationKey: guide-vibe-coding
contentType: how-to
product: subscription-service
productArea: scenario-tutorial
uiSurface: null
locale: en
status: current
owner: docs
reviewStatus: needs-review
lastVerified: 2026-12-25
platforms: [windows, macos, linux, android, ios, ipados, harmonyos]
tools: [flclash]
appliesTo: []
sources: []
title: How to Use Jego for Vibe Coding - AI Development Tools Proxy Configuration Tutorial
description: Configure and verify a proxy path for AI coding tools like Claude Code and Cursor using FlClash as the example, while separating connectivity from third-party account eligibility.
---

# How to Use Jego for Vibe Coding

## AI Development Tools Proxy Configuration Tutorial

<img src="/images/ClaudeCode.png" alt="Claude Code AI Development Tool Interface" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1); margin: 20px 0;">

This guide uses the Jego subscription service and FlClash to configure a proxy for an IDE or command-line tool.

::: tip Applicable Scope
This tutorial uses the FlClash desktop interface. Other clients have different menus; [Install by device](/en/subscription/#install-by-device) opens the matching complete guide.

The key is understanding virtual network adapter mode and node routing strategies.
:::

## Configuration Steps

### 1. Dashboard: Enable Virtual Network Adapter and Rule Mode

In FlClash's dashboard:

* Enable <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Virtual Network Adapter</span> (TUN mode)
* Set Outbound Mode to <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Rule Mode</span>

<img src="/images/vibecoding/1.png" alt="Dashboard: Enable Virtual Network Adapter and Rule Mode" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1); margin: 16px 0; max-width: 800px; width: 100%;">

::: info Why a virtual network adapter helps
Virtual Network Adapter (TUN) mode can process traffic the operating system routes to the virtual interface and is often used for desktop apps that ignore system proxy. Permissions, route exceptions, other VPNs, and app behavior still matter, so it cannot guarantee that every request uses the proxy.

If you only need browser access, we recommend using the [Jego browser extension](/en/guide/usage).
:::

### 2. Profiles Page: Select Subscription

On the Profiles page:

* Make sure to select the <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Jego</span> subscription file
* Keep the default auto-update settings

### 3. Proxy Page: Node Selection

Configure the following on the proxy page (node selection):

* Under **❇️Manual Select**, choose a current candidate exposed by the Dashboard that can connect.
* If **🤖 ChatGPT Group** still appears, choose a candidate from it and verify with the real API destination. “Hong Kong Ultra” and “Singapore Pro+” in the screenshot are historical examples, not promises that those names or performance remain.

<img src="/images/vibecoding/2.png" alt="Proxy Page: Node Selection" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1); margin: 16px 0; max-width: 800px; width: 100%;">

::: tip Node Selection Guide
Node names and groups come from the current subscription configuration and can change. Compare bandwidth, stability, and third-party availability through actual results on the same network and at the same time.
:::

### 4. Added Rules Page: Block QUIC

Claude and other AI apps prefer QUIC (UDP port 443). When the current node does not support UDP, this traffic bypasses the proxy and connects directly, so the destination site sees your real IP. After QUIC is blocked, apps switch to TCP and the traffic keeps going through the proxy.

Check your FlClash version under <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Tools</span> → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">About</span>, then follow the steps for that version:

* **0.9.7 and later**: Open the <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Profiles</span> page, click the <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Profile resources</span> icon in the upper right corner (on a computer, hover over an icon to see its name), then open <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Added rules</span>. Click the <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Quick actions</span> icon in the upper right corner, select <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Block QUIC</span>, then click ✓ in the upper right corner to confirm.
* **0.9.0 to 0.9.6**: Go to <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Tools</span> → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Advanced configuration</span> → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Added rules</span>. Click the <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Quick actions</span> icon in the upper right corner (a lightning bolt in 0.9.0, a card-style icon from 0.9.1), select <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Block QUIC</span>, then click ✓ in the upper right corner to confirm.
* **Earlier versions**: Go to <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Tools</span> → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Advanced configuration</span> → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Added rules</span>. Click <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Add</span>, set **Rule name** to `AND`, enter `((NETWORK,UDP),(DST-PORT,443))` in **Content**, set **Rule target** to `REJECT`, then click <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Confirm</span>.

A rule starting with `AND,((NETWORK,UDP),(DST-PORT,443))` then appears in the added rules list. It only blocks UDP port 443, so voice calls, games, and other UDP connections are unaffected. Added rules apply to every profile and stay in place after subscription updates.

**If you use [Clash Verge Rev](/en/subscription/clients/clashverge)**, add a prepend rule in the profile's rule editor:

1. Open the <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Profiles</span> page on the left, right-click the Jego profile card, and select <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Edit Rules</span>.
2. In the **Edit Rules** window, set **Rule Type** to `Logical AND (AND)`, enter `((NETWORK,UDP),(DST-PORT,443))` in **Rule Content**, and set **Proxy Policy** to `Intercepts requests (REJECT)`.
3. Click <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Prepend Rule</span>. The rule appears at the top of the list. Then click <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Save</span>.

After you save, the current profile is reactivated automatically. Open the <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Rules</span> page: if the first rule has type `AND` and policy `REJECT`, it is working. The rule is stored with this profile, so it stays in place after subscription updates; if you import another profile later, add it to that profile too.

::: warning Don't add it with Extend Config
Some older guides tell you to put `prepend-rules` in the global Extend Config (Merge) file. The current version of Clash Verge Rev ignores that field, so the rule never takes effect. Use **Edit Rules** as shown above.
:::

**With Clash for Apple platforms** ([iPhone / iPad](/en/guide/clash-ios#reject-quic), [Mac](/en/guide/clash-macos#reject-quic)), no rule is needed: open <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">More</span> → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Client Settings</span> → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">UDP Fallback</span> and choose <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Reject QUIC</span>. It is off by default and applies to every profile once selected.

### 5. Start Service

Return to the dashboard and click the <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Start</span> button in the lower right corner to activate the proxy service.

<img src="/images/vibecoding/3.png" alt="Start Service" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1); margin: 16px 0; max-width: 800px; width: 100%;">

After starting, check the status, start time, virtual-adapter state, and outbound mode shown by the app, then open a test page or run the command below to confirm the connection.

### 6. Request Page: Verify Traffic Routing

On the request page (or connections page), confirm that traffic is being routed correctly:

* Check whether an AI hostname such as `api.openai.com` or `api.anthropic.com` matches the node currently chosen for the AI group. It should not show as direct (DIRECT); if it does, first confirm that the Block QUIC rule from step 4 has been added.
* Check whether an ordinary hostname matches the expected general group or direct rule. Record only hostnames; never publish query strings, tokens, or request content.

::: warning Custom Routing
If you need custom routing rules, you can add them to FlClash's added rules.

**Example Steps**:

For instance, if you need DeepSeek.com to connect directly (without proxy), follow these steps:

1. Open the <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Added rules</span> page:
   * **0.9.7 and later**: <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Profiles</span> → the <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Profile resources</span> icon in the upper right corner → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Added rules</span>
   * **0.9.6 and earlier**: <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Tools</span> → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Advanced configuration</span> → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Added rules</span>
2. Click <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Add</span>
3. Fill in the rule:
   * **Proxy type** (**Rule name** in 0.9.0 and earlier): Click to select, e.g., `DOMAIN-SUFFIX` (domain suffix matching)
   * **Content**: Click to enter, e.g., `deepseek.com` (main domain or subdomain)
   * **Split strategy** (**Rule target** in 0.9.0 and earlier): Click to select, e.g., `DIRECT` (direct connection)
4. Click ✓ in the upper right corner to save (in 0.9.0 and earlier, click <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">Confirm</span>)

After this setup, visits to DeepSeek.com will bypass the proxy and use your local network directly.
:::

## Verify Configuration

You can check the public exit IP of this one request from the command line. The third-party lookup service will see that exit address — skip this step if you prefer, and check the client's request page instead:

```bash
curl ip.sb
```

The returned address belongs only to this test request; it does not prove that every domain, IDE/CLI, or third-party account uses the same path. Test the actual tool after configuring it.

::: tip Further Verification
You can also try using AI features in Cursor or other AI coding tools, such as code completion or chat, to verify that you can access AI services normally.
:::

## Common Issues

### AI tool connection failure

1. **Check if virtual network adapter is enabled**: Ensure TUN mode is active
2. **Check node selection**: Confirm that the current AI group has a usable candidate selected.
3. **Check subscription updates**: Run one manual update per the client tutorial and record its time.
4. **Review request logs**: Inspect only redacted lines relevant to this incident; never publish tokens or request content.

### Using system proxy mode

Yes, depending on whether the AI tool honors system proxy or supports proxy environment variables. Test system proxy first; if the app demonstrably bypasses it, evaluate TUN and retest. Neither method guarantees stability.

### Configure other proxy tools

The objective is similar, but menus and capabilities are not necessarily the same. Follow the specific tool tutorial for proxy entry, rule mode, node groups, and verification rather than copying FlClash buttons or old node names.

## Related Links

* [FlClash Complete Tutorial](/en/subscription/clients/flclash) - Learn all FlClash features
* [Clash Verge Rev Tutorial](/en/subscription/clients/clashverge) - Multi-platform client tutorial
* [sing-box Tutorial](/en/subscription/clients/sing-box) - Lightweight proxy tool
* [Node Selection Guide (browser extension)](/en/guide/node-selection) - How to choose and verify nodes in the browser extension
* [Device Configuration Overview](/en/subscription/) - View proxy guides for all devices
