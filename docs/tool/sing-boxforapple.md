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
officialSources: [https://github.com/SagerNet/sing-box, https://apps.apple.com/app/sing-box-mt/id6785326793]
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
sources: [https://github.com/SagerNet/sing-box, https://apps.apple.com/app/sing-box-mt/id6785326793]
title: sing-box for Apple platforms - 工具软件
description: sing-box 苹果客户端的下载与使用教程：iPhone、iPad 和 Apple TV 安装 sing-box MT，Mac 通过 Homebrew 或 GitHub 安装。
---

# sing-box for Apple platforms

sing-box for Apple platforms 是 sing-box 项目的 Apple 平台客户端，iOS、iPadOS 和 tvOS 版在 App Store 中名为 sing-box MT。具体协议、价格和可用性以官方项目及商店页面为准。

## <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FX6LBfzRlMdWyQVvPC9eg_2Fimage_1.png" width="26" height="26" alt="sing-box图标"> 获取sing-box for Apple platforms

### iPhone、iPad 和 Apple TV

通过 App Store 安装 **sing-box MT**，需要 iOS / iPadOS 15 或 tvOS 17 及以上。中国大陆区 App Store 没有上架，需要使用其他地区的 Apple Account。

* [App Store：sing-box MT](https://apps.apple.com/app/sing-box-mt/id6785326793)

::: warning 已安装 sing-box VT 的用户
sing-box VT 已经从 App Store 下架，不会再更新。请安装新的 sing-box MT，再按下面的步骤重新添加订阅。
:::

::: info 账户安全
只使用本人合法 Apple Account，不购买或共享账号，不虚构地区、电话或账单资料。商店不可用时，请选择当前地区可用的受支持工具。
:::

### Mac

Mac 版不再通过 App Store 提供，请用下面任意一种方式安装，需要 macOS 13 及以上。

* [GitHub Releases](https://github.com/SagerNet/sing-box/releases)：下载文件名以`SFM-`开头的`.pkg`安装包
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

sing-box 从 1.13 起改了界面，请先看左侧边栏有没有`Profiles`（配置）这一项，再选择对应的步骤。

**没有这一项（1.13 及以上）：** 打开客户端，停留在<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">仪表</span>（Dashboard）页，点击**配置**（Profile）卡片右上角的<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">＋</span>，选择<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">手动创建</span>（Create Manually）。

**有这一项（1.12 及更早）：** 打开客户端，进入`Profiles`，再点击`New Profile`。

接下来两种版本的填写方法相同，截图是旧版界面：

1. 名称（Name）填`Jego`
2. 类型（Type）选`远程`（Remote）
3. URL 粘贴从无忧行复制的订阅地址
4. 其他不动，直接点击`创建`（Create）

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FUVouSyaeUPhkLV9rNm2A_2Fimage_1.png" alt="macOS配置设置">

### 开启sing-box

点击Dashboard（仪表），确保配置选中刚才创建的Jego，然后点击红色圈里的`开始按钮`（新版在窗口顶部的工具栏）。如果页面显示<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">安装系统扩展</span>（Install System Extension），请先点击安装，并按系统提示允许。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FFn3jEa3uWX1o2927aGHo_2Fimage_2.png" alt="macOS开启sing-box">

#### 选择上网模式 {#macos-mode}
1.13 及以上：启动后，在**仪表**页的**模式**（Mode）卡片里选择。1.12 及更早：在 Overview 里选择。

提醒：第一次使用可能三个模式都没选中，建议点一下`Rule`。

- `Rule`：智能分流模式，按规则自动选择直连或代理
- `Direct`：直连模式，所有流量都不走代理
- `Global`：全局代理模式，所有流量都走代理

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FOHCHUCUIQ4chAL7HNnPm_2Fimage_3.png" alt="macOS上网模式">

#### 更换节点服务器 {#macos-groups}
启动后，点击左侧边栏的**组**（Groups）。

在这个页面里可以手动选择自己想使用的节点服务器。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2F1pikxhPrKq6ac7M6ltdW_2Fimage_1.png" alt="macOS节点选择">

## sing-box for iOS / SFI 使用教程

### 添加订阅

sing-box 从 1.13 起改了界面，请先看底部有没有`Profiles`（配置）这一项，再选择对应的步骤。

**没有这一项（1.13 及以上）：** 打开客户端，停留在<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">仪表</span>（Dashboard）页，点击**配置**（Profile）卡片右上角的<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">＋</span>，选择<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">手动创建</span>（Create Manually）。

**有这一项（1.12 及更早）：** 打开客户端，进入`Profiles`，再点击`New Profile`。

接下来两种版本的填写方法相同，截图是旧版界面：

1. 名称（Name）填`Jego`
2. 类型（Type）选`远程`（Remote）
3. URL 粘贴从无忧行复制的订阅地址
4. 其他不动，直接点击`创建`（Create）

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FAmFAcPyKVpuBQXXrvZKK_2F20250714-162644_2.png" alt="iOS配置设置1" width="300"> <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2Ff2h51eKe6LMghnHdmdzl_2F20250714-162647_3.png" alt="iOS配置设置2" width="300">

### 开启sing-box

点击`Dashboard`（仪表），确保配置选中刚才创建的Jego。1.13 及以上点击底部的 `▶` 启动按钮（iPad 的按钮可能在左上角），1.12 及更早打开`Enabled`开关。第一次启动时，请按系统提示允许添加 VPN 配置。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FxZVgmsq4OQLsT2eLghMZ_2F20250714-162650_1.png" alt="iOS开启sing-box1" width="300">

使用上的逻辑和上面macOS大同小异，同一套UI框架。

#### 选择上网模式 {#ios-mode}
1.13 及以上：启动后，在**仪表**页的**模式**（Mode）卡片里选择。1.12 及更早：在 Overview 标签里选择。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2Fu0p5d9m5Kv1ZFfm2hvm8_2F20250715-064637_2.png" alt="iOS开启sing-box2" width="300">
提醒：第一次使用可能三个模式都没选中，建议点一下`Rule`。

- `Rule`：智能分流模式，按规则自动选择直连或代理
- `Direct`：直连模式，所有流量都不走代理
- `Global`：全局代理模式，所有流量都走代理

#### 更换节点服务器 {#ios-groups}
1.13 及以上：启动后，点击底部状态栏里的**组**（Groups）图标，在连接图标的旁边；iPad 也可能在侧边栏里。1.12 及更早：点击 Groups 标签。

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
