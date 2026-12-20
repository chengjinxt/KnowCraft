# 用过 U 盘后，虚拟机启动不了？

VirtualBox 报错 `No bootable option or device was found.`（找不到可启动的选项或设备）。还没到登录界面，先查启动模式。

这台虚拟机原用 BIOS（Basic Input/Output System，基本输入输出系统）启动。为从 U 盘启动，临时开启了 EFI（Extensible Firmware Interface，可扩展固件接口）。拔掉 U 盘，设置仍会保留。

原系统盘仍连接着，采用 MBR（Master Boot Record，主引导记录）分区方式，还能看到活动分区。

**仅当原来用 BIOS 时**，完全关机，打开「设置 → 系统 → 主板」，取消勾选「启用 EFI」，点「确定」。原来用 EFI 的请保留勾选。

移除启动 U 盘，从原硬盘启动。看到登录界面，说明已通过启动阶段。若仍报错，到「设置 → 存储」核对系统盘，别急着重装或转换分区。

**老毛桃改了什么？** 本例重置了本地账户（Local account）的登录密码，启动模式不会随之改变。重置前先备份，部分加密文件可能无法再打开。
