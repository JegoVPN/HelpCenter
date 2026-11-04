---
jegoSupport: supported
tool: sing-boxforapple
clientKind: null
minimumOs: []
architectures: []
subscriptionFormats: []
lifecycle: current
recommendation: recommended
securityStatus: needs-review
supportedVersions: []
replacements: []
officialSources: [https://github.com/SagerNet/sing-box, https://apps.apple.com/app/sing-box-vt/id6673731168]
translationKey: tool-sing-boxforapple
contentType: tool-guide
product: subscription-service
productArea: tools
uiSurface: null
locale: zh-Hans
status: current
owner: docs
reviewStatus: needs-review
lastVerified: 2026-07-10
platforms: [macos, ios, ipados, tvos]
tools: [sing-boxforapple]
appliesTo: []
sources: [https://github.com/SagerNet/sing-box, https://apps.apple.com/app/sing-box-vt/id6673731168]
title: sing-box for Apple platforms - 工具软件
description: sing-box for Apple platforms 在 App Store 中名为 sing-box VT；当前协议、价格和平台以官方来源为准。
---

# sing-box for Apple platforms

sing-box for Apple platforms 在 App Store 中名为 sing-box VT，是 sing-box 项目的 Apple 平台客户端。具体协议、价格和可用性以官方项目及商店页面为准。

## <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FX6LBfzRlMdWyQVvPC9eg_2Fimage_1.png" width="26" height="26" alt="sing-box图标"> 获取sing-box for Apple platforms

### 苹果全家桶系列

macOS、iOS、iPadOS 和 tvOS 可通过 App Store 安装；是否可见由 Apple 与开发者按合法账户地区决定。

* [App Store](https://apps.apple.com/app/sing-box-vt/id6673731168)

::: info 账户安全
只使用本人合法 Apple Account，不购买或共享账号，不虚构地区、电话或账单资料。商店不可用时，请选择当前地区可用的受支持工具。
:::

macOS还可以通过Github和命令行安装

* [GitHub Releases](https://github.com/SagerNet/sing-box/releases)
* 命令行：`brew install sfm`

额外科普一下：

* SFI是sing-box for iOS的简称；
* SFM是sing-box for macOS的简称；
* SFT是sing-box for tvOS的简称。

## 复制订阅地址

在**无忧行 - 控制面板**里点击左侧导航栏**订阅节点**，复制第一行**通用（适配所有客户端）**的订阅地址，它会自动识别你用的客户端并下发对应格式。通用地址导入后没有节点或更新失败时，再复制 **Sing-Box** 那一行。

<img src="/images/subscription-universal/subscription-urls-zh.png" alt="订阅节点页的订阅地址列表，第一行是通用（适配所有客户端）">

<div class="tip custom-block" style="padding-top: 8px">

手机上也能取订阅地址：用手机浏览器打开 <https://jego.us> 登录即可复制。

</div>

## sing-box for macOS / SFM 使用教程

### 添加订阅

打开sing-box客户端，进入`Profiles -> New Profile`

1. Name处填`Jego`
2. Type选`Remote`
3. URL黏贴从无忧行复制的`sing-box的订阅URL`
4. 其他不动，直接点击`Create`

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FUVouSyaeUPhkLV9rNm2A_2Fimage_1.png" alt="macOS配置设置">

### 开启sing-box

点击Dashboard，确保Profile选中刚才创建的Jego，然后点击红色圈里的`开始按钮`。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FFn3jEa3uWX1o2927aGHo_2Fimage_2.png" alt="macOS开启sing-box">

#### Overview - 选择上网模式
提醒：第一次使用可能三个模式都没选中，建议点一下`Rule`。

- `Rule`：智能分流模式，按规则自动选择直连或代理
- `Direct`：直连模式，所有流量都不走代理
- `Global`：全局代理模式，所有流量都走代理

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FOHCHUCUIQ4chAL7HNnPm_2Fimage_3.png" alt="macOS上网模式">

#### Groups - 更换节点服务器
在这个页面里可以手动选择自己想使用的节点服务器。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2F1pikxhPrKq6ac7M6ltdW_2Fimage_1.png" alt="macOS节点选择">

## sing-box for iOS / SFI 使用教程

### 添加订阅

打开sing-box客户端，进入`Profiles -> New Profile`

1. Name处填`Jego`
2. Type选`Remote`
3. URL黏贴从无忧行复制的`sing-box的订阅URL`
4. 其他不动，直接点击`Create`

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FAmFAcPyKVpuBQXXrvZKK_2F20250714-162644_2.png" alt="iOS配置设置1" width="300"> <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2Ff2h51eKe6LMghnHdmdzl_2F20250714-162647_3.png" alt="iOS配置设置2" width="300">

### 开启sing-box

点击`Dashboard`，确保Profile选中刚才创建的Jego，然后点击`Enabled`开关。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FxZVgmsq4OQLsT2eLghMZ_2F20250714-162650_1.png" alt="iOS开启sing-box1" width="300">

使用上的逻辑和上面macOS大同小异，同一套UI框架。

#### Overview 标签 - 选择上网模式
<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2Fu0p5d9m5Kv1ZFfm2hvm8_2F20250715-064637_2.png" alt="iOS开启sing-box2" width="300">
提醒：第一次使用可能三个模式都没选中，建议点一下`Rule`。

- `Rule`：智能分流模式，按规则自动选择直连或代理
- `Direct`：直连模式，所有流量都不走代理
- `Global`：全局代理模式，所有流量都走代理

#### Groups 标签 - 更换节点服务器
<img src="/images/singbox-ios-groups.png" alt="sing-box groups" width="300">
在这个页面里可以手动选择自己想使用的节点服务器。

连接成功后，打开 www.google.com 等境外网站，能正常访问就说明配置生效。

## sing-box 常见问题

### 仅境内网站可以访问时

**🟡 情况一：刚启动时**

刚启动的一两分钟内，客户端可能正在测试节点或下载规则文件，部分网站会暂时打不开。可以稍等片刻，或按下面的方法手动选择节点。

> ✅ 解决方法：如果不想等待测速过程，可以手动选择一个可用节点，这样就能立即访问境外网站。

**🟡 情况二：使用过程中出现相同问题**

如果在使用过程中也突然无法访问境外网站，很可能是当前所选节点不可用或连接质量差。

> ✅ 解决方法：请检查当前节点的连通性，必要时手动切换到一个稳定可用的节点，即可恢复访问。

---

**💡** 注意：此问题不会影响境内网站的访问，也不影响基于境外 IP 的服务（如 Telegram）的使用，只影响访问境外域名的网站。

### ⚠️ 报"服务错误"，无法启动服务

启动时如果遇到下图这个错误：

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FI7tmp4qdI0FYxbbPmGdN_2F20250720133807_3.jpg" alt="服务错误" width="300">

```xml
(packet-tunnel) error: start service: initialize rule-set[2]: initial rule-set: geosite-geolocation-cn: Get "https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-geolocation-cn.srs": context deadline exceeded | initialize rule-set[2]: initial rule-set: geoip-cn: Get "https://raw.githubusercontent.com/SagerNet/sing-geoip/rule-set/geoip-cn.srs": initialize rule-set[2]: initial rule-set: geosite-geolocation-cn: Get "https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-geolocation-cn.srs": context deadline exceeded | initialize rule-set[2]: initial rule-set: geosite-geolocation-!cn: Get "https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-geolocation-!cn.srs": initialize rule-set[2]: initial rule-set: geosite-geolocation-cn: Get "https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-geolocation-cn.srs": context deadline exceeded
```

**🟡 问题原因：**这是因为你的网络环境无法访问 GitHub，导致无法加载规则文件。

✅ **解决方法：**请尝试切换网络，比如：

* 改用其他 Wi-Fi
* 切换为移动网络（如 4G/5G）
* 更换网络运营商（如从电信换联通、找朋友要热点）

**💡 注意：**只要成功加载一次规则文件，之后就不会再报这个错。
