---
jegoSupport: unsupported
tool: loon
clientKind: null
minimumOs: []
architectures: []
subscriptionFormats: []
lifecycle: current
recommendation: not-recommended
securityStatus: needs-review
supportedVersions: []
replacements: [sing-boxforapple, shadowrocket, surge, quantumult-x]
officialSources: [https://apps.apple.com/us/app/loon/id1373567447, https://nsloon.app/docs/intro]
translationKey: tool-loon
contentType: tool-guide
product: subscription-service
productArea: tools
uiSurface: null
locale: zh-Hans
status: current
owner: docs
reviewStatus: needs-review
lastVerified: 2026-07-10
platforms: [ios, ipados, tvos]
tools: [loon]
appliesTo: []
sources: [https://apps.apple.com/us/app/loon/id1373567447, https://nsloon.app/docs/intro]
title: Loon - 工具软件
description: Loon 在 Apple 平台的安装与订阅教程，以及当前受支持的替代客户端。
---

# Loon

::: danger 不推荐使用
Loon 第三方项目可能仍在维护，但 Jego 已不再支持其当前订阅协议，因此不推荐继续用于 Jego。

请使用[无忧行推荐的客户端](/subscription/#_1、关于应该使用什么客户端)
:::

## <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FrQykYPazvOUVLyWMmu7C_2Floon_2.png" width="26" height="26" alt="Loon图标"> 获取Loon

只使用本人合法账户和官方商店入口，不要购买或共享账号。Jego 已不再支持 Loon 的当前订阅协议，建议改用受支持的客户端。

## 下载 Loon

如 [Loon 官方 App Store 页面](https://apps.apple.com/us/app/loon/id1373567447)在你的合法账户地区可用，可从商店安装；Jego 用户应优先使用顶部提示中链接的推荐客户端。

## 添加订阅

在**无忧行 - 控制面板**里点击左侧导航栏**订阅节点**，复制第一行**通用（适配所有客户端）**的订阅地址，它会自动识别 Loon 并下发节点列表。Loon 能读取的线路有限，导入后没有可用节点时，请改用顶部提示中推荐的客户端。

<img src="/images/subscription-universal/subscription-urls-zh.png" alt="订阅节点页的订阅地址列表，第一行是通用（适配所有客户端）">

<div class="tip custom-block" style="padding-top: 8px">

手机上也能取订阅地址：用手机浏览器打开 <https://jego.us> 登录即可复制。

</div>

进入 Loon，依次点击 **Profile** -> **All Nodes** -> :heavy_plus_sign:，进入下图所示的界面：把复制好的订阅地址粘贴到地址栏，填写一个名字，最后点击右上角的确认按钮完成添加。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FEYFUwKu3KY9d1JL8NVE2_2Fimage_1.png" alt="添加订阅" width="300">

### 更新订阅

请按照 **Profile** -> **All Nodes** 的路径，找到如下图所示的更新按钮，点击更新，确保无忧行订阅处于最新状态。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FIhCrOe98FALWFYmAurzq_2Fimage_2.png" alt="更新订阅" width="300">

## **连接服务器**

点击Loon首页右上角的开关连接服务器。首次启动时会请求 VPN 权限，需要点击确定允许。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FxLdRMzAXNoPRs46OFvAY_2Fimage_3.png" alt="连接服务器" width="300">

## 流量模式的选择

点击首页右上角 LOON 下方的小字，点击后会展示如下图所示的流量模式，可以按需选择：

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FpJrQaTyQ0miteU5xrNGH_2Fimage_1.png" alt="流量模式" width="300">

* Global Direct （全局直连，相当于都不走代理）
* Rule Base（基于规则选择性的直连和代理）
* Global Proxy（全局代理，相当全走代理）

## 常见问题

**配置完成并开启 VPN 后仍无法连接外网**

A: 查看你的配置的代理服务器ip是否正确；在手机设置中查看Loon的**WLAN与蜂窝移动网**是否勾上。
