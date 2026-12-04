# OpenVPN 分流与排错

**连上 VPN 后，流量走哪儿？** VPN（Virtual Private Network，虚拟专用网络）建立隧道。分流模式只让指定网段走 VPN，全隧道模式则把默认流量也送进隧道。

**能按域名走 VPN 吗？** 可以。主机名路由先解析到 IP，再写进路由表。Split DNS（分流域名解析）让指定域名用内部 DNS。支持域名路由的服务端还能根据域名代理并转发。

**403 和超时怎么分？** HTTP 403 表示网关或服务端已返回拒绝。TCP 连接超时表示未在期限内与目标端口建连。排查顺序是解析域名、看选中的网卡、测目标端口、核对响应。

**VPN 端口和 WSS 端口各管一段。** OpenVPN Connect 的 Adaptive（自适应）按配置选 TCP 或 UDP。WSS（WebSocket Secure，加密的 WebSocket）地址省略端口时，默认走 TCP 443。

**保存密码在编辑页。** 断开连接后，点配置右边的铅笔，勾选 Save password（保存密码），填写 Password（密码），点右上角 Save（保存）。开关能否使用取决于配置和认证策略。
