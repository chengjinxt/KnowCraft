# VirtualBox 用过 U 盘后找不到启动设备

**先查这台虚拟机上次正常启动时用的模式。** 本例原来用 BIOS（Basic Input/Output System，基本输入输出系统）启动。为了直接从 U 盘启动，临时勾选了 EFI（Extensible Firmware Interface，可扩展固件接口）。取走 U 盘后，这项设置仍然生效。恢复原模式是本例最值得先试的一步。

[发布文案](Content.md) · [逐张绘图提示词](PROMPTS.md) · [28 秒无声短视频](shorts.mp4)

## 先分清故障发生在哪一步

虚拟机开机后，固件先按当前模式寻找启动入口。找到合用的入口后，Windows 才能接着加载，随后才会显示登录界面。

```text
No bootable option or device was found.
```

这句话的意思是“找不到可启动的选项或设备”。本例中，VirtualBox（虚拟机软件）在启动 Windows 之前就报错了。此时还没有验证登录信息。即使刚做过系统维护，也不能凭这条报错判断登录设置是否生效，或磁盘内容是否已经损坏。

## 为什么本例先查模式

案例使用 VirtualBox 7.0.18，虚拟机运行 Windows Server 2012 R2。以下是排查时能确认的线索。

| 观察到的情况 | 可以据此判断什么 |
| --- | --- |
| 使用 U 盘前，虚拟机在 BIOS 模式下能到达 Windows 登录界面 | 已知原系统可用的启动方式，恢复设置时有依据 |
| 用过 U 盘后，虚拟机仍配置为 EFI | 启动方式变了。拔掉 U 盘不会撤销这项设置 |
| 原系统盘文件仍在，而且挂在虚拟机的硬盘控制器上 | 固件没找到启动入口，仍有可能看得到硬盘 |
| 系统盘采用 MBR（Master Boot Record，主引导记录）分区方式，并有一个标记为活动的分区 | 符合传统 Windows 启动布局。这项线索无法单独证明引导文件完整 |

