# BinTier For Android

把手机接进你自己的虚拟内网。和家里的电脑、公司的服务器处在同一网段，不需要公网 IP，也不经过第三方服务商中转。

桌面端：[BinTier](https://github.com/houdun-binge/bintier)。两端共用同一套网络配置与 `bin://` 邀请链接，可以互相导入。

<img src="https://gitee.com/Ru_Liu/BinTier-For-Android/raw/master/docs/screenshots/android-home.png" width="240" alt="首页">

## 从这里开始

| 页面 | 内容 |
| --- | --- |
| [快速开始](快速开始) | 从零连上第一张网：导入、扫码、授权、连接 |
| [功能说明](功能说明) | 五个标签页各自能做什么，截图对照 |
| [构建与发布](构建与发布) | 本地出包、CI、签名与后续更新计划 |
| [常见问题](常见问题) | 连不上、扫码失败、后台掉线、权限被拦 |
| [设计与体验](设计与体验) | 视觉规范、状态表达、交互反馈的取舍 |
| [隐私与安全](隐私与安全) | 数据存哪、用了哪些权限、会连哪些地址 |

## 一分钟了解

**一个开关，不是一堆参数。** 打开就是一个大按钮和当前网络，连上之后首页只多两行：速率和在线设备数。

**只接管该接管的那一段。** 只把内网地址交给 TUN，其它流量照旧走运营商；想更省心可以用「分应用代理」。

**看得见发生了什么。** 设备与中继分开列，延迟、丢包、隧道类型一眼可见；流量曲线和内核事件实时刷新。

**没有账号，没有遥测。** 配置和密钥用 Android Keystore 加密留在本机，密钥不出安全芯片。

## 下载

| 渠道 | 地址 |
| --- | --- |
| GitHub | https://github.com/houdun-binge/BinTier-For-Android/releases |
| Gitee | https://gitee.com/Ru_Liu/BinTier-For-Android/releases |

当前版本 v1.0.0。设置页的「检查更新」会同时查这两个源，取版本更高的那条并直接下载安装。

- **组网方式**：EasyTier 内核跑在 App 进程内，TUN 设备由系统 `VpnService` 交出，不需要 root
- **流量范围**：默认只接管组网网段（例如 `10.126.126.x`），其它上网流量照旧走运营商
- **隐私**：没有账号、没有遥测；网络配置与密钥用 Android Keystore 加密存在本机
- **权限**：首次连接会弹系统 VPN 授权；分应用代理需要读取已安装应用列表；扫码需要相机

## 适用场景

- 在外面访问家里的 NAS、路由器、开发机
- 团队几台机器组一个内网，互相 SSH / RDP / 访问共享目录
- 临时把手机加入公司内网排查问题

不适合的场景：需要全局代理、需要多人账号体系与网络级 ACL；这些不在当前范围内。
## 许可

本项目以 [Apache-2.0](https://github.com/houdun-binge/BinTier-For-Android/blob/master/LICENSE) 发布，含显式专利授权条款。

分发包里捆绑的 EasyTier 内核、ZXing、AndroidX / Compose 等组件遵循各自上游许可证，见 [THIRD-PARTY-NOTICES](https://github.com/houdun-binge/BinTier-For-Android/blob/master/THIRD-PARTY-NOTICES.md)。