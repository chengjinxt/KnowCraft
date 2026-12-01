# BitLocker 恢复提示与整卷解密

## 核心结论

主板、固件或 TPM（Trusted Platform Module，可信平台模块）变化后，BitLocker 可能要求恢复验证。恢复密钥 ID（Identifier，标识符）用于匹配正确的恢复密码；实际输入的是 48 位恢复密码。成功解锁后通常可以继续使用 BitLocker，不需要为了消除恢复提示而关闭设备加密。

在设置中关闭设备加密会启动整卷解密。解密期间系统需要持续处理卷上的数据，可能产生大量磁盘读写。现场排查中，任务管理器将高负载显示为 System（系统进程）；暂停 BitLocker 解密后，物理磁盘空闲率由不足 1% 回升到约 94%，读写量降到每秒不足 1 MB，确认本例的高 I/O 与解密任务直接相关。

## 恢复界面上两个容易混淆的值

- **恢复密钥 ID**：用于在 Microsoft 帐户、工作或学校帐户、组织管理系统或备份中找到对应的恢复密码。它不是用来解锁的密码。
- **恢复密码（Recovery Password）**：48 位数字，可在 BitLocker 恢复界面输入以解锁卷。它属于敏感信息，不应写入知识库、截图公开或转发给他人。

硬件、固件或启动测量发生变化时，BitLocker 可能无法自动释放密钥，于是要求恢复验证。更换 ThinkPad 主板是一个维护示例；这不代表每次更换主板都会触发恢复界面。维护前应确认恢复密码已安全备份，并在更换硬件后按屏幕上的恢复密钥 ID 找到对应密码。

## 误触“关闭设备加密”后

先用只读命令查看卷状态：

```powershell
manage-bde -status
manage-bde -status C:
```

如果 `Conversion Status` 显示 `Decryption in Progress`，可以在管理员终端对每个正在解密的卷分别暂停：

```powershell
manage-bde -pause C:
manage-bde -pause D:
manage-bde -pause E:
```

`manage-bde -pause` 只暂停当前转换；它不会撤销已经完成的解密，也不会自动恢复完整加密保护。需要恢复完整 BitLocker 加密时，应通过 Windows 的 BitLocker/设备加密管理入口重新开启，并确认恢复密码仍然安全可用。加密重新运行时同样可能产生较高磁盘 I/O。

Microsoft 文档说明，`manage-bde -off` 会解密指定卷并关闭 BitLocker；确认关闭后，卷解密过程开始。`manage-bde -pause` 和 `manage-bde -resume` 分别暂停和继续加密或解密。不要把“输入恢复密码解锁”和“关闭 BitLocker 进行整卷解密”混为一谈。

## 图片与视频

| 文件 | 内容 |
| --- | --- |
| [01-bitlocker-recovery.png](01-bitlocker-recovery.png) | 主板维护后的恢复验证、恢复密钥 ID 与 48 位恢复密码的区别，以及关闭设备加密的影响 |
| [01-bitlocker-recovery.svg](01-bitlocker-recovery.svg) | PNG 卡片的可编辑矢量源文件 |
| [shorts.mp4](shorts.mp4) | 单张卡片生成的无声竖版视频 |

卡片使用确定性本地 SVG 排版，再通过本机 Chromium 渲染为 PNG；没有调用生成式图片工具，因此无需 `PROMPTS.md`。PNG 与 SVG 逐项核对了中英文、数字、标题字数和风险提示。

## 检查结果

- `Content.md` 一级标题 19 个可见字符，正文约 280 字，低于 500 字限制。
- 卡片 PNG 为 `1080 × 1440`，3:4 竖版；已目视检查布局、中文、数字、英文术语和风险提示。
- `shorts.mp4` 只有一个视频流：H.264、`1080 × 1920`、30 fps、`yuv420p`、BT.709、有限范围（`tv`），无音频，时长 4 秒。以上由 `ffprobe` 实测。

## 参考资料

- [BitLocker overview（Microsoft Support）](https://support.microsoft.com/en-us/windows/security/encryption/bitlocker-overview)：硬件变化可能触发恢复验证；恢复密钥为 48 位数字。
- [BitLocker recovery process（Microsoft Learn）](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/recovery-process)：恢复密钥 ID 用于定位恢复密码，恢复界面显示该 ID。
- [BitLocker operations guide（Microsoft Learn）](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/operations-guide?tabs=powershell)：在 BitLocker 管理界面确认“Turn off BitLocker”后会开始卷解密。
- [manage-bde -off（Microsoft Learn）](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/manage-bde-off)：关闭 BitLocker 会解密指定卷。
- [manage-bde -pause（Microsoft Learn）](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/manage-bde-pause)：暂停指定卷的加密或解密。
- [manage-bde -resume（Microsoft Learn）](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/manage-bde-resume)：继续已暂停的加密或解密。
- [manage-bde（Microsoft Learn）](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/manage-bde)：`-status` 查询卷状态，`-on` 开启加密，`-off` 关闭 BitLocker。
