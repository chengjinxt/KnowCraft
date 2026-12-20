# 手机连电脑时，Windows 防火墙要不要加规则

**这次检查时已有一条启用的允许规则，电脑也看到了符合该范围的已建立连接。无需重复添加。** 先查服务有没有在正确地址接收请求，再查入站规则，最后用手机验证应用功能。

[发布文案](Content.md) · [绘图记录](PROMPTS.md) · [竖版视频](shorts.mp4) · [上一组 · 调试转发与局域网直连](../00105_20261220_05_android-adb-cards/README.md)

## 先分清是哪条连接

手机用局域网直连时，手机主动发起请求，电脑是接收方。站在电脑这边，这叫入站连接（Inbound connection）。Windows Firewall（Windows 防火墙）会按当前网络的策略决定是否放行。

如果用数据线做反向转发，调试工具可以把手机请求送到电脑本机的回环地址（Loopback）。拔线并切到局域网直连后，手机要访问电脑的内网地址。只在 `127.0.0.1` 上监听的进程无法直接接收其他机器发到内网地址的连接。这里的 `127.0.0.1` 是通用回环地址，在手机上指手机自身。

## 这次查到了什么

以下为 2026 年 12 月 20 日的脱敏实测。使用 TCP（Transmission Control Protocol，传输控制协议），IP（Internet Protocol，互联网协议）地址、程序路径、规则名和端口值已隐去。

| 检查项 | 当时结果 | 对排查的意义 |
| --- | --- | --- |
| 网卡和网络类型 | 以太网使用 `Public`（公用），该配置防火墙已开启，默认入站为 `Block`（阻止） | “公用”是 Windows 给这条网络分配的配置，不代表服务已经发布到互联网 |
| 有效策略 | 规则为 `Enabled = True`（已启用）、`Inbound`（入站）、`Allow`（允许），状态为 `Enforced`（已执行） | 这条规则限定了服务程序、网卡、公用配置、本地内网地址、单一 TCP 本地端口和一个远程来源地址 |
| 谁在监听 | 同一个端口有两条 `Listen`（监听）记录。独立服务程序监听内网地址，另一个运行时进程只监听回环地址 | 要选择实际接收内网请求的程序。只看端口号会选错进程 |
| 连接情况 | 复查时看到 `Established`（已建立），本地地址、端口、进程与远程地址均与预期相符 | 说明当时存在符合范围的传输连接。仍需在应用中完成一次真实操作，验证服务是否正常响应 |

这份记录仅说明检查时的情况。没有停用规则做对照实验，不能据此认定这条规则是唯一放行原因。设备跨网段时，路由器可能进行网络地址转换（Network Address Translation），多台设备可能共用一个来源地址。**按地址限制无法证明某一部手机的身份。** 来源变化或服务程序移动后，应重新核对，避免直接扩大范围。

## 为什么要单独确认

启动应用只决定它是否运行。新增入站规则（Inbound rule）会改变电脑接受外部请求的范围，规则还可能在应用退出、电脑重启后继续保留。这里将修改防火墙作为单独的授权事项，操作前向设备管理者说明开放给谁、用哪个程序、哪个端口、适用什么网络、何时撤销。Windows 写入本机规则需要相应的管理权限，系统是否弹窗取决于策略与权限。

