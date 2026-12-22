---
jegoSupport: supported
tool: sing-boxforandroid
clientKind: null
minimumOs: []
architectures: []
subscriptionFormats: []
lifecycle: current
recommendation: recommended
securityStatus: needs-review
supportedVersions: []
replacements: []
officialSources: [https://github.com/SagerNet/sing-box, https://play.google.com/store/apps/details?id=io.nekohasekai.sfa]
translationKey: tool-sing-boxforandroid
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
tools: [sing-boxforandroid]
appliesTo: []
sources: [https://github.com/SagerNet/sing-box, https://play.google.com/store/apps/details?id=io.nekohasekai.sfa]
title: sing-box for Android - 工具软件
description: sing-box for Android 简称 SFA，SFA是sing-box官方推出的图形界面客户端，开源免费无广告。
---

# sing-box for Android

sing-box for Android 简称 SFA，SFA是sing-box官方推出的图形界面客户端，开源免费无广告。

## <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FX6LBfzRlMdWyQVvPC9eg_2Fimage_1.png" width="26" height="26" alt="sing-box图标"> 获取sing-box for Android

有Google Play的安卓用户可以通过Play进行安装sing-box for Android

* [Play Store](https://play.google.com/store/apps/details?id=io.nekohasekai.sfa)
* [Play Store (Beta)](https://play.google.com/apps/testing/io.nekohasekai.sfa)

没有Google Play的安卓用户可以通过Github下载后进行安装sing-box for Android

* [GitHub Releases](https://github.com/SagerNet/sing-box/releases)

额外科普一下：

* SFA是sing-box for Android的简称。

## 复制订阅地址

在**无忧行 - 控制面板**里点击左侧导航栏**订阅节点**，复制第一行**通用（适配所有客户端）**的订阅地址，它会自动识别你用的客户端并下发对应格式。通用地址导入后没有节点或更新失败时，再复制 **Sing-Box** 那一行。

<img src="/images/subscription-universal/subscription-urls-zh.png" alt="订阅节点页的订阅地址列表，第一行是通用（适配所有客户端）">

<div class="tip custom-block" style="padding-top: 8px">

手机上也能取订阅地址：用手机浏览器打开 <https://jego.us> 登录即可复制。

</div>

## sing-box for Android 使用教程

### 添加订阅

sing-box 从 1.13 起改了界面，请先看底部有没有`Profiles`（配置）这个标签，再选择对应的步骤。

**没有这个标签（1.13 及以上）：**

1. 打开sing-box客户端，停留在<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">仪表</span>（Dashboard）页，找到**配置**（Profiles）卡片，点击右上角的<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">＋</span>。
2. 选择<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">手动创建</span>（Create Manually）。
3. **名称**（Name）填`Jego`，**类型**（Type）选`远程`（Remote），**URL** 粘贴从无忧行复制的订阅地址。
4. 其他不动，点击<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">创建</span>（Create）。

**有这个标签（1.12 及更早）：** 进入`Profiles -> New Profile -> Create Manually`，然后按图填写。下面的截图都是这个旧版界面。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FRsirhK17unPD2bwSZu8I_2FScreenshot_2025-07-30-08-16-51-152_io_nekohasekai_sfa_1.jpg" alt="创建配置1" width="300"> <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FdSI01lsngpzA8cjod7zZ_2FScreenshot_2025-07-30-08-17-06-236_io_nekohasekai_sfa_2.jpg" alt="创建配置2" width="300">

1. Name处填`Jego`
2. Type选`Remote`
3. URL 粘贴从无忧行复制的订阅地址
4. 其他不动，直接点击`Create`

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2Fsl4SHLXeYbC8vhLnqFNM_2FScreenshot_2025-07-30-08-17-51-367_io_nekohasekai_sfa_3.jpg" alt="配置设置" width="300">

### 开启sing-box

点击`Dashboard`（仪表），确保配置选中刚才创建的Jego，然后点击右下角的 `▶` 按钮开启sing-box。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FBQfwN7xlCao01P3bCfBM_2FScreenshot_20250728_173617_com_android_vpndialogs_1.jpg" alt="VPN权限" width="300"> <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2Fq5glu31ZimAgjcxXLi5E_2FScreenshot_20250728_173755_io_nekohasekai_sfa_2.jpg" alt="sing-box运行" width="300">

第一次启动还会提示要VPN权限，点确定即可。

#### 选择上网模式
1.13 及以上：启动后，在**仪表**页的**模式**（Mode）卡片里选择。1.12 及更早：在 Overview 标签里选择。

提醒：第一次使用可能三个模式都没选中，建议点一下`Rule`。

- `Rule`：智能分流模式，按规则自动选择直连或代理
- `Direct`：直连模式，所有流量都不走代理
- `Global`：全局代理模式，所有流量都走代理

#### 更换节点服务器
1.13 及以上：启动后，点击底部状态栏里带数字的文件夹图标，打开**组**（Groups）页面。1.12 及更早：点击 Groups 标签。

在这个页面里可以手动选择自己想使用的节点服务器。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2F4cQ0AKNudR808MoJ1zOt_2FScreenshot_2025-07-30-08-18-21-604_io_nekohasekai_sfa_1.jpg" alt="节点选择1" width="300"> <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2F8rR5ZcKgpR3OQPVHoAPx_2FScreenshot_2025-07-30-08-18-27-812_io_nekohasekai_sfa_2.jpg" alt="节点选择2" width="300">

默认是自动选择，我这里自动选择在`🇸🇬 直连｜新加坡四号`的服务器，点击`Auto Select` 就可以手动选其他服务器。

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
