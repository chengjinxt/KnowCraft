# BitLocker 维护与磁盘 I/O

**恢复：** 换主板或固件可能触发 BitLocker 恢复。恢复密钥 ID（Identifier，标识符）用于匹配 48 位恢复密码（Recovery Password）；ID 不是密码。能解锁就继续用加密，别为消除提示关闭设备加密。

**磁盘 99%：** 任务管理器“磁盘”是实时 I/O（Input/Output，输入/输出），不是剩余容量。本例显示“正在解密”；暂停后空闲率从不足 1% 升至约 94%，读写降到不足 1 MB/s。

**查进度：** `manage-bde -status` 查全部卷，`manage-bde -status C:` 查单卷。解密时 `Percentage Encrypted` 下降至 0；`Fully Decrypted` 表示完成。

**暂停/继续：** 意外启动时用 `manage-bde -pause C:` 暂停；要完成解密用 `manage-bde -resume C:`，逐卷执行。暂停不回滚已解密数据；本例显示 `Protection Off`。恢复完整保护须重新启用 BitLocker，I/O 会再次升高。
