---
translationKey: guide-clash-macos
contentType: how-to
product: subscription-service
productArea: tools
uiSurface: clash-macos
locale: zh-Hans
status: current
owner: docs
reviewStatus: verified
lastVerified: 2026-12-25
dateModified: 2026-12-25
platforms: [macos]
tools: [clash]
appliesTo: [jego-subscription]
sources: [https://clash.md/zh/platforms/macos, https://clash.md/zh/guide/macos, https://apps.apple.com/app/id6794257189?platform=mac, https://clash.md/zh/guide/udp-fallback]
title: Clash for macOS 使用指南 - 无忧行订阅
description: 在 Mac 上安装 Clash，粘贴无忧行订阅地址添加配置，然后启动、选择节点和更新。
---

# Clash for macOS 使用指南

请先从 [Clash macOS 官网](https://clash.md/zh/platforms/macos) 或 [App Store](https://apps.apple.com/app/id6794257189?platform=mac) 安装 Apple 原生版 Clash。

## 复制订阅地址

1. 打开 [无忧行控制面板](https://jego.us) 并登录。
2. 进入 **订阅节点**。
3. 复制第一行**通用（适配所有客户端）**的地址。通用地址导入后没有节点时，再复制 **Mihomo** 那一行。

<img class="jego-wide-screenshot" src="/images/subscription-universal/subscription-urls-zh.png" alt="订阅节点页的订阅地址列表，第一行是通用（适配所有客户端）" loading="lazy">

## 添加配置并启动

本页按 Clash 1.0.22 编写。图里红圈标出的就是要点的地方；有 1、2 编号时，按顺序点。

<div class="clash-step-grid clash-step-grid--wide">
  <figure>
    <img src="/images/clash-apple/macos/01-profiles-empty.webp" alt="Mac 上还没有配置时的 Clash 配置页，红圈依次标出左侧栏的配置和输入框右边的粘贴按钮" loading="lazy">
    <figcaption>1. 先点左侧栏的「配置」，再点输入框右边的粘贴按钮。刚才复制的地址会填进去，Clash 会自动下载并添加。图中地址的后半段已打码。</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/macos/02-profiles.webp" alt="Mac 上的 Clash 配置页，红圈标出无忧行这一行左边的圆圈" loading="lazy">
    <figcaption>2. 确认无忧行这一行左边的圆圈已勾选；没有勾选就点一下圆圈。</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/macos/03-home-ready.webp" alt="Mac 上的 Clash 首页，红圈依次标出左侧栏的首页和右上角的启动按钮" loading="lazy">
    <figcaption>3. 点左侧栏的「首页」，出站模式保持「规则」，再点右上角的「启动」。</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/macos/04-home-running.webp" alt="Mac 上已启动的 Clash 首页，右上角按钮显示为绿色停止" loading="lazy">
    <figcaption>4. 按钮变成绿色的「停止」并显示连接时长，就表示已经连上。</figcaption>
  </figure>
</div>

第一次启动时，按钮可能显示 **设置** 或 **激活**。先点它，再按 macOS 的提示允许 Clash 添加 VPN 配置。

如果是手动输入地址，输完后按回车才会开始添加。

## 选择节点

<div class="clash-step-grid clash-step-grid--wide">
  <figure>
    <img src="/images/clash-apple/macos/05-proxies.webp" alt="Mac 上的代理页面，红圈依次标出左侧栏的代理和一个节点" loading="lazy">
    <figcaption>先点左侧栏的「代理」，展开策略组，再点一个节点。蓝色高亮的是正在使用的节点。</figcaption>
  </figure>
</div>

策略组的名字和数量由订阅决定，图中的 PROXY 和 AUTO 只是示例。连上以后点 **全部测速** 可以比较延迟。

菜单栏图标里也能启动、停止、切换出站模式、换配置和选节点，不用打开主窗口。日常使用请选择 **规则** 模式。

## 拒绝 QUIC（推荐） {#reject-quic}

Claude、ChatGPT 等 AI 应用和浏览器会优先用 QUIC（UDP 443 端口）连接。当前节点不支持 UDP 时，这部分流量会绕过代理直接连接，对方网站可能看到你的真实 IP。Clash 自带「拒绝 QUIC」选项，默认是关闭的，打开后网页会自动改走代理。

<div class="clash-step-grid clash-step-grid--wide">
  <figure>
    <img src="/images/clash-apple/macos/07-more.webp" alt="Mac 上的 Clash 更多页面，红圈依次标出左侧栏的更多和客户端设置" loading="lazy">
    <figcaption>1. 先点左侧栏的「更多」，再点「客户端设置」。</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/macos/08-client-settings.webp" alt="Mac 上的客户端设置页面，红圈标出 UDP 兜底" loading="lazy">
    <figcaption>2. 点「UDP 兜底」。</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/macos/06-udp-fallback.webp" alt="Mac 上的 UDP 兜底窗口，红圈标出已勾选的拒绝 QUIC" loading="lazy">
    <figcaption>3. 点「拒绝 QUIC」，前面出现 ✓ 就设置好了，再点右上角的 ✕ 关闭窗口。</figcaption>
  </figure>
</div>

选好马上生效，对所有配置都有效，更新配置后不用重新设置。节点本身支持 UDP 时，这个选项不会影响它。

「拒绝 QUIC」只处理网页这类流量。节点不支持 UDP 时，游戏、FaceTime 和语音通话仍会直接连接，露出真实 IP。如果连这些也不想露出，就选「拒绝所有走不了代理的 UDP」，代价是节点不支持 UDP 时，游戏和通话会用不了。

## 更新配置链接

<div class="clash-step-grid clash-step-grid--wide">
  <figure>
    <img src="/images/clash-apple/macos/09-profile-more.webp" alt="Mac 上的 Clash 配置页，红圈依次标出左侧栏的配置和无忧行这一行右边的更多按钮" loading="lazy">
    <figcaption>先点左侧栏的「配置」，再点无忧行这一行右边的「⋯」，在菜单里选「更新」。</figcaption>
  </figure>
</div>

点右上角的 ⟳ 可以一次更新全部配置。

更新后仍然没有节点，请从无忧行控制面板重新复制订阅地址再添加；通用地址不行时，改用 **Mihomo** 那一行的地址。

## 1.0.21 及更早版本

配置同样从左侧栏的 **配置** 进入。主要区别是网络工具在左侧栏的 **工具** 里，客户端设置在 **更多** › **应用设置** 里。

更多 Mac 界面说明见 [Clash 官方 macOS 指南](https://clash.md/zh/guide/macos)。

其他 Apple 设备的教程可从 [Clash Apple 使用指南](/guide/clash-apple) 选择 iOS 或 tvOS。
