---
jegoSupport: supported
tool: v2rayn
clientKind: null
minimumOs: []
architectures: []
subscriptionFormats: []
lifecycle: current
recommendation: advanced
securityStatus: needs-review
supportedVersions: []
replacements: []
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
lastVerified: 2026-11-04
platforms: [windows]
tools: [v2rayn]
appliesTo: []
sources: [https://github.com/2dust/v2rayN]
title: v2rayN - 工具软件
description: 在 Windows 上安装 v2rayN（6.32 及以上），导入无忧行通用订阅并在策略组里选择节点。
---

# v2rayN

v2rayN 是PC 平台上一个对新手比较友好的v2ray Windows 客户端。

::: tip 版本要求
请使用 v2rayN 6.32 及以上版本。无忧行订阅在 v2rayN 里会导入为一个使用 mihomo 内核的自定义配置，包含全部节点和分流规则；6.32 以下的版本只能用到部分节点。
:::

## <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2F7qSsONFAwi0T78ewIQku_2Fimage_2.png" width="26" height="26" alt="v2rayN图标"> 获取 v2rayN

**v2rayN官网**下载地址：[https://github.com/2dust/v2rayN/releases](https://github.com/2dust/v2rayN/releases)

下载时选择版本号后标记为 `Latest` 的稳定版本。

## 安装教程

#### 软件目录

下载完成后，找到合适的目录，推荐安装在非系统盘，解压压缩包，解压后的目录如下图所示。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FJCnIbRW02Nt9hR7tbUM6_2F1706546502-v2rayN-Floder_3.jpg" alt="v2rayN文件夹">

找到软件主程序 `v2rayN.exe` 双击鼠标左键即可开始使用，程序启动后会最小化到任务栏右下角的托盘，鼠标双击蓝色的 `V` 字小图标，即可打开软件的主界面。

## **添加订阅：**

在**无忧行 - 控制面板**里点击左侧导航栏**订阅节点**，复制第一行**通用（适配所有客户端）**的订阅地址，它会自动识别你用的客户端并下发对应格式。通用地址导入后没有节点或更新失败时，再复制 **Mihomo** 那一行。

导入后，v2rayN 会把无忧行订阅显示成一个自定义配置（使用 mihomo 内核），不会逐个列出节点；节点在这份配置的策略组里选择。如果你给这个订阅手动指定过内核（Xray 或 sing-box），配置会加载失败，请把这个订阅的内核设置改回默认。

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

更新订阅后，选中无忧行的配置并开启系统代理，就可以开始上网了，步骤见下面的**选择节点**和**系统代理**。

#### 选择节点

更新订阅后，服务器列表里会出现一条以你填写的别名命名的配置。选中它，单击鼠标右键选择**设为活动**，也可以直接双击它。

启动后，主界面会出现**当前代理**页签，无忧行的策略组和节点都在这里。在策略组里右键想用的节点并选择**设为活动**，也可以双击节点，即可切换。

#### 系统代理

按照上面的配置教程配置完服务器（节点）后，需要设置系统代理才能让浏览器支持科学上网功能，在任务栏右下角系统托盘找到软件的图标，在图标上**单击鼠标右键**，点击**自动配置系统代理**，此时软件的图标会变成**红色**，至此就可以开始使用了，打开 [Google](https://www.google.com/) 试试能不能访问吧。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FA0Vf9GqfeMmbnnhENII8_2F1706695100-v2rayN-enable-System-Proxy_1.jpg" alt="启用系统代理">

#### 路由模式

无忧行订阅自带分流规则，不需要再选 v2rayN 的路由模式；v2rayN 的白名单、黑名单等路由设置对这份配置不起作用。

需要临时让所有网站都走代理时，可以在**当前代理**页签把模式从**规则**切换到**全局**。

#### 图标说明

不同状态下软件的图标颜色是不一样的，参考下表图标颜色说明。

| 图标 | 软件状态 | 说明 |
|------|----------|------|
| <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FKdVrQZoCQwhREOCayEWl_2F1706696938-v2rayN-Notify-Icon-1-32px_3.jpg" alt="清除系统代理"> | 清除系统代理 | 每次启动/重启服务的时候，强制把windows系统(ie)的代理清除掉。 |
| <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2Fmuvj47GfgR17S3hUg7js_2F1706696935-v2rayN-Notify-Icon-2-32px_1.jpg" alt="自动配置系统代理"> | 自动配置系统代理 | 每次启动/重启服务的时候，强制设定windows系统(ie)的代理。 |
| <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FurrzQD1yNOx0QKSJYQkc_2F1706696937-v2rayN-Notify-Icon-3-32px_2.jpg" alt="不改变系统代理"> | 不改变系统代理 | 每次启动/重启服务的时候，什么都不做。作用就是保留其他软件设定的代理。 |

### 常见问题

#### core 类型的区别

无忧行订阅会自动使用 mihomo 内核。不要在订阅或配置里手动改成 Xray、sing-box 等其他内核，否则配置会加载失败。

#### 支持的协议

<img src="/images/image_1655215063-favicon-70x70_3.png" alt="v2rayN" width="30">VMess、VLESS、Trojan、Socks、Shadowsocks、Hysteria2、Tuic等代理协议。

#### 与 v2rayNG 的关系

<img src="/images/image_1707374615-v2rayNG-150x150_1.png" alt="v2rayNG" width="30">v2rayN 的安卓版叫 v2rayNG，但无忧行订阅不能在 v2rayNG 中使用。安卓手机请改用 [sing-box for Android](/subscription/clients/sing-boxforandroid) 或 [FlClash](/subscription/clients/flclash)。
