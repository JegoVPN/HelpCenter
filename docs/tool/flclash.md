---
jegoSupport: supported
tool: flclash
clientKind: null
minimumOs: []
architectures: []
subscriptionFormats: []
lifecycle: current
recommendation: recommended
securityStatus: needs-review
supportedVersions: []
replacements: []
officialSources: [https://github.com/chen08209/FlClash]
translationKey: tool-flclash
contentType: tool-guide
product: subscription-service
productArea: tools
uiSurface: null
locale: zh-Hans
status: current
owner: docs
reviewStatus: needs-review
lastVerified: 2026-07-10
platforms: [windows, macos, linux, android]
tools: [flclash]
appliesTo: []
sources: [https://github.com/chen08209/FlClash]
title: FlClash - 工具软件
description: 基于Mihomo（原ClashMeta）的多平台代理客户端，简单易用，开源无广告。
---

# FlClash

基于Mihomo（原ClashMeta）的多平台代理客户端，简单易用，开源无广告。

::: info 适用版本
本教程按 FlClash 0.9.7 编写，旧版操作不同的地方已在步骤里注明。部分截图来自较早的版本，按钮名称和位置以文字说明为准。
:::

FlClash 是基于 Mihomo（原 Clash Meta）的开源客户端，官方提供 Windows、macOS、Linux 和 Android 版本。

## <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2Fu2sHeQjHJurcgVhJB1zO_2Ficon_2.png" width="26" height="26" alt="FlClash图标"> 获取 FlClash

1. Github release: [https://github.com/chen08209/FlClash/releases](https://github.com/chen08209/FlClash/releases)

打开Github Release页面后，会看到很多安装包，不用紧张，根据你的操作系统下载和安装即可。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FmV6rxFWJRr8WsZsZFpbr_2Fimage_3.png" width="260">

**下载说明：**

* 先展开对应 Release 的 Assets，并查看发布说明；
* 根据操作系统和 CPU 架构选择明确匹配的包；
* 不要机械下载“第一个”文件，也不要从非官方镜像取得安装包；
* 架构或包格式不确定时，先查项目说明再安装。


### 操作界面

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FW2zBR48roOx17y7sNV6x_2Fmobile_1.gif" alt="移动版本" width="300"> <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FOgxjjepQyUiBKRRpzqkt_2Fdesktop_2.gif" alt="桌面版本">

## 添加订阅

在**无忧行 - 控制面板**里点击左侧导航栏**订阅节点**，复制第一行**通用（适配所有客户端）**的订阅地址，它会自动识别你用的客户端并下发对应格式。通用地址导入后没有节点或更新失败时，再复制 **Mihomo** 那一行。

<img src="/images/subscription-universal/subscription-urls-zh.png" alt="订阅节点页的订阅地址列表，第一行是通用（适配所有客户端）">

<div class="tip custom-block" style="padding-top: 8px">

手机上也能取订阅地址：用手机浏览器打开 <https://jego.us> 登录即可复制。

</div>

打开 FlClash，进入 **配置** 页，点击 **添加配置**（+ 图标），选择 **链接**（0.8.99 及更早的版本叫 **URL**）。下图是旧版界面，新版的按钮位置和名称会有差别。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FA1tnxVXgicb51EQ4sbmy_2Fimage_3.png" alt="新配置+"> <img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FUCyxhXIZubhodcSGWnUg_2Fimage_1.png" alt="URL">

复制刚才的URL到对话框里，然后点击提交。导入成功后，你会在配置页面看到已导入的代理配置。

点击配置文件右上角 **三个点 -> 编辑** 除了名称，其他不要动。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FZ1SIaan4pDUJBVK1Eag5_2Fimage_2.png" alt="编辑配置">

点击配置文件右上角 **三个点 -> 同步** 就是更新订阅文件的意思。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FSUZB0uhm5ulHogGxgLEG_2Fimage_3.png" alt="更新配置">

### 屏蔽 QUIC（推荐）

浏览器和 Claude 等 AI 应用会优先用 QUIC（UDP 443 端口）连接。当前节点不支持 UDP 时，这部分流量会绕过代理直接连接，暴露真实 IP。添加一条屏蔽 QUIC 的附加规则，这些应用会改用 TCP 连接，继续经过代理。

先在<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">工具</span> → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">关于</span>里查看 FlClash 的版本号，再按对应的版本操作：

* **0.9.7 及以上**：进入<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">配置</span>页，点击右上角的<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">配置资源</span>图标（电脑上把鼠标停在图标上会显示名称），再进入<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">附加规则</span>。点击右上角的<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">快捷操作</span>图标，勾选<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">屏蔽 QUIC</span>，再点击右上角的 ✓ 确认。
* **0.9.0 到 0.9.6**：依次进入<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">工具</span> → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">进阶配置</span> → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">附加规则</span>。点击右上角的<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">快捷操作</span>图标（0.9.0 是闪电图标，0.9.1 起换成了卡片样式的图标），勾选<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">屏蔽 QUIC</span>，再点击右上角的 ✓ 确认。
* **更早的版本**：依次进入<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">工具</span> → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">进阶配置</span> → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">附加规则</span>。点击<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">添加</span>，**规则名称**选 `AND`，**内容**填 `((NETWORK,UDP),(DST-PORT,443))`，**规则目标**选 `REJECT`，点击<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">确定</span>。

这条规则只拦截 UDP 443 端口，语音通话、游戏等其他 UDP 连接不受影响。附加规则对所有订阅配置生效，更新订阅后不用重新设置。

### 添加附加规则（可选）

如果需要自定义某些域名的代理行为，可以在同一页面添加规则：

1. 进入<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">附加规则</span>页：
   * **0.9.7 及以上**：<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">配置</span> → 右上角的<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">配置资源</span>图标 → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">附加规则</span>
   * **0.9.6 及以下**：<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">工具</span> → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">进阶配置</span> → <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">附加规则</span>
2. 点击 <span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">添加</span>
3. 填写规则：
   * **代理类型**（0.9.0 及以下叫**规则名称**）：点击后选择，如 `DOMAIN-SUFFIX`（域名后缀匹配）
   * **内容**：点击后填写，如 `example.com`（主域名或者二级三级域名）
   * **分流策略**（0.9.0 及以下叫**规则目标**）：点击后选择，如 `DIRECT`（直连）、`REJECT`（拒绝）
4. 点击右上角的 ✓ 保存（0.9.0 及以下点击<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">确定</span>）

::: tip 使用场景
附加规则适用于需要特定域名走指定节点的场景，如 AI 开发工具、特定网站加速等。详见 [Vibe Coding 配置指南](/guide/vibe-coding)。
:::

## 开启代理

然后回到仪表盘：**出站模式选规则**，**虚拟网卡打开**，然后点击**启动键**（▶）。0.9.1 及以上的启动键在最上方状态卡片的右侧，0.9.0 及以下在右下角。下图是旧版界面。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FMsBeIDztWugUwwvG8IFR_2Fimage_1.png" alt="开启代理">

### FlClash成功运行时的界面如下：

1. 网络检测的IP从中国变为境外
2. 开启按钮变成运行时长的统计

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FEwI9BEZZXjF4t3HaMnab_2Fimage_2.png" alt="成功运行中">

## 节点选择

::: info 代理界面BUG - 重启大法好
<img src="/images/FlClash-Config.png" alt="代理选择">
如遇到代理界面只显示配置文件（不显示节点服务器），这是第一次添加配置时FlClash的界面BUG，重启FlClash就好了。
:::

点击代理：根据自己实际情况来选择。

注：延时低的不代表速度快，延时高的不代表速度慢，自己感受着来。

<img src="/images/image_spaces_2FtaiByLw8cj0IZKJTlaiM_2Fuploads_2FliJ718yvcBlnxgOf1dw6_2Fimage_3.png" alt="节点选择">

## 选择出站模式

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

## FlClash手机版本使用教程

以下步骤适用于安卓手机，按 0.9.7 的界面写，旧版不同的地方在括号里注明。

1. **安装**：在手机上打开 [FlClash 下载页](https://github.com/chen08209/FlClash/releases)，展开最新版本的 Assets，下载文件名以 `android-arm64.apk` 结尾的安装包并安装。较老的 32 位手机选 `android-armv7.apk`。首次打开时，阅读免责声明后点击<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">同意</span>。
2. **复制订阅地址**：用手机浏览器打开 <https://jego.us> 登录，在**订阅节点**里复制**通用（适配所有客户端）**那一行。
3. **导入订阅**：回到 FlClash，点击底部的<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">配置</span>，再点击页面中间的<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">添加配置</span>（已经有配置时，点击 **+** 图标），选择<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">链接</span>（0.8.99 及更早的版本叫 **URL**）。粘贴订阅地址，点击右上角的 ✓（0.9.0 及以下点击<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">提交</span>）。列表里出现新的配置，就是导入成功了。
4. **启动**：点击底部的<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">仪表盘</span>，出站模式选<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">规则</span>，再点击状态卡片右侧的启动键 ▶（0.9.0 及以下在右下角）。第一次启动时，手机会询问是否允许建立 VPN 连接，点击允许或确定。
5. **换节点**：点击底部的<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">代理</span>，点开 **❇️Manual Select**，选择一个节点。

连接后打不开网站时，先换一个节点；仍然不行，就在<span style="background-color:green; color:white; padding:2px 6px; border-radius:3px;">配置</span>页点击该配置的**三个点 -> 同步**，更新订阅后再试。

也可以看视频演示，从 2 分 04 秒开始。视频是旧版界面，按钮位置与新版不同时，以上面的步骤为准。

<YouTube videoId="HtZWdMHui6I" title="FlClash 使用教程视频" />
