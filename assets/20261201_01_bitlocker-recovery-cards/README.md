# BitLocker 维护、解密与磁盘读写

## 卡片顺序

| 序号 | 图片 | 矢量源稿 | 知识点 |
| --- | --- | --- | --- |
| 01 | [01-bitlocker-recovery.png](01-bitlocker-recovery.png) | [01-bitlocker-recovery.svg](01-bitlocker-recovery.svg) | 更换主板后的恢复验证、恢复密钥 ID 与 48 位恢复密码；能解锁时不必关闭设备加密 |
| 02 | [02-disk-io-vs-space.png](02-disk-io-vs-space.png) | [02-disk-io-vs-space.svg](02-disk-io-vs-space.svg) | 磁盘空间和实时 I/O 的区别，以及本次高负载的证据链 |
| 03 | [03-check-decryption-progress.png](03-check-decryption-progress.png) | [03-check-decryption-progress.svg](03-check-decryption-progress.svg) | 用 `manage-bde -status` 查看各卷解密进度 |
| 04 | [04-pause-or-resume.png](04-pause-or-resume.png) | [04-pause-or-resume.svg](04-pause-or-resume.svg) | 意外开始时暂停、确认解密时继续，以及暂停的安全边界 |
| 视频 | [shorts.mp4](shorts.mp4) | — | 四张卡按顺序播放，每张 4 秒 |

## 关键概念

- **恢复验证是解锁流程。** 主板、固件或 TPM（Trusted Platform Module，可信平台模块）变化可能触发 BitLocker 恢复。恢复密钥 ID（Identifier，标识符）用于查找对应的 48 位恢复密码；输入恢复密码会解锁卷，不会关闭 BitLocker。不是每次主板更换都会触发恢复界面。
- **关闭设备加密会启动整卷解密。** Windows BitLocker 管理界面确认“Turn off BitLocker”后开始卷解密；解密需要持续读写数据，可能让磁盘 I/O（Input/Output，输入/输出）长期繁忙。能正常解锁时，不必为了消除恢复提示而关闭设备加密。
- **System 是内核层的进程呈现。** Task Manager（任务管理器）显示 System（Windows 系统进程，PID (Process ID，进程标识) 4）高读写时，不能单凭进程名认定来源；要结合设备加密状态、`manage-bde -status` 和暂停前后 I/O 变化。

## 本次会话的现场证据

日期为 2026-12-01。用户的 Task Manager 截图显示 System（系统进程）约 `367.9 MB/s`、磁盘 `99%`；Windows“设备加密”页面同时显示“正在解密”。`manage-bde -status` 确认 C、D、E 卷均处于 `Decryption in Progress`，首次查询显示 `Percentage Encrypted` 分别约为 59.6%、54.5%、79.6%。

10 秒性能计数器采样中，物理盘平均读约 `191 MB/s`、写约 `199 MB/s`，空闲率约 `0.71%`，队列平均约 `4.4`。暂停三个卷的解密后，空闲率升至约 `94.35%`，平均读写降至约 `0.07 / 0.31 MB/s`，队列归零；这组前后数据确认本例的主要高 I/O 来自 BitLocker 解密。恢复解密约一分钟后，C、D、E 的加密剩余比例已下降到 `58.0% / 52.9% / 78.8%`，当时仍在进行中，不能写作已完成。

## 查询、暂停和继续

查询所有卷或单个卷：

```powershell
manage-bde -status
manage-bde -status C:
```

`Conversion Status` 显示转换状态。解密时 `Percentage Encrypted` 表示仍处于加密状态的比例，会逐渐降到 0；`Fully Decrypted` 表示卷已完成解密。

在管理员终端对每个卷分别暂停或继续：

```powershell
manage-bde -pause C:
manage-bde -resume C:
```

`-pause` 只暂停转换，不会把已解密部分重新加密。暂停后的本次现场状态仍为 `Protection Off`，因此不能把“已暂停”当作“完整加密保护已恢复”。若要继续完成解密，使用 `-resume` 并等待 `Fully Decrypted`；若目标是恢复完整保护，需要通过 Windows 的 BitLocker/设备加密管理入口重新启用加密，磁盘 I/O 会再次升高。恢复密码应提前安全备份，不能写入卡片或公开。

## 生成与检查

卡片采用确定性本地 SVG 排版，再用本机 Chromium 渲染为 PNG；未调用生成式图片工具，因此没有 `PROMPTS.md`。逐张检查了视觉排版、中文、英文术语、命令和数字，知识点目录未包含截图中的恢复密钥 ID 或 48 位恢复密码。

- `Content.md` 一级标题 19 个可见字符，正文约 463 字，低于 500 字限制。
- 四张 PNG 均为 `1080 × 1440`（3:4）。
- `shorts.mp4` 由仓库视频生成器制作。`ffprobe` 确认单一 H.264 视频流、`1080 × 1920`、30 fps、`yuv420p`、BT.709、有限范围（`tv`）、无音频、总长 16 秒。

## 参考资料

- [BitLocker overview（Microsoft Support）](https://support.microsoft.com/en-us/windows/security/encryption/bitlocker-overview)：硬件变化可能触发恢复验证；恢复密钥为 48 位数字。
- [BitLocker recovery process（Microsoft Learn）](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/recovery-process)：恢复密钥 ID 用于定位恢复密码，恢复界面显示该 ID。
- [BitLocker operations guide（Microsoft Learn）](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/operations-guide?tabs=powershell)：确认关闭 BitLocker 后会开始卷解密。
- [manage-bde -off（Microsoft Learn）](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/manage-bde-off)：关闭 BitLocker 会解密指定卷。
- [manage-bde -pause（Microsoft Learn）](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/manage-bde-pause)：暂停指定卷的加密或解密。
- [manage-bde -resume（Microsoft Learn）](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/manage-bde-resume)：继续已暂停的加密或解密。
- [manage-bde（Microsoft Learn）](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/manage-bde)：`-status` 查询卷状态，`-on` 开启加密，`-off` 关闭 BitLocker。
