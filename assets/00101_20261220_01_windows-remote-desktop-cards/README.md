# 能 ping 通，为什么远程桌面还会报错？

这次的关键在**被登录的电脑**。它装的是 Windows 11 家庭中文版，可以发起远程桌面（Remote Desktop）连接，却不能充当 Windows 自带的远程桌面主机。勾选远程协助、修改密码或单独放行端口都不能给家庭版增加这项能力。[微软列出了可以接收登录的 Windows 版本](https://learn.microsoft.com/zh-cn/windows-server/remote/remote-desktop-services/remotepc/remote-desktop-allow-access)。

## 01 · 先确认连的是哪台电脑

这次先后测试了两个地址。第一次收到的是中间网络设备返回的“不可达”，更正目标地址后，才收到了被控电脑的回显。两次测试的目标不同，前一次的路由结论不能套用到后一次。

| 在正确地址上看到的现象 | 能确定什么 | 还不能确定什么 |
| --- | --- | --- |
| `ping` 收到目标回复 | 测试时目标能返回回显 | 远程桌面是否可用 |
| 远程桌面客户端报 `0x204`，同次日志记录连接超时 | 本次连接在验证账户前就失败了 | 哪台设备或哪项设置导致失败 |
| 发起端连不上默认端口 `3389` | 这次端口连接没有建立 | 服务未监听、端口已改，还是网络拦截 |
| 被控端查不到 `3389`，并确认是家庭中文版 | 该版本不支持作为自带远程桌面的主机 | 其他设备出现同样错误时的原因 |

微软将 [`516`（十六进制 `0x204`）](https://learn.microsoft.com/en-us/windows/win32/termserv/imstscaxevents-ondisconnected) 列为建立套接字连接失败。套接字是程序用来建立网络连接的端点。这是连接失败的线索，单凭错误码无法判断系统版本。

## 02 · 在被控电脑上查版本

发起连接的叫客户端（Client），接收登录的叫主机（Host）。两台电脑可以用不同版本的 Windows。要看的是主机能否接收远程桌面协议（Remote Desktop Protocol，RDP）连接。

在被控电脑按 `Win + R`（Windows 徽标键和 R 键），输入 `winver` 并回车。看弹窗里的版本名称。也可以打开「设置 → 系统 → 关于」，在「Windows 规格」里查看。只看“Windows 11”或系统内部版本号还不够。

| 被控电脑的版本 | 能否接收系统自带的远程桌面登录 |
| --- | --- |
| Home（家庭版，含家庭中文版） | 不支持。直接看第 06 节选择方案 |
| Pro（专业版）、Enterprise（企业版）、Education（教育版） | 支持。仍需启用功能，允许相应账户登录并确保网络可达 |

在支持的版本上，用管理员权限打开「设置 → 系统 → 远程桌面」，打开开关并确认。建议只在受信任的网络上使用，保留网络级别身份验证（Network Level Authentication），为获准登录的账户设置独立的强密码。[微软的启用步骤和权限说明](https://learn.microsoft.com/zh-cn/windows-server/remote/remote-desktop-services/remotepc/remote-desktop-allow-access)

### 为何在命令提示符里直接输入设置地址会报错？

`ms-settings:remotedesktop` 是[远程桌面设置页的地址](https://learn.microsoft.com/en-us/windows/apps/develop/launch/launch-settings#system)。在 `Win + R` 打开的「运行」窗口里可以直接粘贴。若已经打开命令提示符（Command Prompt），请用下面的完整写法。

```bat
start "" ms-settings:remotedesktop
```

[`start` 用来启动指定的程序或打开目标](https://learn.microsoft.com/zh-cn/windows-server/administration/windows-commands/start)。这里的 `""` 给窗口标题留空。打开页面后仍要检查开关，家庭版的功能限制也仍然适用。

## 03 · 认清两个开关

- **远程协助（Remote Assistance）** 适合请人一起看当前桌面。常见做法是发出邀请，允许受信任的人协助操作。系统属性里“允许远程协助连接这台计算机”和协助设置里的“允许此计算机被远程控制”都属于这一功能。[微软的远程协助邀请说明](https://support.microsoft.com/zh-cn/windows/apps/solve-pc-problems-remotely-with-remote-assistance)
- **远程桌面（Remote Desktop）** 适合使用获准的账户远程登录。发起端可按 `Win + R`，输入 [`mstsc`](https://learn.microsoft.com/zh-cn/windows-server/administration/windows-commands/mstsc) 打开「远程桌面连接」。被控端要有主机功能并已开启。看见远程协助的勾选框，无法据此判断远程桌面已开启。

## 04 · 从发起端测试默认端口

如果已确认被控电脑是家庭版，就可以先选方案。下面两项检查用于理解这次的现象，也适合继续排查支持接收登录的 Windows 电脑。

先让对方在「设置 → 系统 → 关于」里确认设备名称。在发起连接的电脑打开 PowerShell（命令行工具），把下方两处 `电脑名` 换成同一台被控电脑的实际名称。如果电脑名无法解析，也可换成已核实的地址。

```powershell
ping 电脑名
Test-NetConnection 电脑名 -Port 3389
```

- [`ping` 发送回显请求](https://learn.microsoft.com/zh-cn/windows-server/administration/windows-commands/ping)，使用互联网控制消息协议（Internet Control Message Protocol，ICMP）。留意回复来自谁。“目标不可达”可能是沿途设备发来的报错。收到了目标的正常回显，也没有测到远程桌面端口。反过来，设备也可能不回应回显而允许远程桌面连接。
- [`Test-NetConnection` 检查网络连接](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection?view=windowsserver2025-ps)。命令后的电脑名对应 `-ComputerName`（目标电脑），`-Port 3389` 表示尝试通过传输控制协议（Transmission Control Protocol，TCP）连接默认端口 `3389`。如果主机改过端口，请使用实际值。
- `TcpTestSucceeded` 是这次端口测试的结果。`False`（失败）说明连接没有建立。`True`（成功）只表明该端口有回应，仍要确认提供服务的程序和账户权限。本例返回 `False`，客户端同时记录了连接超时。

## 05 · 在被控端检查监听

“监听”就是有程序在本机的某个端口等待连接。请在**被控电脑**的命令提示符中执行下列命令。在自己电脑上执行只能看到自己这边的状态。

```bat
netstat -ano | findstr :3389
```

[`netstat` 显示网络连接和监听端口](https://learn.microsoft.com/zh-cn/windows-server/administration/windows-commands/netstat)。`-a` 包含监听项，`-n` 用数字显示地址和端口，`-o` 显示所属进程的编号。`|` 把输出交给 [`findstr`（文本查找命令）](https://learn.microsoft.com/zh-cn/windows-server/administration/windows-commands/findstr)，只保留含 `:3389` 的行。

| 命令执行成功后的结果 | 下一步 |
| --- | --- |
| 没有输出 | 当时没有查到该端口。先看被控端版本、开关、实际端口和远程桌面服务（Remote Desktop Services，服务名 `TermService`）的状态 |
| 有匹配行 | 对照 `TCP` 行的**本地地址**列，端口必须正好是 `3389`，状态应为 `LISTENING`（正在监听）。远端端口或以相同数字开头的其他端口也可能被筛出来 |
| 本地端口正在监听，发起端仍测不通 | 确认监听进程属于远程桌面服务，检查监听地址、网络路径和被控端防火墙的入站规则是否适用于当前网络和来源 |
| 端口已通，登录时出现凭据或权限提示 | 再查登录账户、密码、远程桌面用户组和组织策略 |

如需核对实际端口，可在被控端的 PowerShell 只读查询注册表。第一行读取端口号，第二行查看服务状态。

```powershell
Get-ItemPropertyValue -LiteralPath 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' -Name PortNumber
Get-Service -Name TermService
```

`HKLM:` 指向本机注册表配置单元（`HKEY_LOCAL_MACHINE`）。`-LiteralPath` 按完整原路径查找，`-Name` 指定值名或服务名。若端口已更改，客户端「计算机」一栏按 `电脑名:端口号` 填写，端口测试和文本筛选也要相应更改。服务显示 `Running`（运行中）本身不能证明远程桌面可以接收登录。无需为此关闭整台电脑的防火墙。[微软的监听、端口和防火墙排查说明](https://learn.microsoft.com/zh-cn/troubleshoot/windows-server/remote/remote-desktop-cannot-connect-remote-computer)

## 06 · 家庭版按用途选方案

- **有人在场，临时请人帮忙。** 双方按 `Ctrl + Win + Q` 打开[快速助手（Quick Assist）](https://support.microsoft.com/zh-cn/windows/apps/solve-pc-problems-remotely-using-quick-assist)。帮助者选择「帮助某人」，把一次性代码交给被帮助的人。对方核实身份后输入代码并允许共享。需要操作时，帮助者再请求控制，对方另行同意。结束后断开。只接受可信任的请求，勿在共享时展示敏感内容。
- **需要通过 Windows 自带远程桌面直接登录。** 可为被控电脑取得有效的专业版授权。在「设置 → 系统 → 激活」中核实当前激活状态，按[微软的家庭版升级指引](https://support.microsoft.com/zh-cn/windows/deployment/install-upgrade/upgrade-windows-home-to-windows-pro)完成升级。再按第 02 节开启远程桌面并授权账户，按第 04 节复测端口，最后尝试登录。

## 发布文件与复核

[发布短文](Content.md)按六张卡片的顺序编写。[绘图提示词](PROMPTS.md)记录了统一画风、逐张文案与修订过程。[竖屏视频](shorts.mp4)每张停留 4 秒，可暂停查看命令。

| 卡片 | 图片 | 视频起点 |
| --- | --- | --- |
| 能 ping 通，远程桌面却连不上？ | [01-remote-desktop-timeout.png](01-remote-desktop-timeout.png) | 0 秒 |
| 先查哪台电脑？ | [02-check-windows-edition.png](02-check-windows-edition.png) | 4 秒 |
| 勾了远程协助，怎么还连不上？ | [03-assistance-vs-desktop.png](03-assistance-vs-desktop.png) | 8 秒 |
| 能 ping 通，还要测什么？ | [04-test-remote-port.png](04-test-remote-port.png) | 12 秒 |
| 被控电脑在监听 3389 吗？ | [05-check-local-listener.png](05-check-local-listener.png) | 16 秒 |
| 家庭版怎么远程？ | [06-home-edition-options.png](06-home-edition-options.png) | 20 秒 |

卡片由内置 imagegen（图像生成工具）绘制。封面由纯文字提示生成，后续卡片以封面为风格参考。没有向生成工具传入排障截图。公开内容使用通用电脑名占位，未保留设备实际地址、账户或原始日志。

在仓库根目录运行下方命令。第一条按文件名自然顺序制作无声竖屏短片，`--overwrite` 在卡片更新后重新生成同名视频。第二条用 ffprobe（媒体信息检查工具）检查全部流和封装信息，`-v error` 只显示错误日志。

```powershell
.\card-video-generator\dist\knowcraft-video.exe assets/00101_20261220_01_windows-remote-desktop-cards --overwrite
ffprobe -v error -show_streams -show_format assets/00101_20261220_01_windows-remote-desktop-cards/shorts.mp4
```

### 检查结果与适用边界

- 6 张原图均为 1086 × 1448，比例 3∶4。逐张核对页码、术语配对、操作所在电脑、错误码、命令拼写、竖线与半角冒号。第 02 张修订了“登录”的范围，限定为远程桌面登录。
- 发布短文标题 18 个可见字符，正文 488 个可见字符，计入行内命令和空格，去除排版标记与换行。
- 在一台 Windows 11 专业版电脑上用 `Test-NetConnection localhost -Port 3389` 做本机回环测试，得到 `True`。`netstat -ano | findstr :3389` 可查到本地监听项。这里的 `localhost` 指执行命令的电脑，仅用于验证命令和输出格式。第 04、05 张呈现的是本次家庭中文版案例的结果。
- 已用 ffprobe 核验。成片 9∶16，1080 × 1920，共 24 秒、720 帧，每秒 30 帧。只有一条 H.264（高级视频编码）视频流，无音频流。像素格式为 `yuv420p`，色彩矩阵、传递特性和三原色均标记为 BT.709（高清电视色彩标准），`color_range=tv` 表示有限范围。每段中间抽帧检查，顺序与表格一致，标题、命令和底部结论均保留，上下为同图模糊背景。
- **仍需按设备确认。** 更换电脑时重新核对名称、版本、实际端口、组织策略与账户权限。案例没有执行系统升级，也没有实际发起快速助手会话。使用快速助手前请确认双方均已安装且所在网络与组织策略允许使用。