当网络可达、服务监听正确、默认入站阻止且缺少匹配的允许规则时，才考虑补一条范围明确的例外。普通允许规则无法覆盖冲突的显式阻止规则，受组织管理的设备也可能不接受本地规则。遇到这种情况请交由管理员核对。参见 [Microsoft Learn 的防火墙规则及优先级](https://learn.microsoft.com/zh-cn/windows/security/operating-system-security/network-security/windows-firewall/rules)。

## 只读检查，先确认哪一项不符合

下文用 **9000 作为教学示例端口**，实际值以服务配置为准。PowerShell（命令行终端）里先运行以下查询。若读取进程路径或策略被拒绝，请让有管理权限的人协助查看。

```powershell
$port = 9000
Get-NetConnectionProfile | Select-Object InterfaceAlias, InterfaceIndex, NetworkCategory
Get-NetIPAddress -AddressFamily IPv4 | Select-Object InterfaceAlias, IPAddress
Get-NetFirewallProfile -PolicyStore ActiveStore |
    Select-Object Name, Enabled, DefaultInboundAction, AllowLocalFirewallRules
$connections = Get-NetTCPConnection -LocalPort $port -ErrorAction SilentlyContinue
$connections | Select-Object LocalAddress, LocalPort, State, RemoteAddress, OwningProcess
$connections | Where-Object State -eq 'Listen' | ForEach-Object {
    Get-Process -Id $_.OwningProcess | Select-Object Id, ProcessName, Path
}
```

- 用 `InterfaceAlias`（网卡别名）对应 `NetworkCategory`（网络类型）和地址。IPv4（Internet Protocol version 4，互联网协议第 4 版）是本例使用的地址类型。以实际接收请求的网卡为准。
- `LocalPort` 是服务所在电脑的端口。`RemoteAddress` 是对端地址。用监听行的 `OwningProcess`（所属进程编号）匹配可执行文件 `Path`（完整路径）。若无记录，先核对服务、端口和协议。此查询只覆盖 TCP。
- 电脑上让服务运行，同时让手机发起连接，再查一次 `Get-NetTCPConnection -LocalPort $port`。短连接可能在查询前已结束。遇到超时，不能仅靠一条空结果判定防火墙在拦截。

参考 [Get-NetConnectionProfile](https://learn.microsoft.com/en-us/powershell/module/netconnection/get-netconnectionprofile?view=windowsserver2025-ps) 和 [Get-NetTCPConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection?view=windowsserver2025-ps)。

### 查已有规则及真正的限制条件

运行 `wf.msc` 打开“高级安全 Windows 防火墙”，从“入站规则”找到目标条目。也可在以下查询中用其完整显示名称替换占位符。若重名，逐条核对 `Name`（内部名称）。

```powershell
$rule = Get-NetFirewallRule -PolicyStore ActiveStore -DisplayName '<规则显示名称>'
$rule | Select-Object Name, Enabled, Direction, Action, Profile, EnforcementStatus
$rule | Get-NetFirewallApplicationFilter | Select-Object Program
$rule | Get-NetFirewallPortFilter | Select-Object Protocol, LocalPort, RemotePort
$rule | Get-NetFirewallAddressFilter | Select-Object LocalAddress, RemoteAddress
$rule | Get-NetFirewallInterfaceFilter | Select-Object InterfaceAlias
```

`ActiveStore` 表示当前有效策略集合。规则本身保存方向、动作、网络配置等属性，程序、端口、地址和网卡限制要看相关筛选器。名称不同的规则也可能覆盖同一连接，不能仅凭某个名称搜不到就判断没有例外。参考 [Get-NetFirewallRule](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallrule?view=windowsserver2025-ps)。

## 确实缺规则且已获授权时，任选一种方式添加

### 方法一 · 图形界面

1. 以管理员权限打开 `wf.msc`，进入“入站规则 → 新建规则 → 自定义”。
2. 在“程序”页选择“此程序路径”，定位到内网监听进程对应的可执行文件。若多个应用共用同一运行时，更要同时限制端口和地址。
3. 在“协议和端口”页选择实际协议，本例选 TCP。本地端口选“特定端口”，填服务端口。手机发起连接时通常会临时选一个源端口，远程端口一般保留“所有端口”。
4. 在“作用域”分别限制本地和远程地址。本地填电脑接收连接的内网地址，远程填电脑实际看到并核实过的来源地址。若只能看到共享网关且需要区分手机，应在应用中增加身份验证。
5. 在“操作”页选“允许连接”。在“配置文件”页只勾匹配且经批准的网络类型，例如 `Private`（专用）或 `Public`（公用）。本次实测使用公用配置，其他电脑应独立判断。不要为排障勾选全部类型或关闭防火墙。
6. 填入便于识别的名称和用途后保存。向导能限制程序、端口和地址。若需精确绑定某个网卡别名，使用下面的 PowerShell 方法。核对规则后再用手机测试。

参见 [Microsoft Learn 的防火墙管理控制台和自定义入站规则](https://learn.microsoft.com/zh-cn/windows/security/operating-system-security/network-security/windows-firewall/configure)。

### 方法二 · 用 PowerShell 预览后再决定

下方是独立示例。先把尖括号及其中的说明换成核实过的值，端口换成实际值。示例假定已确认使用专用网络。若当前并非专用网络，先核对环境和授权范围。检查并替换示例规则名，确保没有重复规则。

```powershell
$params = @{
    Name           = 'Example-Phone-Service-9000'
    DisplayName    = '示例 手机访问本地服务 9000'
    Direction      = 'Inbound'
    Action         = 'Allow'
    Enabled        = 'True'
    Profile        = 'Private'
    InterfaceAlias = '<接收连接的网卡别名>'
    Program        = '<服务程序完整路径>'
    Protocol       = 'TCP'
    LocalPort      = 9000
    LocalAddress   = '<电脑内网地址>'
    RemoteAddress  = '<已确认的来源地址>'
}
New-NetFirewallRule @params -WhatIf
```

`@params` 把上表参数一次传给命令。`-WhatIf` 仅预览计划执行的操作，不会新增规则，也不能代替地址和程序核验。核实参数并得到授权后，在同一管理员终端中单独运行 `New-NetFirewallRule @params -Confirm`，按提示确认一次。不要同时使用界面和命令重复创建。详见 [New-NetFirewallRule 参数](https://learn.microsoft.com/en-us/powershell/module/netsecurity/new-netfirewallrule?view=windowsserver2025-ps)。

## 验证与撤销

- **验证。** 在手机应用中填入电脑内网地址和实际端口，发起连接。对照电脑端的监听进程和新出现的连接，再完成一次应用操作。电脑自己连自己成功，仍不足以验证手机到电脑的路径。
- **仍然超时。** 复核手机地址输入、服务监听地址、网络互通、访客网络隔离、地址转换和规则作用域。已有 `Established` 但应用无响应时，继续检查应用协议、版本及服务日志。
- **用完收回。** 在“入站规则”里核对名称和属性后，右键禁用这条临时规则。也可按内部名称预览以下操作。确认无依赖且有授权后，选择对应的一行将 `-WhatIf` 换为 `-Confirm`。先禁用可保留原配置，确定不再使用后再考虑删除。

```powershell
$name = '<已核实的临时规则内部名称>'
Disable-NetFirewallRule -Name $name -WhatIf
Remove-NetFirewallRule -Name $name -WhatIf
```

参考 [Disable-NetFirewallRule（禁用规则）](https://learn.microsoft.com/en-us/powershell/module/netsecurity/disable-netfirewallrule?view=windowsserver2025-ps)和 [Remove-NetFirewallRule（删除规则）](https://learn.microsoft.com/en-us/powershell/module/netsecurity/remove-netfirewallrule?view=windowsserver2025-ps)。

## 成品与复核

- [01-check-inbound.png](01-check-inbound.png) 从手机发起连接讲到电脑监听地址。
- [02-current-state.png](02-current-state.png) 展示实测的规则启用、端口监听和连接建立三个结果。
- [03-confirm-scope.png](03-confirm-scope.png) 说明需要提前确认的开放范围。
- [04-add-rule.png](04-add-rule.png) 展示自定义规则入口与关键设置。

已只读核对网卡配置、活动策略、程序路径、端口、地址和连接状态，未新增、停用或删除防火墙规则。示例命令做了语法与参数核对，未执行写入操作。来源是否由多个终端共享、网络是否可信以及应用是否完整可用，仍需结合现场条件判断。

各图均由内置 `image_gen` 生成，尺寸 1086 × 1448，宽高比 3:4。项目生成器按文件名顺序制作 [shorts.mp4](shorts.mp4)，每张 4 秒，共 16 秒。用 `ffprobe` 核实只有一条 H.264 High 视频流，1080 × 1920，每秒 30 帧，共 480 帧，像素格式 `yuv420p`，色彩空间、原色和传递特性均为 `bt709`，范围为 `tv`（有限范围），无音轨。逐段抽查中间帧，卡片正文与底栏均完整。

在仓库根目录使用下列命令重建和复查。`--overwrite` 会替换该目录原有视频，`-v error` 只报告错误，`-show_streams` 和 `-show_format` 分别查看媒体流及容器信息。

```powershell
.\card-video-generator\dist\knowcraft-video.exe assets/00106_20261220_06_windows-firewall-inbound-cards --overwrite
ffprobe -v error -show_streams -show_format assets/00106_20261220_06_windows-firewall-inbound-cards/shorts.mp4
```
