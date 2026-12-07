<a name="nekobox-tutorial"></a>

# NekoBox Android 旧版使用教程：客户端下载、订阅导入与路由分流设置

[查看 Eoht 原文](https://eoht.net/serve/antiwall/nekobox)

**NekoBox for Android** 是基于 **sing-box** 的 Android 代理客户端。原项目于 **2026 年 11 月 21 日**归档，本文保留供仍在使用旧版的用户查阅。[维护者归档说明](https://matsuridayo.github.io/project-archive/)

<a name="nekobox-get-subscription-url"></a>

## 获取订阅地址

登录机场用户中心，复制 **NekoBox 兼容的节点订阅地址**，再[新建订阅分组](#nekobox-create-subscription-group)导入。旧版 NekoBox 从订阅中读取节点，分流需在客户端单独设置。

✈️ **VPN机场套餐与价格比较** · [比较机场套餐](https://eoht.net/serve/airport/summary#vpn-airport-plan-comparison)

按价格、流量和套餐类型初筛，再进入详情核对线路、解锁与优惠。

<a name="nekobox-download"></a>

## NekoBox 客户端下载

<img src="https://i.eoht.net/logo/nekobox.webp" alt="" width="28"> [**NekoBox for Android**](https://github.com/MatsuriDayo/NekoBoxForAndroid/releases)

查看原项目的历史安装包和版本说明。

**支持协议**：HTTPS、Hysteria、NaïveProxy、Shadowsocks、SOCKS5、SSH、Trojan、TUIC、V2Ray、WireGuard、Xray 等。

| 核对项 | 说明 |
| --- | --- |
| 平台 | 本文仅讲 NekoBox for Android |
| 截图 | Android 旧版界面 |
| 导入格式 | 支持常见节点链接及多种订阅格式 |
| 权限 | 首次连接允许 Android VPN；部分协议还需要单独安装插件 |

[原项目说明](https://github.com/MatsuriDayo/NekoBoxForAndroid/blob/main/README.md)列出需要插件的协议，包括 **Trojan-Go、NaïveProxy 和 Mieru**。Google Play 同名版本自 2024 年 5 月起由第三方控制，本文使用下方原项目 Releases。

<a name="nekobox-subscription-setup"></a>

## NekoBox 添加订阅

<a name="nekobox-create-subscription-group"></a>

### 新建订阅分组

1. 点击左上角菜单 → **分组**
2. 右上角点击 **➕**
3. 分组类型选择 **订阅**
4. 粘贴订阅地址并保存
5. 更新分组拉取节点

分组更新后，返回主页选择节点连接。从 Clash 迁移时，可对照原配置的策略组、DNS 和分流规则，在 NekoBox 中设置对应选项。

<a name="nekobox-add-node-manually"></a>

## 手动添加节点

适用于单节点、自建服务器或测试用途。

<a name="nekobox-node-import-methods"></a>

### 常用导入方式

- **扫码导入**：➕ → 扫描二维码
- **剪贴板导入**：➕ → 从剪贴板导入

常见节点链接前缀：

- VMess：`vmess://`
- VLESS：`vless://`
- Shadowsocks：`ss://`
- Trojan：`trojan://`
- SOCKS5：`socks5://`

> 注意复制完整链接。

<a name="nekobox-supported-protocols"></a>

### 支持手动配置的协议

SOCKS / HTTP / Shadowsocks / VMess / VLESS / Trojan / Trojan-Go /\
Naïve / Hysteria / TUIC / SSH / WireGuard / ShadowTLS

路径：\
**➕ → 手动输入 → 选择协议 → 填写参数 → 保存**

<a name="nekobox-enable-proxy"></a>

## 启用代理服务器

1. 主页选择任意节点
2. 点击底部 **连接**
3. 首次使用需允许 VPN 权限

底部显示“已连接”只说明 VPN 服务已启动。打开目标网站并查看连接/日志，确认请求使用了所选节点；不通时继续检查 DNS、路由和节点协议。

<a name="nekobox-routing-settings"></a>

## 路由与分流设置

路径：左上角菜单 → **路由**

先检查当前规则的匹配条件、顺序和默认出口，不要假定导入订阅后自动得到“中国直连、其他代理”。按需要为域名、IP 或应用指定直连/代理/阻止，再用目标应用验证命中情况。

“屏蔽 QUIC”会阻止相关 UDP 流量，部分应用可能回退到 TCP，但不是通用提速开关；广告与跟踪拦截也可能误伤业务。一次启用一项，异常时撤回并查看日志。

<a name="nekobox-usage-tips"></a>

## 使用建议

- 新手优先使用 **订阅导入**
- 节点异常先检查协议参数、插件是否安装和服务端可达性；不要随意改变服务端未提供的协议
- 高级用户可结合规则实现精细分流

<a name="nekobox-troubleshooting"></a>

## 订阅与连接排查

- **更新后没有节点**：查看分组更新错误，检查订阅格式、账号状态及链接返回的内容。
- **只有某个协议失败**：检查对应插件版本与架构，按原项目的插件说明安装，不从不明镜像替换核心。
- **连接后应用仍直连**：检查分应用代理名单与本地路由。
- **切换网络或锁屏后断线**：检查其他 VPN 冲突与电池后台限制，重连后再用真实请求验证。
