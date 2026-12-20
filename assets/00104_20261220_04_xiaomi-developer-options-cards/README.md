# 小米手机怎么开启开发者选项

**在系统版本上连点 7 次，就能找到开发者选项（Developer options）。** 这个菜单里还有独立的调试开关。只想让已安装的应用通过无线局域网访问电脑，应用支持直连就够了。

[发布文案](Content.md) · [绘图记录](PROMPTS.md) · [竖版视频](shorts.mp4) · [下一组 · 电脑如何识别手机](../00105_20261220_05_android-adb-cards/README.md)

## 第一张 · 找对要点的那一行

| 手机界面 | 常见路径 | 操作 |
| --- | --- | --- |
| MIUI（小米手机系统） | 设置 → 我的设备 → 全部参数 | 连点“MIUI 版本”7 次 |
| Xiaomi HyperOS（小米澎湃系统） | 设置 → 关于手机，部分版本需再进“详细信息与参数” | 连点“系统版本”或“OS 版本”7 次。OS 指 Operating System（操作系统） |

看到已进入开发者模式或已处于开发者模式的提示就可以停了。返回“设置 → 更多设置 → 开发者选项”。如果手机要求验证锁屏密码，请在自己的手机上完成。别把 Android（安卓）版本、安全更新日期或设备名称当成要点的条目。

卡片以常见菜单为例。不同地区的系统可能把“我的设备”写作“关于手机”，也可能把“全部参数”写作“详细信息与参数”。可以对照小米的 [MIUI 开启步骤](https://www.mi.com/global/support/article/KA-06515/)、[系统版本入口示例](https://www.mi.com/global/support/faq/details/KA-503361/)和[显示与隐藏开发者选项](https://www.mi.com/global/support/faq/details/KA-168765/)。

## 第二张 · 哪个开关与自己有关

USB（Universal Serial Bus，通用串行总线）调试让已获授权的电脑通过数据线与手机上的调试服务通信。显示菜单、打开调试、允许特定电脑连接是三个独立步骤。

| 想做的事 | 需要的条件 |
| --- | --- |
| 手机自己打开已收到的安装包 | 核实文件来源，按系统安装提示操作。无需给电脑调试权限 |
| 用数据线从电脑安装或调试应用 | 在“开发者选项”里开启“USB 调试”（USB debugging），使用能传数据的线。解锁手机并核对电脑授权弹窗 |
| 让应用通过局域网访问电脑服务 | 应用支持填写电脑地址，服务允许局域网访问，设备间网络可达。无需开启“无线调试”（Wireless debugging） |

首次连接时，只在确认电脑可信后允许调试。共享电脑上不要勾选“始终允许”。调试结束可关闭开关，换机或不再信任旧电脑时可用“撤销 USB 调试授权”清除已记住的授权，之后需要重新确认。普通联网无需解锁引导加载程序（Bootloader），也无需把所有开发者选项打开。

## 明明开了，电脑还是找不到手机

1. **看线和接口。** 能充电的线也可能没有数据通道。换一根确认能传数据的线，直接接电脑接口。
2. **看手机。** 保持屏幕解锁，留意调试授权提示。部分系统在优化后可能隐藏开发者选项，可重新按第一张卡的路径检查。
3. **看电脑。** Windows（视窗操作系统）可能需要适用的设备驱动。用 ADB（Android Debug Bridge，安卓调试桥）运行 `adb devices` 检查状态，具体命令见下一组。电脑能列出设备后，安装仍可能需要手机端单独确认。

原理和权限可查 [Android 开发者选项](https://developer.android.com/studio/debug/dev-options?hl=zh-cn)及[真机连接和授权](https://developer.android.com/studio/run/device?hl=zh-cn)。

## 成品与复核

- [01-find-version.png](01-find-version.png) 展示连点次数、常见菜单和返回路径。
- [02-usb-debugging.png](02-usb-debugging.png) 展示数据线调试、可信电脑授权与局域网直连的区别。

已对照小米和 Android 官方说明核对版本入口、次数、开关和授权对象。插图是操作示意，未在特定手机上重开调试。实际菜单名和安装授权仍以该机系统为准。

各图均由内置 `image_gen` 生成，尺寸 1086 × 1448，宽高比 3:4。项目生成器按文件名顺序制作 [shorts.mp4](shorts.mp4)，每张 4 秒，共 8 秒。用 `ffprobe` 核实只有一条 H.264 High 视频流，1080 × 1920，每秒 30 帧，共 240 帧，像素格式 `yuv420p`，色彩空间、原色和传递特性均为 `bt709`，范围为 `tv`（有限范围），无音轨。逐段抽查中间帧，卡片正文与底栏均完整。

在仓库根目录使用下列命令重建和复查。`--overwrite` 会替换该目录原有视频，`-v error` 只报告错误，`-show_streams` 和 `-show_format` 分别查看媒体流及容器信息。

```powershell
.\card-video-generator\dist\knowcraft-video.exe assets/00104_20261220_04_xiaomi-developer-options-cards --overwrite
ffprobe -v error -show_streams -show_format assets/00104_20261220_04_xiaomi-developer-options-cards/shorts.mp4
```
