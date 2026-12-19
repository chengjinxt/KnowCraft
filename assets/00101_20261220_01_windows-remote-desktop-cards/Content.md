# 能 ping 通，远程桌面却连不上？

远程桌面（Remote Desktop）报错 `0x204`。能 `ping` 通，只说明收到了目标电脑的回显。

**先查被控电脑。** 按 `Win + R`，输入 `winver`。这台是 Windows 11 家庭中文版。家庭版（Home）能连出去，却不能接收系统自带的远程桌面登录。专业版（Pro）可在「设置 → 系统 → 远程桌面」开启。

**看清开关。** 远程协助（Remote Assistance）可邀请别人一起看屏幕。勾选它不会开启远程桌面。

**在发起端**用 PowerShell 运行 `Test-NetConnection 电脑名 -Port 3389`，把“电脑名”换成被控电脑的名称。这次 `TcpTestSucceeded` 为 `False`，默认端口没连通。

**在被控端**用命令提示符运行 `netstat -ano | findstr :3389`。本例没有输出。若有结果，看本地端口 3389 是否显示 `LISTENING`（正在监听）。

**临时帮忙**，双方按 `Ctrl + Win + Q` 打开快速助手（Quick Assist）。确认对方可信后再共享屏幕。需要远程桌面登录，可用有效授权升级到专业版后开启。
