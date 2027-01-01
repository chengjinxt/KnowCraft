# 外接磁盘怎么选格式

学习终端没有数据库，视频图片在 content 目录、设置在几个 JSON 文件里，目录就是数据库。ext4（Fourth Extended Filesystem）是 Linux 原生格式，树莓派上性能最好，但 Windows 读不了；NTFS（New Technology File System）两边都能读写，派上靠驱动多吃 CPU，没安全弹出会留脏标记；exFAT（Extended File Allocation Table）为移动盘设计、兼容最好，但没有日志、拔盘易丢数据。盘长期插派上选 ext4，两边倒腾选 NTFS 或 exFAT。挂载是把磁盘接到目录上，写进 fstab 用 UUID 认盘开机自动挂载，加 nofail 没插盘也不卡开机。内容搬家不用改代码：目录拷到外接盘、原位置做软链接、SD 卡留备份。实测 120G SSD 整盘 ext4，1.2G 内容迁移后播放全正常。列表卡实测瓶颈不在磁盘：扫目录约 0.18 秒，卡在弱机器软件渲染几十张卡片，分页懒加载解决。盘快满时再做双盘加 SQLite 索引：两目录清单合并、上传选有空间的盘，数据库放 SD 卡，拔盘清单还在。
