---
jegoSupport: supported
tool: clashverge
clientKind: null
minimumOs: []
architectures: []
subscriptionFormats: []
lifecycle: current
recommendation: recommended
securityStatus: needs-review
supportedVersions: []
replacements: []
officialSources: [https://github.com/clash-verge-rev/clash-verge-rev]
translationKey: tool-clashverge
contentType: tool-guide
product: subscription-service
productArea: tools
uiSurface: null
locale: zh-Hans
status: current
owner: docs
reviewStatus: needs-review
lastVerified: 2026-07-10
platforms: [windows, macos, linux]
tools: [clashverge]
appliesTo: []
sources: [https://github.com/clash-verge-rev/clash-verge-rev]
title: Clash Verge Rev - 工具软件
description: 介绍如何安装 Clash Verge Rev、导入无忧行订阅并开始连接。
---

# Clash Verge Rev

::: info 欢迎
本教程适用于 Clash Verge Rev 2.2 到 2.6。部分截图来自较早的版本，界面细节可能和你的略有不同，按钮名称以文字说明为准。
:::

Clash Verge Rev是Clash Verge 的延续，一款基于 Tauri 开发的 Mihomo（原ClashMeta）内核的多平台代理客户端，并支持切换 Alpha 版本内核。简洁美观的用户界面，支持自定义主题颜色、代理组/托盘图标以及 CSS Injection。配置文件管理和增强（Merge 和 Script），配置文件语法提示。系统代理和守卫、TUN(虚拟网卡) 模式。可视化节点和规则编辑。WebDav 配置备份和同步。

## <img src="/images/clashvergelogo.png" width="26" height="26" alt="Clash Verge Rev"> 获取 Clash Verge Rev

### Github release
[https://github.com/clash-verge-rev/clash-verge-rev/releases/latest](https://github.com/clash-verge-rev/clash-verge-rev/releases/latest)

打开Github Release页面后，会看到很多安装包，不用紧张，根据你的操作系统下载和安装即可。

#### Windows
Windows 7 用户请先升级至Win10/11

如果你不清楚你的电脑系统架构，请下载 x64 架构文件（目前多数 Windows 电脑使用该架构）。

#### macOS
不支持 macOS 10 操作系统，请升级 macOS 到 11 或更高版本。

Apple 芯片（M 系列）下载 aarch64 的 dmg，Intel 芯片下载 x64 的 dmg。

### 操作界面

<img src="/images/screenshot-20250807-123729.png" alt="桌面版本">

## 添加订阅

在**无忧行 - 控制面板**里点击左侧导航栏**订阅节点**，复制第一行**通用（适配所有客户端）**的订阅地址，它会自动识别你用的客户端并下发对应格式。通用地址导入后没有节点或更新失败时，再复制 **Mihomo** 那一行。

<img src="/images/subscription-universal/subscription-urls-zh.png" alt="订阅节点页的订阅地址列表，第一行是通用（适配所有客户端）">

<div class="tip custom-block" style="padding-top: 8px">

手机上也能取订阅地址：用手机浏览器打开 <https://jego.us> 登录即可复制。

</div>

打开 Clash Verge Rev，在首页主内容区域左上角点击**导入订阅**，软件会跳转到**订阅**页。如果首页没有这个入口，直接点击左侧的**订阅**即可。

<img src="/images/screenshot-20250807-121741.png" alt="导入订阅">

在**订阅**页点击右上角的<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">新建</span>，在弹出的**新建配置**窗口中，**类型默认**就是`Remote`，**名称**填写`Jego`，描述可以不填，**订阅链接**粘贴刚才从无忧行控制面板复制的订阅地址，**更新间隔**改成`1440`分钟，然后点击**保存**。

<img src="/images/screenshot-20250807-121847.png" alt="编辑配置">

点击Jego这个**订阅卡片**右上角的**刷新图标**，将订阅拉取到本地。卡片上的更新时间变成**几秒前**，就说明更新成功。较早的版本还会像下图一样，在右上角弹出绿色提醒**订阅更新成功**；新版没有这个提醒，属于正常情况。

<img src="/images/screenshot-20250807-121933.png" alt="更新订阅">

## 开启代理

然后回到首页：打开**系统代理**以及**虚拟网卡模式**，就开启代理了，节点服务器默认是自动选择，你也可以在**当前节点**卡片进行选择。具体演示如下方视频

<video src="/videos/20250807-122133.mp4" controls></video>

### Clash Verge Rev成功运行时的界面如下：

1. IP信息卡片的IP从中国变为境外
2. 网站测试卡片 能看到Google、Youtube的延时

<img src="/images/screenshot-20250807-130145.png" alt="成功运行中">

## 屏蔽 QUIC（推荐） {#block-quic}

Claude 等 AI 应用和浏览器会优先用 QUIC（UDP 443 端口）连接。当前节点不支持 UDP 时，这部分流量会绕过代理直接连接，对方网站会看到你的真实 IP。添加一条屏蔽 QUIC 的前置规则后，这些应用会改用 TCP 连接，流量继续经过代理。

1. 进入左侧<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">订阅</span>页，在无忧行的订阅卡片上点击右键，选择<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">编辑规则</span>。
2. 在弹出的“编辑规则”窗口中，**规则类型**选 `逻辑与 (AND)`，**规则内容**填 `((NETWORK,UDP),(DST-PORT,443))`，**代理策略**选 `拦截请求 (REJECT)`。较早的版本只显示英文，选 `AND` 和 `REJECT` 即可。
3. 点击<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">添加前置规则</span>，这条规则会出现在列表最上方，再点击<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">保存</span>。

保存后当前订阅会自动重新激活。进入<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">规则</span>页，第一条是类型 `AND`、策略 `REJECT` 的规则，就说明已经生效。这条规则保存在这份订阅里，更新订阅后不用重新设置；以后另外导入新的订阅，需要在新订阅上再添加一次。

这条规则只拦截 UDP 443 端口，语音通话、游戏等其他 UDP 连接不受影响。

::: warning 不要用“扩展覆写配置”添加
网上有些旧教程让你在“全局扩展覆写配置”（Merge）里写 `prepend-rules`。当前版本的 Clash Verge Rev 不会处理这个字段，规则不会生效，请用上面的“编辑规则”添加。
:::

## 给单个网站或应用设置规则（2.6.0 及以上） {#connection-rule}

想让某个网站或应用固定走代理或直连，可以在它的连接记录里直接设置，不用手写规则。

1. 先打开要设置的网站或应用，让它产生连接，再进入左侧<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">连接</span>页，点击对应的那条连接，打开连接详情。
2. 点击<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">设置规则…</span>，在**匹配对象**中选择`域名`（针对网站）或`进程`（针对应用）。选择域名时，还可以选`仅此域名`或`此域名及所有子域名`。
3. 在**代理策略**中选择处理方式：选代理组就是走代理，选`直接连接 (DIRECT)`就是不走代理。
4. 点击<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">添加并应用</span>。如果这条规则之前已经存在，按钮会显示为**保存并应用**。

规则只对新建立的连接生效，设置后请刷新网页或重启应用。它只在**规则**模式下起作用，并且保存在当前订阅里，换用其他订阅需要重新设置。

2.5 及更早的版本没有这个入口，请先升级，或者用上面的“编辑规则”手动添加。

## 选择代理模式

### **规则 / Rule：只代理国外流量**

适用于同时使用国内外服务的用户。

规则模式下，中国大陆的流量走本地直连，不经过代理服务器。

在大陆网站上查询 IP 得到的是本地 IP 地址。

在国外网站上查询 IP 得到的是代理 IP 地址。

分流规则无法做到全面且具有时效性，如果遇到以下情况，请尝试全局代理。

* 无法打开国际网站；
* 加载国际网站缓慢；

### **全局 / Global：代理所有流量**

所有流量均通过代理服务器，适用于需要全局科学上网的场景，不依赖大陆服务的用户。

国外流量正常走代理；大陆流量也会经过代理服务器，能用但速度明显变慢。

### **直连 / Direct：不代理任何流量**

选择此模式会将所有流量不经过代理服务器节点，但经过Mihomo内核转发链接目标服务器，将导致无法翻墙，与不开 VPN 的效果一致。
