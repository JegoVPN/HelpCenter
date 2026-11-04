---
jegoSupport: unsupported
tool: v2rayn
clientKind: null
minimumOs: []
architectures: []
subscriptionFormats: []
lifecycle: current
recommendation: not-recommended
securityStatus: needs-review
supportedVersions: []
replacements: [flclash, clashverge]
officialSources: [https://github.com/2dust/v2rayN]
translationKey: tool-v2rayn
contentType: tool-guide
product: subscription-service
productArea: tools
uiSurface: null
locale: zh-Hans
status: current
owner: docs
reviewStatus: needs-review
lastVerified: 2026-07-10
platforms: [windows]
tools: [v2rayn]
appliesTo: []
sources: [https://github.com/2dust/v2rayN]
title: v2rayN - 工具软件
description: v2rayN 在 Windows 上的安装与订阅教程，以及当前受支持的替代客户端。
---

# v2rayN

v2rayN 是PC 平台上一个对新手比较友好的v2ray Windows 客户端。

::: danger 不推荐使用
Jego 已不再支持 v2rayN 的当前订阅协议，建议改用受支持的替代客户端。

请使用[无忧行推荐的客户端](/subscription/#_1、关于应该使用什么客户端)
:::

## <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2F7qSsONFAwi0T78ewIQku_2Fimage_2.png" width="26" height="26" alt="v2rayN图标"> 获取 v2rayN

**v2rayN官网**下载地址：[https://github.com/2dust/v2rayN/releases](https://github.com/2dust/v2rayN/releases)

如果你还在用旧配置，可从下面下载；新安装请改用顶部推荐的客户端。下载时选择版本号后标记为 `Latest` 的稳定版本。

## 安装教程

#### 软件目录

下载完成后，找到合适的目录，推荐安装在非系统盘，解压压缩包，解压后的目录如下图所示。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FJCnIbRW02Nt9hR7tbUM6_2F1706546502-v2rayN-Floder_3.jpg" alt="v2rayN文件夹">

找到软件主程序 `v2rayN.exe` 双击鼠标左键即可开始使用，程序启动后会最小化到任务栏右下角的托盘，鼠标双击蓝色的 `V` 字小图标，即可打开软件的主界面。

## **添加订阅：**

在**无忧行 - 控制面板**里点击左侧导航栏**订阅节点**，复制第一行**通用（适配所有客户端）**的订阅地址，它会自动识别你用的客户端并下发对应格式。通用地址导入后没有节点或更新失败时，再复制 **Mihomo** 那一行。

导入后，v2rayN 会把无忧行订阅显示成一个自定义配置（使用 mihomo 内核），不会逐个列出节点；节点在这份配置的策略组里选择。建议使用 v2rayN 6.32 以上版本。如果你给这个订阅手动指定过内核（Xray 或 sing-box），配置会加载失败，请把这个订阅的内核设置改回默认。

<img src="/images/subscription-universal/subscription-urls-zh.png" alt="订阅节点页的订阅地址列表，第一行是通用（适配所有客户端）">

<div class="tip custom-block" style="padding-top: 8px">

手机上也能取订阅地址：用手机浏览器打开 <https://jego.us> 登录即可复制。

</div>

点击软件主界面的`订阅分组`，再点击`订阅分组设置`，如下图所示：

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FbI3ynYxOFBiJyBoHiEaB_2F1706686626-v2rayN-Subscription-Group_2.jpg" alt="订阅分组设置">

在弹出的窗口中点击添加，如下图所示：

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FoftpupjU8cmPHFFG0Ix3_2F1706686733-v2rayN-Subscription-Group-Settings_3.jpg" alt="添加订阅">

随后在弹窗的窗口中，输入别名，在`可选地址(Url)`部分粘贴订阅地址，点击添加，然后点击确定，如下图所示：

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FIUElXpZQESJuNS10100K_2F1706686836-v2rayN-Subscription-Group-Settings-add-Subcription_1.jpg" alt="添加订阅地址">

添加完成后，点击软件主界面的`订阅分组`，然后点击更新全部订阅(不通过代理)即可成功使用订阅地址添加节点信息，如下图所示：

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FP9Dz5MSCGgBZm9CdeXVA_2F1706687443-v2rayN-Subscription-Group-Update-Subscription-without-Proxy_2.jpg" alt="更新订阅">

## 使用教程

在添加完节点信息后，开启系统代理并选择路由模式，即可开始使用代理服务器上网了，如下面**系统代理**及**路由模式**章节所述。

#### 选择节点

在软件主界面选择任意节点，单击鼠标右键，在弹出的窗口中找到设为活动服务器即可选择节点，如下图所示，然后开启系统代理即可，也可以选择任意节点，双击鼠标左键选择节点。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FuPiGnlIgKPEkDUipRhw3_2F1707289273-v2rayN-Choose-Node_3.jpg" alt="选择节点">

#### 系统代理

按照上面的配置教程配置完服务器（节点）后，需要设置系统代理才能让浏览器支持科学上网功能，在任务栏右下角系统托盘找到软件的图标，在图标上**单击鼠标右键**，点击**自动配置系统代理**，此时软件的图标会变成**红色**，至此就可以开始使用了，打开 [Google](https://www.google.com/) 试试能不能访问吧。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FA0Vf9GqfeMmbnnhENII8_2F1706695100-v2rayN-enable-System-Proxy_1.jpg" alt="启用系统代理">

#### 路由模式

路由的功能是将入站数据按需求由不同的出站连接发出，以达到按需代理的目的。这一功能的常见用法是分流国内外流量，可以通过内部机制判断不同地区的流量，然后将它们发送到不同的出站代理，有以下三种路由模式可以选择。

* 绕过大陆(Whitelist)模式：即原先版本里的白名单，只是白名单内的网站通过节点服务器代理上网
* 黑名单(Blacklist)模式：除了黑名单内的网站，其余网站都通过节点服务器代理上网
* 全局(Global)模式：所有网站通过节点服务器代理上网

根据不同的需求选择合适的路由模式，一般选择白名单模式。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FaYKfbg1ALEl3fpQZmO82_2F1706695132-v2rayN-enable-Router-Mode_2.jpg" alt="启用路由模式">

#### 图标说明

不同状态下软件的图标颜色是不一样的，参考下表图标颜色说明。

| 图标 | 软件状态 | 说明 |
|------|----------|------|
| <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FKdVrQZoCQwhREOCayEWl_2F1706696938-v2rayN-Notify-Icon-1-32px_3.jpg" alt="清除系统代理"> | 清除系统代理 | 每次启动/重启服务的时候，强制把windows系统(ie)的代理清除掉。 |
| <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2Fmuvj47GfgR17S3hUg7js_2F1706696935-v2rayN-Notify-Icon-2-32px_1.jpg" alt="自动配置系统代理"> | 自动配置系统代理 | 每次启动/重启服务的时候，强制设定windows系统(ie)的代理。 |
| <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FurrzQD1yNOx0QKSJYQkc_2F1706696937-v2rayN-Notify-Icon-3-32px_2.jpg" alt="不改变系统代理"> | 不改变系统代理 | 每次启动/重启服务的时候，什么都不做。作用就是保留其他软件设定的代理。 |

### 常见问题

#### core 类型的区别

core类型一共有四个，分别是v2fly、SagerNet、Xray、sing-box，一般日常使用没有任何区别，随意选择哪个都可以。

#### 支持的协议

<img src="/images/image_1655215063-favicon-70x70_3.png" alt="v2rayN" width="30">VMess、VLESS、Trojan、Socks、Shadowsocks、Hysteria2、Tuic等代理协议。

#### 与 v2rayNG 的关系

<img src="/images/image_1707374615-v2rayNG-150x150_1.png" alt="v2rayNG" width="30">v2rayN 安卓手机版名为 v2rayNG，可移步至 [v2rayNG](/subscription/clients/v2rayng) 下载并查看详细教程。
