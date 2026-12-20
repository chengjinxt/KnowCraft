# 用过 U 盘后，虚拟机启动不了？

VirtualBox 提示 `No bootable option or device was found.`（找不到可启动的选项或设备）。这时还没到登录界面，先查启动模式。

**回想上一次改了什么。** 这台虚拟机原来用 BIOS（Basic Input/Output System，基本输入输出系统）启动。为了从 U 盘启动，临时开启了 EFI（Extensible Firmware Interface，可扩展固件接口）。拔掉 U 盘，设置仍会保留。

**再看系统盘。** 原硬盘仍连接着，采用 MBR（Master Boot Record，主引导记录）分区方式，也能看到活动分区。结合之前能用 BIOS 启动的记录，应先恢复原设置。

**仅限原来用 BIOS 的情况。** 完全关闭虚拟机，打开「设置 → 系统 → 主板」，取消勾选「启用 EFI」，点「确定」。原来就用 EFI 的虚拟机请保留勾选。

**移除启动 U 盘，从原硬盘启动。** 如果出现 Windows 登录界面，说明已通过启动阶段。若仍报同样的错，到「设置 → 存储」核对原系统盘是否连接。先备份，别急着重装或转换分区。