**启动顺序**（Boot Order）决定先试哪个设备。**启动模式**（Boot Mode）决定按什么方式寻找入口。若模式不匹配，即使把硬盘移到第一位，固件仍可能找不到能加载的入口。详情见 [Oracle 的主板和存储设置说明](https://docs.oracle.com/en/virtualization/virtualbox/7.0/user/BasicConcepts.html)。

VirtualBox 7.0 的传统 BIOS 不支持直接从 USB（Universal Serial Bus，通用串行总线）设备启动。这解释了本例为什么临时切换固件，也解释了为什么普通的启动顺序列表里没有 U 盘。勾选设备筛选器只负责把 U 盘交给虚拟机。参见 [Oracle 的虚拟存储说明](https://docs.oracle.com/en/virtualization/virtualbox/7.0/user/storage.html)。

### 分区方式能告诉我们什么

- 传统 Windows 在 BIOS 下通常由 MBR 引导代码接手，再通过活动分区继续启动。活动分区（Active Partition）是分区表里带有启动标记的分区。参见 [Microsoft Learn 的 BIOS 分区说明](https://learn.microsoft.com/zh-cn/windows-hardware/manufacture/desktop/configure-biosmbr-based-hard-drive-partitions?view=windows-11)。
- UEFI（Unified Extensible Firmware Interface，统一可扩展固件接口）模式下的标准 Windows 系统盘通常使用 GPT（GUID Partition Table，GUID 分区表，其中 GUID 是 Globally Unique Identifier，全局唯一标识符）。固件从 EFI 系统分区（EFI System Partition）加载引导程序。VirtualBox 7.0 界面把相应开关称为 `Enable EFI`（启用 EFI）。参见 [Microsoft Learn 的 UEFI 分区说明](https://learn.microsoft.com/zh-cn/windows-hardware/manufacture/desktop/configure-uefigpt-based-hard-drive-partitions?view=windows-11)。
- 这些对应关系用于判断标准 Windows **系统盘**。其他系统、数据盘、可移动启动盘或定制引导方案可能不同。不要仅凭某块盘的分区方式决定切换固件。优先参考[原安装及成功启动时的模式](https://learn.microsoft.com/zh-cn/windows-hardware/manufacture/desktop/boot-to-uefi-mode-or-legacy-bios-mode?view=windows-11)。

## 怎样恢复原来的启动方式

以下步骤适用于**确认原来使用 BIOS、近期才为 U 盘开启 EFI** 的虚拟机。原本使用 EFI 的系统请保留勾选。原模式不明时，先查之前的设置记录或已知正常的配置备份。

1. 在虚拟机内正常关机，等管理器显示“已关闭”。暂停或保存状态时，相关设置可能是灰色的。若仍在维护环境内，等写盘操作结束，再正常退出。
2. 在管理器中选中目标虚拟机，打开 `Settings → System → Motherboard`（设置 → 系统 → 主板）。记录当前选项，以便必要时恢复。
3. 取消勾选 `Enable EFI`（启用 EFI），点“确定”。改的是虚拟机设置，宿主机的固件无需调整。
4. 安全移除启动 U 盘，检查虚拟光驱中是否还有启动镜像。确认原硬盘参与启动。若有其他可启动介质抢先加载，可先移除介质或将硬盘提前。
5. 从原硬盘启动。出现原系统的 Windows 登录界面，说明这次已通过启动阶段。此时再单独判断能否正常登录。

### 同样的提示仍然出现

- **硬盘没有列出或显示不可访问。** 关机后打开 `Settings → Storage`（设置 → 存储），确认控制器下挂的是原系统盘，文件位置可访问。使用过快照时要保留完整的磁盘依赖关系，不要随意换挂基础盘、初始化磁盘或新建空盘覆盖原盘。
- **硬盘已连接但依旧启动失败。** 核对是否选中了正确的虚拟机、模式是否保存、启动顺序是否包含硬盘。记录新的完整错误。先备份虚拟机配置、虚拟磁盘及关联快照，再决定是否需要进一步检查引导文件。不要直接转换分区、重写引导或重装系统。
- **已出现 Windows 标志或恢复界面。** 固件已经找到了启动入口。记录当前的 Windows 提示，按新的故障阶段排查。

## 补充篇 · 老毛桃改了密码，怎么还开不了机？

本例使用了老毛桃维护环境中的“系统密码修改”功能，处理的是虚拟机内 Windows 本地账户（Local account）的登录密码。这个账户由本机管理，重置它不会同步修改由域统一管理的域账户（Domain account）密码。参见 [Microsoft Learn 对 Windows Server 本地账户的说明](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/dn745900%28v%3Dws.11%29)。

**先看屏幕停在哪一步。** 如果还在提示找不到启动设备，电脑尚未运行到登录验证这一步，重复重置密码无法改变 VirtualBox 的启动模式。先确认能从原系统盘进入登录界面，再验证本地账户能否登录。本例没有实际登录结果，不能据此认定重置成功或失败。

**重置前先确认数据能恢复。** 在知道旧密码时正常更改密码，与忘记旧密码后强制重置的风险不同。若曾用 EFS（Encrypting File System，加密文件系统）保护文件，强制重置后可能无法再访问解密所需的私钥。仅复制加密文件也未必能恢复内容。请先确认有可用的数据备份和授权恢复方式。可参阅 [Microsoft Learn 的加密文件备份与恢复说明](https://learn.microsoft.com/en-us/windows/win32/fileio/backup-and-restore-of-encrypted-files)和[微软社区记录的重置后访问问题](https://learn.microsoft.com/en-us/answers/questions/3929617/cannot-access-efs-protected-files-after-admin-rese)。

## 补充篇 · 老毛桃改密码的操作步骤

第 7 张卡片回答“具体点哪几步”。参考图来自老毛桃维护环境中的“系统密码修改”窗口，工具为 `NTPWEdit 0.6`。它读取并改写系统盘的 SAM（Security Accounts Manager，安全账户管理器）文件——Windows 用来保存本地账户（Local account）登录凭据的数据库。图片不展示真实盘符、账户名或路径，以下细节供实际排障时对照。

| 步骤 | 界面动作 | 要点 |
| --- | --- | --- |
| 1 | 从老毛桃启动盘开机，进入 WinPE（Windows Preinstallation Environment，Windows 预安装环境）维护桌面，打开“系统密码修改” | 必须在原系统未运行时离线修改，否则 SAM 文件被系统占用 |
| 2 | 核对 `SAM 文件路径`，确认指向正在处理的系统盘；未自动识别时点“打开”手动选择 | 维护环境分配的盘符可能变化，按 `<系统盘盘符>:\WINDOWS\SYSTEM32\CONFIG\SAM` 判断（盘符以实际输出为准），不要照抄截图盘符 |
| 3 | 在用户列表选中目标账户，点“更改密码”，输入并确认新密码，然后点“保存更改”，最后“退出” | 留空并确认通常表示清空密码；若账户被禁用或锁定，先点“解锁”再保存 |
| 4 | 重启并移除启动 U 盘，进入原系统用新密码验证登录 | 若仍停在“找不到启动设备”，先按正篇恢复启动模式，这与密码无关 |

参考截图中“保存更改”呈灰色，是因为当时尚未执行“更改密码”或“解锁”。只有产生待写入的改动后，保存按钮才可用；点完“保存更改”才算写回 SAM 文件，仅点“退出”不会保存。

### 适用范围与边界

- **只针对本地账户。** 本地账户由这台机器管理；域账户（Domain account）由域控制器统一管理，微软账户的在线密码也不通过本机 SAM 文件验证。不能据此判断域登录或在线账户是否受影响。
- **BitLocker 需先解锁。** 若系统盘启用了 BitLocker（BitLocker Drive Encryption，BitLocker 驱动器加密），从维护环境启动时可能需要 48 位恢复密码才能访问该分区，拿不到恢复密钥就无法读取 SAM 文件。参见 [Microsoft Learn 的 BitLocker 恢复概述](https://learn.microsoft.com/zh-cn/windows/security/operating-system-security/data-protection/bitlocker/recovery-overview)。
- **强制重置会丢加密数据。** 离线重置不等同于知道旧密码时正常“更改密码”。重置本地账户密码后，用户会失去对 EFS 加密文件、个人证书，以及浏览器或网络资源中已保存密码的访问；仅复制加密文件也未必能恢复内容。参见 [Microsoft Learn 的重置本地密码后果说明](https://learn.microsoft.com/zh-cn/previous-versions/windows/it-pro/windows-server-2003/cc758239(v=ws.10))。
- **属于授权维护操作。** `NTPWEdit` 是基于 `chntpw` 的第三方离线工具，仅在自己拥有或已获明确授权的设备上使用；重置前先备份数据并留存授权依据。

## 卡片与视频

| 图片 | 核心问题 | 视频区间 |
| --- | --- | --- |
| [01 报错](01-boot-error.png) | 失败发生在登录前还是登录后？ | 0–4 秒 |
| [02 模式](02-boot-mode.png) | 为什么移除 U 盘后依然报错？ | 4–8 秒 |
| [03 磁盘](03-disk-clues.png) | 哪几条线索支持先查模式？ | 8–12 秒 |
| [04 设置](04-restore-bios.png) | 哪些机器可以取消勾选？ | 12–16 秒 |
| [05 验证](05-verify-startup.png) | 看见登录界面或仍然报错，各该怎么做？ | 16–20 秒 |
| [06 补充篇](06-local-account-reset.png) | 老毛桃修改的密码与启动模式有什么关系？ | 20–24 秒 |
| [07 补充篇](07-laomaotao-change-password.png) | 老毛桃改密码具体点哪几步？ | 24–28 秒 |

用内置 `image_gen` 生成五张正篇和两张补充卡。正篇保留原有的五页编号，第六、七张右上角标注“补充篇”。插画均为示意，未嵌入实际设备截图。每张图为 1086 × 1448 像素，宽高比 3:4。

从仓库根目录运行以下两条命令，分别生成短视频和读取媒体参数。

```powershell
.\card-video-generator\dist\knowcraft-video.exe assets/00102_20261220_02_virtualbox-boot-mode-cards --overwrite
ffprobe -v error -show_streams -show_format -of json assets/00102_20261220_02_virtualbox-boot-mode-cards/shorts.mp4
```

第一条命令按文件名自然顺序读取卡片，每张停留 4 秒。`--overwrite` 允许替换本目录的旧视频。第二条命令用 `-v error` 仅显示错误日志，`-show_streams` 和 `-show_format` 分别列出媒体流和容器信息，`-of json` 以 JSON（JavaScript Object Notation，JavaScript 对象表示法）格式输出。

### 核对结果与待确认项

- 逐张核对了英文错误及句点、术语释义、编号、菜单顺序和空复选框。第 4 张明确限定适用条件，第 5 张展示两种可能结果。
- 补充篇已核对“系统密码修改”功能名、本地账户的英文写法和加密文件风险提示。
- 第 7 张逐字核对了 `SAM`、`Security Accounts Manager`（安全账户管理器）、`Local account`（本地账户）、三步按钮名与底栏，并确认未出现真实盘符、账户名或路径；去除了生成工具附加的右下角淡色水印，复原底栏圆角后等比缩放到 1086 × 1448。
- 视频为 1080 × 1920、9:16、每秒 30 帧，共 840 帧、28 秒。仅有一条 H.264 High 视频流，无音轨。像素格式为 `yuv420p`，色彩空间、传递特性和原色均为 `bt709`，色彩范围为 `tv`（有限范围）。抽查各卡片区间，卡片顺序正确，上下使用模糊背景，标题和底栏完整。
- **待实际开机确认。** 已核实故障时的模式和磁盘布局，尚未在案例虚拟机上验证切回 BIOS 后是否进入登录界面。若仍有故障，需进一步确认磁盘和引导文件是否完好。
