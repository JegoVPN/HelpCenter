---
translationKey: guide-clash-ios
contentType: how-to
product: subscription-service
productArea: tools
uiSurface: clash-ios
locale: zh-Hans
status: current
owner: docs
reviewStatus: verified
lastVerified: 2026-12-25
dateModified: 2026-12-25
platforms: [ios, ipados]
tools: [clash]
appliesTo: [jego-subscription]
sources: [https://clash.md/zh/platforms/ios, https://clash.md/zh/guide/ios, https://apps.apple.com/app/id6794257189?platform=iphone, https://clash.md/zh/guide/udp-fallback]
title: Clash for iOS 使用指南 - 无忧行订阅
description: 在 iPhone 和 iPad 上安装 Clash，粘贴无忧行订阅地址添加配置，然后从首页启动、选节点和更新。
---

# Clash for iOS 使用指南

本页适用于 iPhone 和 iPad。请先从 [Clash iOS 官网](https://clash.md/zh/platforms/ios) 或 [App Store](https://apps.apple.com/app/id6794257189?platform=iphone) 安装 Apple 原生版 Clash。

## 复制订阅地址

1. 打开 [无忧行控制面板](https://jego.us) 并登录。
2. 进入 **订阅节点**。
3. 复制第一行**通用（适配所有客户端）**的地址。通用地址导入后没有节点时，再复制 **Mihomo** 那一行。

<img class="jego-wide-screenshot" src="/images/subscription-universal/subscription-urls-zh.png" alt="订阅节点页的订阅地址列表，第一行是通用（适配所有客户端）" loading="lazy">

本页按 Clash 1.0.22 编写。App Store 还没有更新到 1.0.22 时，请看下面的 [1.0.21 及更早版本](#older-versions)。

## iPhone：添加配置并启动

图里红圈标出的就是要点的地方；有 1、2 编号时，按顺序点。

<div class="clash-step-grid clash-step-grid--phone">
  <figure>
    <img src="/images/clash-apple/iphone/01-home-empty.webp" alt="iPhone 上刚安装好的 Clash 首页，输入框里是 jegovpn.com 开头的订阅地址，红圈标出右边的粘贴按钮" loading="lazy">
    <figcaption>1. 打开 Clash，首页显示「还没有配置」。点输入框右边的粘贴按钮，刚才复制的地址会填进去，Clash 会自动下载并添加配置。图中地址的后半段已打码。</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/iphone/02-home-ready.webp" alt="iPhone 上的 Clash 首页，顶部显示无忧行 JegoVPN.com，红圈标出右上角的启动按钮" loading="lazy">
    <figcaption>2. 添加完成后会自动选中，首页顶部显示配置名。出站模式保持「规则」，点右上角的「启动」。</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/iphone/03-home-running.webp" alt="iPhone 上已启动的 Clash 首页，右上角按钮显示为绿色停止" loading="lazy">
    <figcaption>3. 按钮变成绿色的「停止」，下面显示连接时长，就表示已经连上。</figcaption>
  </figure>
</div>

第一次启动时，iOS 会询问是否允许 Clash 添加 VPN 配置，点 **允许**。

如果是手动输入地址，输完后点键盘上的 **完成** 才会开始添加。

## 已经有配置时再添加 {#add-another}

<div class="clash-step-grid clash-step-grid--phone">
  <figure>
    <img src="/images/clash-apple/iphone/10-profiles.webp" alt="iPhone 上的 Clash 配置页，红圈依次标出底栏的配置和右上角的加号" loading="lazy">
    <figcaption>1. 先点底栏的「配置」，再点右上角的 ＋。</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/iphone/04-add-menu.webp" alt="iPhone 上展开的加号菜单，红圈标出粘贴链接" loading="lazy">
    <figcaption>2. 在弹出的菜单里点「粘贴链接」。</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/iphone/05-paste-link.webp" alt="iPhone 上的粘贴链接页面，红圈标出输入框右边的粘贴按钮" loading="lazy">
    <figcaption>3. 点输入框右边的粘贴按钮。添加完成后页面会自动关闭。</figcaption>
  </figure>
</div>

回到配置列表，点一下刚添加的那一行就能切换过去，前面有 ✓ 的是正在使用的配置。

## iPad：添加配置并启动

步骤和 iPhone 一样，只是「配置」和「代理」在左侧栏。

<div class="clash-step-grid">
  <figure>
    <img src="/images/clash-apple/ipad/01-home-empty.webp" alt="iPad 上刚安装好的 Clash 首页，红圈标出输入框右边的粘贴按钮" loading="lazy">
    <figcaption>1. 首页显示「还没有配置」时，点输入框右边的粘贴按钮。</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/ipad/02-home-ready.webp" alt="iPad 上的 Clash 首页，顶部显示无忧行 JegoVPN.com，红圈标出启动按钮" loading="lazy">
    <figcaption>2. 确认顶部是刚添加的配置，出站模式保持「规则」，点「启动」。</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/ipad/04-add-menu.webp" alt="iPad 上的配置页，右上角加号菜单已展开，红圈标出配置和粘贴链接" loading="lazy">
    <figcaption>3. 以后再添加，先点左侧栏的「配置」，再点右上角的 ＋，然后点「粘贴链接」。</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/ipad/05-proxies.webp" alt="iPad 上的代理页面，红圈依次标出左侧栏的代理和一个节点" loading="lazy">
    <figcaption>4. 选节点时先点左侧栏的「代理」，再点策略组里的节点。</figcaption>
  </figure>
</div>

分屏或把窗口拖窄时，界面会换成和 iPhone 一样的底部页签，操作不变。

## 选择节点

<div class="clash-step-grid clash-step-grid--phone">
  <figure>
    <img src="/images/clash-apple/iphone/11-home-proxies.webp" alt="iPhone 上已启动的 Clash 首页，红圈标出代理卡片" loading="lazy">
    <figcaption>1. 在首页点「代理」卡片。</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/iphone/06-proxies.webp" alt="iPhone 上的代理页面，策略组已展开，红圈标出其中一个节点" loading="lazy">
    <figcaption>2. 点开策略组，再点想用的节点。前面有 ✓ 的是正在使用的节点，右边的数字是延迟，红点表示测速失败。</figcaption>
  </figure>
</div>

策略组的名字和数量由订阅决定，图中的 PROXY 和 AUTO 只是示例。标着「自动选最快」的策略组会自己挑延迟低的节点；想固定用某个地区，就在「手动选择」的策略组里点具体节点。

连上以后，点右上角的闪电按钮可以全部测速。延迟低不代表网速一定快，不满意就换一个节点试试。

## 出站模式

首页的**出站模式**卡片有三个选项：

- **规则**：按配置里的规则决定哪些走代理、哪些直连。日常使用选这个。
- **全局**：所有流量都走 GLOBAL 策略组里选中的节点。
- **直连**：不使用代理，这时代理页没有节点是正常现象。

## 拒绝 QUIC（推荐） {#reject-quic}

Claude、ChatGPT 等 AI 应用和浏览器会优先用 QUIC（UDP 443 端口）连接。当前节点不支持 UDP 时，这部分流量会绕过代理直接连接，对方网站可能看到你的真实 IP。Clash 自带「拒绝 QUIC」选项，默认是关闭的，打开后网页会自动改走代理。

<div class="clash-step-grid clash-step-grid--phone">
  <figure>
    <img src="/images/clash-apple/iphone/12-more.webp" alt="iPhone 上的 Clash 更多页面，红圈依次标出底栏的更多和客户端设置" loading="lazy">
    <figcaption>1. 先点底栏的「更多」，再往下滑，点「客户端设置」。iPad 从左侧栏的「更多」进入。</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/iphone/08-client-settings.webp" alt="iPhone 上的客户端设置页面，红圈标出 UDP 兜底" loading="lazy">
    <figcaption>2. 点「UDP 兜底」。</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/iphone/09-udp-fallback.webp" alt="iPhone 上的 UDP 兜底页面，红圈标出已勾选的拒绝 QUIC" loading="lazy">
    <figcaption>3. 点「拒绝 QUIC」，前面出现 ✓ 就设置好了。</figcaption>
  </figure>
</div>

选好马上生效，对所有配置都有效，更新配置后不用重新设置。节点本身支持 UDP 时，这个选项不会影响它。

「拒绝 QUIC」只处理网页这类流量。节点不支持 UDP 时，游戏、FaceTime 和语音通话仍会直接连接，露出真实 IP。如果连这些也不想露出，就选「拒绝所有走不了代理的 UDP」，代价是节点不支持 UDP 时，游戏和通话会用不了。

## 更新配置链接

无忧行调整节点后，更新一次就能拿到最新节点。

<div class="clash-step-grid clash-step-grid--phone">
  <figure>
    <img src="/images/clash-apple/iphone/07-row-menu.webp" alt="iPhone 上长按配置后弹出的菜单，红圈依次标出无忧行这一行和更新" loading="lazy">
    <figcaption>点底栏的「配置」，按住无忧行这一行不放，等菜单弹出后点「更新」。想一次更新所有配置，点列表下面的「全部更新」。</figcaption>
  </figure>
</div>

## 添加后没有节点

1. 在配置页长按这份配置，选 **更新**。
2. 仍然没有节点，就回无忧行控制面板，用 **复制** 按钮重新复制地址。手动选中文字容易漏掉字符。
3. 通用地址不行时，改用 **Mihomo** 那一行的地址，按 [上面的步骤](#add-another) 重新添加。

## 1.0.21 及更早版本 {#older-versions}

iPhone 底栏没有「配置」，就说明是 1.0.21 或更早的版本。点首页左上角的配置名，进去就能添加配置；添加后同样回到首页点 **启动**。

「拒绝 QUIC」在 1.0.21 里也有：**更多** › **应用设置** › **客户端设置** › **UDP 兜底**。

在 App Store 更新到 1.0.22 后，按本页上面的步骤操作即可。

更多 iPhone 与 iPad 界面说明见 [Clash 官方 iOS 指南](https://clash.md/zh/guide/ios)。

其他 Apple 设备的教程可从 [Clash Apple 使用指南](/guide/clash-apple) 选择 macOS 或 tvOS。
