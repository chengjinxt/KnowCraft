# 手机连电脑时，怎样用 adb 查设备、装应用和转发端口

**先看设备状态，再选目标手机。只有应用要通过调试连接访问电脑服务时，才需要端口转发。** ADB（Android Debug Bridge，安卓调试桥）是电脑与 Android（安卓）设备通信的命令行工具。

[发布文案](Content.md) · [绘图记录](PROMPTS.md) · [竖版视频](shorts.mp4) · [上一组 · 打开开发者选项](../00104_20261220_04_xiaomi-developer-options-cards/README.md) · [下一组 · 检查电脑入站规则](../00106_20261220_06_windows-firewall-inbound-cards/README.md)

## 先找到工具

在电脑的 PowerShell（命令行终端）中执行以下命令。用数据线连接真机时，先开 USB（Universal Serial Bus，通用串行总线）调试，解锁并核对电脑授权。

```powershell
Get-Command adb -All
adb version
adb devices
adb devices -l
```

- `Get-Command` 会列出已能找到的工具路径。`version` 显示所用版本。找不到命令时检查 Android SDK（Software Development Kit，软件开发工具包）中的 [Platform-Tools（平台工具）](https://developer.android.com/tools/releases/platform-tools?hl=zh-cn)。在其目录中可直接运行 `.\adb.exe devices`。
- `devices` 列出设备和状态。可选的 `-l` 是小写字母 L，能补充型号等信息。设备序列号仅在本机使用，分享截图前请遮住。
- `adb` 客户端把指令交给电脑上的调试服务，再由它与设备上的 `adbd`（调试守护进程）通信。手机应用可以另外通过局域网和服务端通信，两种连接互相独立。参见 [Android 调试桥说明](https://developer.android.com/tools/adb?hl=zh-cn)。

## 看第二列，再决定下一步

| 列表状态 | 说明 | 建议 |
| --- | --- | --- |
| `device`（已连接） | 调试通道已连通 | 核对型号，等手机启动完成再安装。此状态不能证明应用已连上电脑服务 |
| `unauthorized`（未授权） | 电脑还没有调试权限 | 解锁手机，核对可信电脑后确认弹窗 |
| `offline`（离线） | 调试连接无响应 | 等待启动完成或重连数据线，再查列表 |
| 仅有表头 | 没发现任何设备 | 排查调试开关、数据线、接口，以及 Windows（视窗操作系统）驱动 |
| 只列出模拟器 | 真机未通过调试通道连接 | 先核对目标。手机自己装包、走局域网直连时，列表没有真机也正常 |

## 安装与覆盖安装

APK（Android Package，安卓应用安装包）示例文件名为 `app.apk`。先进入安装包目录，按实际情况**选择一条**。有多个目标时，把 `<设备序列号>` 连同尖括号替换成目标设备第一列的值。

```powershell
adb install app.apk
adb install -r app.apk
adb -s "<设备序列号>" install -r ".\app.apk"
```

第一条用于新装。第二条的 `-r` 表示重新安装并保留应用数据。第三条把 `-s` 放在子命令之前，明确选择真机或模拟器。若仅有一台 USB 真机并同时开着模拟器，也可用 `adb -d install -r app.apk` 指向该真机。

检查手机是否弹出安装确认。看到 `Success`（成功）后再打开应用。更新通常要求应用标识相同、签名兼容且版本代码不降低。出现 `INSTALL_FAILED_UPDATE_INCOMPATIBLE` 时先查签名和包来源。不要为解决覆盖失败就卸载旧版，卸载可能删除本地数据。参见 [Android 应用更新条件](https://developer.android.com/google/play/app-updates?hl=zh-cn)。

## 两个端口谁写在前面

手机请求自己设备上的端口，ADB 再把请求送到电脑。这个功能叫 Reverse port forwarding（反向端口转发）。下面都是教学示例，使用 TCP（Transmission Control Protocol，传输控制协议），实际端口以应用和电脑服务的配置为准。

```powershell
adb reverse --list
adb reverse tcp:8080 tcp:9000
adb reverse --list
```

1. 先在电脑启动监听 9000 端口的服务。用 `--list` 检查现有映射，避免覆盖其他调试任务的端口。
2. 第一项 `tcp:8080` 是手机端口。第二项 `tcp:9000` 是电脑端口。手机应用访问 `127.0.0.1:8080`，请求将送到电脑的 `127.0.0.1:9000`。这里的 `127.0.0.1` 是标准回环地址（Loopback），在两台设备上各指自己。
3. 两端端口也可以相同。例如服务和应用都使用示例端口 8080 时，把第二个参数也写成 `tcp:8080`。再次列出映射，再从应用里发起一次请求。
4. 调试结束后，只移除自己的那一条映射。多设备时给每条命令加上 `-s` 选项，保证始终指向同一个目标。

```powershell
adb reverse --remove tcp:8080
adb reverse --list
```

用数据线转发时，拔线会让这条通道断开。重连后先查映射。应用支持局域网直连时，改填电脑的内网地址和服务端口，例如 `<电脑内网地址>:9000`。此时无需开启无线调试，也无需把调试服务端口开放给局域网。参见 [Android 反向转发示例](https://developer.android.com/develop/ui/views/layout/webapps/access-local-server?hl=zh-cn)。

### 想无线安装或调试时

支持无线调试（Wireless debugging）的 Android 11 及以上手机，可在可信的同一无线网络中使用配对功能。打开“开发者选项 → 无线调试 → 使用配对码配对设备”，根据界面替换占位符。配对码只在终端的交互提示中输入。配对后如已自动连接，跳过 `connect`。

```powershell
adb pair "<手机地址>:<配对端口>"
adb devices -l
adb connect "<手机地址>:<调试连接端口>"
adb devices -l
adb disconnect "<手机地址>:<调试连接端口>"
```

配对端口见配对弹窗，连接端口见无线调试主页。手机应用访问电脑时要填电脑服务的端口，别把这两个调试端口填进去。最后一行仅在结束调试时执行。用完关闭无线调试，必要时在手机上忘记已配对的电脑。详见 [Android 真机调试指南](https://developer.android.com/studio/run/device?hl=zh-cn)和本机 `adb help`。

## 成品与复核

- [01-adb-install.png](01-adb-install.png) 展示设备枚举和单设备覆盖安装。
- [02-device-status.png](02-device-status.png) 对照三种设备状态及空列表。
- [03-adb-reverse.png](03-adb-reverse.png) 以不同端口说明手机到电脑的方向。

已核对本机 `adb version`、`adb help` 和设备列表，逐字检查 `devices`、`install -r`、状态拼写和转发方向。制作时仅看到模拟器在线，未向真机推送安装包、发起配对或改动转发。实际覆盖安装取决于签名、系统策略及手机端授权。

各图均由内置 `image_gen` 生成，尺寸 1086 × 1448，宽高比 3:4。项目生成器按文件名顺序制作 [shorts.mp4](shorts.mp4)，每张 4 秒，共 12 秒。用 `ffprobe` 核实只有一条 H.264 High 视频流，1080 × 1920，每秒 30 帧，共 360 帧，像素格式 `yuv420p`，色彩空间、原色和传递特性均为 `bt709`，范围为 `tv`（有限范围），无音轨。逐段抽查中间帧，卡片正文与底栏均完整。

在仓库根目录使用下列命令重建和复查。`--overwrite` 会替换该目录原有视频，`-v error` 只报告错误，`-show_streams` 和 `-show_format` 分别查看媒体流及容器信息。

```powershell
.\card-video-generator\dist\knowcraft-video.exe assets/00105_20261220_05_android-adb-cards --overwrite
ffprobe -v error -show_streams -show_format assets/00105_20261220_05_android-adb-cards/shorts.mp4
```
