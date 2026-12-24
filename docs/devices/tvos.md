---
translationKey: devices-tvos
contentType: device-guide
product: subscription-service
productArea: device-selection
uiSurface: clash-tvos
locale: zh-Hans
status: current
owner: docs
reviewStatus: verified
lastVerified: 2026-12-25
dateModified: 2026-12-25
platforms: [tvos]
tools: [clash]
appliesTo: [jego-subscription]
sources: [https://clash.md/zh/platforms/tvos, https://clash.md/zh/guide/tvos, https://apps.apple.com/app/id6794257189?platform=tv]
title: tvOS 翻墙指南 - Apple TV 设备支持
description: 在 Apple TV 上安装 Clash，输入无忧行订阅地址或从 iCloud 恢复配置，然后启动、选择节点和更新。
---

# tvOS 翻墙指南

Apple TV 当前推荐使用 Apple 原生版 [Clash tvOS（官网）](https://clash.md/zh/platforms/tvos)。请先从 [App Store 下载 Clash](https://apps.apple.com/app/id6794257189?platform=tv)；下面直接说明如何添加无忧行订阅并启动。

## 复制订阅地址

1. 在手机或电脑打开 [无忧行控制面板](https://jego.us) 并登录。
2. 进入 **订阅节点**。
3. 复制第一行**通用（适配所有客户端）**的地址。通用地址导入后没有节点时，再复制 **Mihomo** 那一行。

<img class="jego-wide-screenshot" src="/images/subscription-universal/subscription-urls-zh.png" alt="订阅节点页的订阅地址列表，第一行是通用（适配所有客户端）" loading="lazy">

## 添加配置并启动

图里红圈标出的就是要选的地方；有 1、2 编号时，按顺序选。

<div class="clash-step-grid clash-step-grid--wide">
  <figure>
    <img src="/images/clash-apple/tvos/01-welcome.webp" alt="Apple TV 首次打开 Clash 时的欢迎页，红圈标出添加配置" loading="lazy">
    <figcaption>1. 首次打开后选「添加配置」。</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/tvos/02-add-profile.webp" alt="Apple TV 添加配置页面，红圈依次标出配置地址和最下面的添加配置" loading="lazy">
    <figcaption>2. 先在「配置地址」里输入订阅地址，规则保持「默认规则」，再选最下面的「添加配置」。名称可以不填。图中地址的后半段已打码。</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/tvos/03-home-ready.webp" alt="Apple TV 上的 Clash 首页，红圈标出启动按钮" loading="lazy">
    <figcaption>3. 回到首页，确认「正在使用」里是无忧行、出站模式是「规则」，然后选「启动」。</figcaption>
  </figure>
  <figure>
    <img src="/images/clash-apple/tvos/04-home-running.webp" alt="Apple TV 上已启动的 Clash 首页，显示停止按钮、连接时长和网速" loading="lazy">
    <figcaption>4. 按钮变成「停止」，下面显示「已连接」，就表示已经连上。</figcaption>
  </figure>
</div>

第一次启动时，按 tvOS 提示允许 Clash 添加 VPN 配置。

订阅地址很长，不用遥控器逐个输入：选中输入框后，附近的 iPhone 会弹出键盘通知，点开就能直接粘贴。

## 从 iCloud 恢复

iPhone、iPad 或 Mac 上的 Clash 已经添加过无忧行，可以直接同步到 Apple TV：

1. 在那台设备的 Clash 里点 **配置**，打开 **iCloud 备份与恢复**，开启 **同步配置到 Apple TV**。
2. 确认 Apple TV 登录了 iCloud。
3. 在 Apple TV 的欢迎页选 **从 iCloud 恢复**。已经有配置时，在首页的「正在使用」里选配置名，进入列表后也能看到这一项。

## 选择节点

<div class="clash-step-grid clash-step-grid--wide">
  <figure>
    <img src="/images/clash-apple/tvos/05-nodes.webp" alt="Apple TV 上的节点页面，红圈依次标出左侧的策略组和右侧的一个节点" loading="lazy">
    <figcaption>在首页选当前节点那一行，或进入「工具」→「节点」。先在左边选策略组，再在右边选节点。</figcaption>
  </figure>
</div>

保持「默认规则」时，策略组是 PROXY 和 AUTO；选「配置自带规则」时，策略组由订阅决定。节点名字来自订阅，图中只是示例。右上角的 **全部测速** 会测当前策略组的延迟。日常使用请选择 **规则** 模式；直连模式下不显示节点是正常现象。

::: tip Apple TV 没有「拒绝 QUIC」选项
节点不支持 UDP 时，QUIC 流量会绕过代理直接连接，可能露出真实 IP。在 Apple TV 上请选支持 UDP 的节点，例如 Hysteria2 或 TUIC 类型的节点。iPhone、iPad 和 Mac 可以[直接打开这个选项](/guide/clash-ios#reject-quic)。
:::

## 更新配置链接

在首页的「正在使用」里选配置名，打开无忧行这份配置，再选 **立即更新**。

## 添加后无法启动

1. 打开无忧行这份配置的详情，确认显示 **使用中**。
2. 首页的「启动」变成带「VPN 配置」字样的按钮时，先选它，按提示允许添加 VPN 配置，再选 **启动**。
3. 仍然不行，就在配置详情里选 **编辑**，重新输入从无忧行控制面板复制的订阅地址。

更多 Apple TV 界面说明见 [Clash 官方 tvOS 指南](https://clash.md/zh/guide/tvos)。

其他 Apple 设备的教程可从 [Clash Apple 使用指南](/guide/clash-apple) 选择 iOS 或 macOS。
