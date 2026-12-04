# OpenVPN 分流、域名与连通性排查

记录日期为 2026-12-04。这组卡片用公开占位符整理 OpenVPN Connect 在 Windows 上的选路、端口诊断和密码保存。面向能使用 Windows、希望判断 VPN 实际路径的读者。

| 卡片 | 内容 |
| --- | --- |
| [01 分流与全隧道](01-split-tunnel.png) | 已连接的 VPN 如何与本地默认路由共存 |
| [02 路由与域名](02-domain-routing.png) | 主机名路由、分流 DNS 和域名路由的关系 |
| [03 403 和超时](03-403-or-timeout.png) | 从域名解析逐步查到协议响应 |
| [04 VPN 与 WSS 端口](04-vpn-and-wss-ports.png) | 区分隧道传输和业务目标端口 |
| [05 保存 VPN 密码](05-save-vpn-password.png) | 在 OpenVPN Connect 的 Edit Profile 页面持久保存普通密码 |

## 1. VPN 连接后，Windows 怎么选路

VPN（Virtual Private Network，虚拟专用网络）客户端先和 VPN 网关建立隧道，再按连接配置接收网段路由、隧道地址、网关、DNS（Domain Name System，域名系统）服务器及后缀等设置。服务器还可以下发 IPv6 路由、默认路由和保活相关参数。客户端只应用受支持且允许接受的选项，断开时清理连接创建的路由。[OpenVPN 2.6 手册](https://openvpn.net/community-docs/community-articles/openvpn-2-6-manual/)

应用访问域名时，先得到目标 IP（Internet Protocol，网际协议）地址，随后由系统查路由。Split tunnel（分流）通常只把指定网段送入隧道，其他目标继续使用本地路由。Full tunnel（全隧道）会为默认流量配置 VPN 路径，具体覆盖范围取决于 IPv4、IPv6 和客户端设置。

## 2. 按域名配置的三种方式

- **主机名路由。** OpenVPN 2.6 的 `route` 支持可解析的主机名。`allow-pull-fqdn` 允许客户端接收包含主机名的下发路由。最终装进系统的是 IP 路由。需核对实际客户端支持情况，域名地址变化后应重新检查解析和路由。[OpenVPN 客户端选项与 route](https://openvpn.net/community-docs/community-articles/openvpn-2-6-manual/)
- **Split DNS（分流域名解析）。** 对指定域名或后缀使用内部 DNS。若得到的地址落在 VPN 路由覆盖范围内，访问流量就会进入隧道。内部 DNS 也可能返回公网 IP。[OpenVPN Access Server DNS 指南](https://openvpn.net/as-docs/v3/dns/)
- **Domain routing（域名路由）。** OpenVPN Access Server 3.1 起，启用 DNS 代理后可以为指定域名应用访问规则。代理返回 VPN 可达的内部地址，客户端流量进入隧道后，服务端再映射并转发到真实目标。[Access Server 域名路由教程](https://openvpn.net/as-docs/v3/tutorials/tutorial--domain-routing-in-access-server/)

即使 Windows 选中了 VPN 网卡，通不通还取决于 VPN 网关到目标的转发、回程和服务侧访问规则。局部验证只测所需目标，使用组织认可的路由或测试入口。

## 3. Windows 上的只读检查顺序

将 `service.example` 改为获准测试的域名，过滤 IPv4（Internet Protocol version 4，第四版网际协议）记录。若域名有多个地址，分别确认应用实际使用的地址。以下命令只查询路由和连接状态。

```powershell
$targetHost = 'service.example'
$records = Resolve-DnsName -Name $targetHost -Type A -DnsOnly |
    Where-Object { $_.Type -eq 'A' }

foreach ($record in $records) {
    $destination = $record.IPAddress
    Find-NetRoute -RemoteIPAddress $destination |
        Where-Object { $_.DestinationPrefix } |
        Select-Object DestinationPrefix, InterfaceAlias, NextHop

    Test-NetConnection -ComputerName $destination -Port 443 |
        Select-Object RemoteAddress, RemotePort, InterfaceAlias, TcpTestSucceeded
}
```

`Find-NetRoute` 查看 Windows 对指定地址的选路结果。`Test-NetConnection` 中的 `TcpTestSucceeded` 表示能否完成 TCP（Transmission Control Protocol，传输控制协议）连接，后续仍应核对应用请求与响应。[Microsoft Find-NetRoute 文档](https://learn.microsoft.com/powershell/module/nettcpip/find-netroute) · [Microsoft Test-NetConnection 文档](https://learn.microsoft.com/powershell/module/nettcpip/test-netconnection)

| 现象 | 能确认什么 | 继续核对 |
| --- | --- | --- |
| HTTP 403 | HTTP（Hypertext Transfer Protocol，超文本传输协议）请求到达了能返回拒绝的网关或服务 | 查实际响应来源和同时间段的网关日志，确认访问策略或鉴权原因 |
| TCP 连接超时 | 在等待期限内未与目标端口建立 TCP 连接 | 查网卡选路、目标端口、VPN 转发、回程和防火墙 |
| 网页入口有响应，业务握手失败 | 网页和业务路径可能有不同的准入条件 | 分别测试业务接口和 WebSocket 握手。HTTP/1.1 升级成功使用 `101 Switching Protocols` |

HTTP 403 的含义见 [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html#name-403-forbidden)。WebSocket 握手见 [RFC 6455](https://www.rfc-editor.org/rfc/rfc6455.html#section-4)。

## 4. VPN 隧道端口与 WSS 端口

OpenVPN Connect 的 VPN Protocol（VPN 传输协议）控制客户端到 VPN 网关使用 TCP 或 UDP（User Datagram Protocol，用户数据报协议）。Adaptive（自适应）依据连接配置中的 `remote` 项选择协议，网关端口也由配置决定。应用访问的 WSS（WebSocket Secure，加密的 WebSocket）服务有自己的目标端口。比如 `wss://service.example/chat` 省略端口时默认使用 TCP 443。应用流量命中 VPN 路由时，这条业务连接会经 VPN 隧道转发。[OpenVPN Connect Windows 设置](https://openvpn.net/connect-docs/app-settings-windows/) · [RFC 6455 第 3 节](https://www.rfc-editor.org/rfc/rfc6455.html#section-3)

## 5. 在 Windows 客户端保存普通密码

1. 退出 Enter password（输入密码）弹窗，确保要编辑的连接配置处于断开状态。
2. 在 Profiles（配置列表）中点配置右侧的铅笔，进入 Edit Profile（编辑配置）。
3. 勾选 Save password（保存密码），在出现的 Password（密码）字段输入密码。
4. 点右上角 Save（保存），然后重新连接。

这个入口已用 OpenVPN Connect 3.4.4 的配置编辑页核对。配置中的 `setenv ALLOW_PASSWORD_SAVE 0` 可关闭保存选项。MFA（Multi-Factor Authentication，多因素认证）的一次性验证码仍须按策略输入。不同版本、认证方式或组织配置可能改变页面和可用选项。[OpenVPN 配置编辑说明](https://openvpn.net/connect-docs/edit-a-profile/) · [Windows 保存密码说明](https://openvpn.net/connect-docs/windows-security-faq/) · [OpenVPN 多因素认证说明](https://openvpn.net/connect-docs/mfa/)

## 成品与检查

- 五张原创卡片用 Pillow 本地确定性排版，尺寸为 1200 × 1600。逐张检查了中文和英文术语、流程箭头、版本条件、端口及密码保存入口。发布文案见 [Content.md](Content.md)。
- [Shorts 视频](shorts.mp4) 按卡片顺序播放，每张 4 秒。输出为 1080 × 1920、30 fps、H.264、yuv420p、BT.709、TV 色彩范围的 20 秒无声视频。
- VPN 服务端版本、DNS 策略和具体端口须按部署核实。本文的命令和示例域名用于说明检查流程。
