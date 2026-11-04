---
jegoSupport: unsupported
tool: clash-for-android
clientKind: null
minimumOs: []
architectures: []
subscriptionFormats: []
lifecycle: discontinued
recommendation: not-recommended
securityStatus: blocked
supportedVersions: []
replacements: [flclash, sing-boxforandroid]
officialSources: []
translationKey: tool-clash-for-android
contentType: tool-guide
product: subscription-service
productArea: tools
uiSurface: null
locale: zh-Hans
status: current
owner: docs
reviewStatus: needs-review
lastVerified: 2026-07-10
platforms: [android]
tools: [clash-for-android]
appliesTo: []
sources: []
title: Clash for Android - 工具软件
description: 说明 Clash for Android 已停止提供安装入口的原因，保留订阅与使用步骤供旧设备迁移参考，并提供当前可用的替代工具。
---

# Clash for Android

A Graphical user interface of clash for Android

::: danger 不推荐使用
该软件已经好几年不更新了，无忧行不推荐大家继续使用。

请使用[无忧行推荐的客户端](/subscription/#_1、关于应该使用什么客户端)
:::

::: danger 已下架
Clash for Android已于2023年11月3日下架。
:::

::: info 替代方案
可以移步 [Mihomo系列软件](/subscription/clients/mihomo) 页面获取最新软件。
:::

## <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FOSsqZTRrboImnICfYPE0_2Fclash_3.png" width="26" height="26" alt="Clash图标"> 历史获取说明

原 Google Play 与 GitHub 项目入口现已不可用，第三方 APK 聚合站也不是可核验的安全来源。本页不再提供安装包入口；请改用上方受维护的替代工具。以下界面与订阅步骤仅为迁移旧设备时识别配置所保留。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FL71PvhWJcSBBz3HTeoia_2Fimage_1.png" alt="Clash for Android界面">

## 添加订阅

在**无忧行 - 控制面板**里点击左侧导航栏**订阅节点**，复制第一行**通用（适配所有客户端）**的订阅地址，它会自动识别你用的客户端并下发对应格式。通用地址导入后没有节点或更新失败时，再复制 **Clash** 那一行。

<img src="/images/subscription-universal/subscription-urls-zh.png" alt="订阅节点页的订阅地址列表，第一行是通用（适配所有客户端）">

<div class="tip custom-block" style="padding-top: 8px">

手机上也能取订阅地址：用手机浏览器打开 <https://jego.us> 登录即可复制。

</div>

打开 Clash for Android ，依次进入 **配置** > **新配置** > **URL** 。 \
在 URL 一栏中粘贴 Clash 配置订阅链接；自动更新 (分钟) 推荐填写 **1440** ，即每 24 小时自动从链接中更新配置文件。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2Fr3VUO5pTi3Lsxa5xPKFj_2Fimage_3.png" alt="配置界面" width="300">

完成后点击右上角的 **保存** 按钮，Clash for Android 将下载配置文件，请点击 **选中** 添加的配置文件。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2Fcxxf7sxonH8ugEyreooD_2Fimage_1.png" alt="保存配置" width="300">

## 开启代理

回到 Clash for Android 主页，**启动服务**。在弹出的设置 VPN 中点击 "**允许**"，Clash for Android 便开始接管系统流量。

点击代理，在上方模式中选择对应节点即可。你亦可以选择相应应用，使用对应的代理节点。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2F4RjUE6nSLiUqpSjeX7Pu_2Fimage_2.png" alt="开启代理" width="300">

## 选择代理模式

前往 App 主页，轻点「代理 / Proxy」>「┇」>「模式 / Mode」，根据你的需求选择代理模式。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FKgx0JHC9I5UfcSThfdKI_2Fimage_3.png" alt="第一步" width="300">

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FdJ4k00uXfskraienxjBw_2Fimage_1.png" alt="第二步" width="300">

### **规则 / Rule：只代理国外流量**

适用于同时使用国内外服务的用户。

规则模式下，中国大陆的流量走本地直连，不经过代理服务器。

在大陆网站上查询 IP 得到的是本地 IP 地址。

在国外网站上查询 IP 得到的是代理 IP 地址。

分流规则无法做到全面且具有时效性，如果遇到以下情况，请尝试全局代理。

* 无法打开国际网站；
* 加载国际网站缓慢；

### **直连 / Direct：不代理任何流量**

选择此模式将导致无法翻墙，与不开 VPN 的效果一致。

### **全局 / Global：代理所有流量**

适用于不依赖大陆服务的用户。

国外流量正常走代理；大陆流量也会经过代理服务器，能用但速度明显变慢。
