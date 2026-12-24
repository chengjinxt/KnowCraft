# 在 Windows 11 的“新建”里加一项 Obsidian Markdown 笔记

在文件夹空白处右键，选“新建 → Obsidian Markdown 笔记”。系统就在这里创建一个空的 `.md` 文件，并选中文件名供你修改。输入名称，按 `Enter` 确认，再双击文件进入 Obsidian（笔记应用）。Markdown 是一种用纯文本写标题、列表等格式的标记语言，`.md` 是它常用的文件扩展名。

这里有两个独立的动作。**Windows 负责创建文件，默认应用负责打开文件。** 添加菜单不会自动启动 Obsidian，也不会把文件搬进某个 Vault（笔记库）。想让笔记归入已有库，可以直接在该库的文件夹里新建。

## 01　先试双击，再决定是否要改默认应用

找一份已有的 `.md` 文件双击。如果 Obsidian 已经显示这份笔记，直接进行下一步。本次实测的电脑已经选好了默认应用，配置过程中保留了原有打开方式。

- 要调整双击行为，在“设置 → 应用 → 默认应用”搜索 `.md`，选择 Obsidian。它会影响当前用户双击其他 `.md` 文件时的行为。想保留原编辑器，偶尔用 Obsidian 时可用“打开方式”。参考 [Microsoft 支持的默认应用设置说明](https://support.microsoft.com/zh-cn/windows/apps/change-default-apps-in-windows)。
- 要打开笔记库外的单独文件，[Obsidian 官方帮助](https://obsidian.md/help/manage-notes)列出的条件是桌面版 1.14 或更高版本以及最新安装程序。请分别核对应用版本和安装程序版本。测试时要看标签页是否显示目标笔记，仅看到应用窗口弹出还不能确认文件已打开。

## 02　找到文件类型，先导出备份

在开始菜单搜索 `regedit`，打开 Registry Editor（注册表编辑器）。只处理自己有权配置的账户。遇到权限提示时先确认当前操作身份，受管设备应遵循管理要求。

将下面整行粘到地址栏并按 `Enter`。卡片上把根项和相对路径分成了两行。

```text
HKEY_CURRENT_USER\Software\Classes\.md
```

`HKEY_CURRENT_USER` 表示当前用户。左侧像文件夹一样的节点叫“项”，右侧每一条设置叫“值”。选中 `.md`，看右侧 `(默认)` 的数据。本例读到 `md_auto_file`，它是这里引用的 ProgID（Programmatic Identifier，程序标识符），用来找文件类型的说明。每台电脑可能不同。

在 `Classes` 下，`.md` 和 `md_auto_file` 是同级项。下表是本例的对照，三行都以 `HKEY_CURRENT_USER\Software\Classes` 为起点。

| 位置 | 修改前 | 本例操作 |
| --- | --- | --- |
| `.md` 的 `(默认)` | `md_auto_file` | 只读，保留这个标识符 |
| `.md\ShellNew` | 尚不存在 | 在这里设置新建方式和图标 |
| `md_auto_file` 的 `(默认)` | 未设置 | 补上菜单显示名 `Obsidian Markdown 笔记` |

**先判断是否适用。** 如果 `.md` 或标识符缺失，找不到对应类型项，或这个类型由其他应用管理，请先查清关联。不要新造一个 `md_auto_file`，也不要改写 `.md` 的默认值来套用本例。若已有 `ShellNew`，先核对是否已有菜单或模板。尤其注意 `NullFile` 会让已有的 `Data`（预设数据）和 `FileName`（模板文件）失效。

**先留还原依据。** 分别选中 `.md` 和实际的文件类型项，选择“文件 → 导出”，各保存一份所选分支的备份。同时记下哪些项原先不存在、哪些值显示“数值未设置”。备份可能含个人路径，只在本地保管。参见 [Microsoft 的注册表备份与还原步骤](https://support.microsoft.com/en-us/windows/experience/backup-recovery/how-to-back-up-and-restore-the-registry-in-windows)。

### 可选的只读检查

在 PowerShell 中按需逐行运行。`HKCU` 是 `HKEY_CURRENT_USER`（当前用户）的简写，`HKCR` 是 `HKEY_CLASSES_ROOT`（类注册根项）的简写。后者把用户和计算机两处的注册信息合在一起显示，适合检查是否已有其他人或安装程序提供的配置。参见 [Microsoft Learn 对合并视图的说明](https://learn.microsoft.com/en-us/windows/win32/sysinfo/hkey-classes-root-key)。

```powershell
reg.exe query "HKCU\Software\Classes\.md" /ve
reg.exe query "HKCR\.md\ShellNew" /s
reg.exe query "HKCU\Software\Classes\md_auto_file" /ve
reg.exe query "HKCR\md_auto_file" /v FriendlyTypeName
reg.exe query "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.md\UserChoice" /v ProgId
```

- 第 3、4 行里的 `md_auto_file` 要换成第 1 行实查的标识符。若第 1 行查不到值，先停下核对文件关联。新增前第 2 行可能显示找不到项。没有友好名称或用户专属选择时，第 4、5 行也可能查不到值。
- `reg.exe query` 只读取注册表。`/ve` 查没有名称的默认值，`/v` 后跟单个值名，`/s` 连同下级项一起查。详见 [reg query 命令参考](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/reg-query)。
- 本例 `UserChoice`（用户选择）下的 `ProgId` 是 `Applications\Obsidian.exe`。它和 `.md` 下的 `md_auto_file` 可以不同。不要把两者互相替换，也不要直接改 `UserChoice`。双击行为以系统设置和实际打开结果为准。

## 03　在扩展名下面指定新建方式

确认当前用户和合并视图都没有相冲突的配置后，右键单击 `.md`，选“新建 → 项”，命名为 `ShellNew`（新建菜单配置）。选中这个子项，在右侧空白处选择“新建 → 字符串值”。本例的完整位置如下。

```text
HKEY_CURRENT_USER\Software\Classes\.md\ShellNew
```

| 值名称 | 数值数据 | 实际作用 |
| --- | --- | --- |
| `NullFile` | 完全留空 | 创建零字节文件。只填左侧的名称，右侧不输入空格、引号或“空”字 |
| `IconPath` | `<Obsidian.exe 完整路径>,0` | 可选。为菜单指定图标，末尾为英文逗号和索引 `0`，表示取第一个图标 |

两个值的类型都是 `REG_SZ`（Null-terminated String，以空字符结尾的字符串）。`ShellNew` 是左侧的项，`NullFile` 和 `IconPath` 是它右侧并列的两个值。`NullFile` 中间是两个小写字母 `l`。

找图标时，可以在任务管理器中右键正在运行的 Obsidian，选“打开文件所在的位置”。确认是 `Obsidian.exe`，复制它的完整路径。用实际路径替换整个尖括号占位符，去掉复制时带入的首尾引号，再接 `,0`。路径里的空格保留。如果不确定，可以暂时省略 `IconPath`，照样测试空文件创建。

[Microsoft Learn 的“新建”子菜单说明](https://learn.microsoft.com/en-us/windows/win32/shell/context-menu-handlers)列出了 `NullFile`、`FileName`、`Data` 和 `Command`（调用程序）等新建方式。本例只用 `NullFile` 创建文件。`IconPath` 是这次在 Windows 11 上验证过的图标设置，不负责启动程序。

## 04　给菜单补一个看得懂的名称

回到 `Classes`，找到第 2 步记下的同名文件类型项。下面是本例的路径，只在查询结果与本例一致时使用。

```text
HKEY_CURRENT_USER\Software\Classes\md_auto_file
```

本例该项原来没有显示名。双击右侧 `(默认)`，把数值数据填为 `Obsidian Markdown 笔记`。再次确认 `.md` 项自己的默认值仍然是 `md_auto_file`。保持 `shell\open\command`（打开命令）不变。

资源管理器可以从文件类型说明取得菜单文字。本次只添加新建配置后，菜单最初仍没有该项。补上类型说明并刷新后，菜单显示了预期名称。最终配置没有使用 `ItemName` 或 `MenuText`。在其他电脑上，已有的 `FriendlyTypeName`（友好类型名称）或应用自己的注册信息可能决定显示文字。更改共享的类型说明还可能影响其他地方的名称，有现成说明时请保留，先用原名验证。参见 [Microsoft Learn 对文件类型名称的解释](https://learn.microsoft.com/en-us/windows/win32/shell/fa-progids)。

### 同一做法的 PowerShell 示例

已经按上面步骤完成配置的读者可直接跳过。本段把本例的三处写入放在一起，便于看清每条设置的归属。请先完成备份。示例只适用于当前用户的 `.md` 明确指向 `md_auto_file`、对应类型项存在且没有说明、尚无新建配置的情形。运行前先启动 Obsidian，让脚本从运行中的程序读取图标路径。

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $classes = 'HKCU:\Software\Classes'
    $extension = Get-Item -LiteralPath "$classes\.md"
    if ($extension.GetValue('') -ne 'md_auto_file') {
        throw '文件类型与示例不同，请按实际情况核对。'
    }
    $type = Get-Item -LiteralPath "$classes\md_auto_file"
    $merged = Get-Item -LiteralPath 'Registry::HKEY_CLASSES_ROOT\md_auto_file'
    if ($merged.GetValueNames() -contains '' -or
        $merged.GetValueNames() -contains 'FriendlyTypeName') {
        throw '文件类型已有说明，请保留原值。'
    }
    $mdKey = 'Registry::HKEY_CLASSES_ROOT\.md'
    $children = Get-ChildItem -LiteralPath $mdKey
    if ((Test-Path -LiteralPath "$mdKey\ShellNew") -or
        ($children | Where-Object { $_.GetSubKeyNames() -contains 'ShellNew' })) {
        throw '已有新建配置，请先核对。'
    }
    $paths = @(Get-Process -Name Obsidian | Select-Object -ExpandProperty Path -Unique)
    if ($paths.Count -ne 1 -or !(Test-Path -LiteralPath $paths[0] -PathType Leaf)) {
        throw '无法确认唯一的 Obsidian 程序路径。'
    }
    $new = "$classes\.md\ShellNew"
    New-Item -Path $new | Out-Null
    New-ItemProperty -LiteralPath $new -Name NullFile -PropertyType String -Value '' | Out-Null
    New-ItemProperty -LiteralPath $new -Name IconPath -PropertyType String -Value ($paths[0] + ',0') | Out-Null
    Set-Item -LiteralPath $type.PSPath -Value 'Obsidian Markdown 笔记'
}
```

`& { … }` 在独立作用域内运行，`Stop` 让错误中止后续写入，已经完成的写入不会自动回滚。`GetValue('')` 读取未命名的默认值，`GetValueNames()` 用来区分未设置和已经存在的值。`-LiteralPath` 按原路径取项。`-ExpandProperty Path -Unique` 提取不重复的可执行文件路径，`-PathType Leaf` 检查路径是否对应文件。

`New-Item` 创建子项，`New-ItemProperty` 创建具名值。`-Name` 是名称，`-PropertyType String` 选择字符串，`-Value` 是要写入的数据。最后的 `Set-Item` 仅写类型项的默认值。`Out-Null` 隐藏成功时返回的对象。脚本不更改默认应用。运行后重新展开菜单并按下一节验证。详见 [PowerShell 注册表操作参考](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_registry_provider?view=powershell-7.5)。

## 05　用一篇空笔记验收

1. 关闭旧菜单，在可写文件夹的空白处右键，展开“新建”。本次在 Windows 11 默认菜单看到了“Obsidian Markdown 笔记”。
2. 点选后得到 `新建 Obsidian Markdown 笔记.md`。把文件名改为“右键新建验证”，按 `Enter`。实测文件是 `右键新建验证.md`，大小为 0 字节。若扩展名不可见，可在资源管理器选择“查看 → 显示 → 文件扩展名”，避免重复添加 `.md`。
3. 双击文件，在 Obsidian 标签页和编辑区核对名称。本次均显示“右键新建验证”。测试标签已关闭，临时空文件已清理。制作这组卡片时仅回读有关配置，未再次写入注册表。

### 哪一步没生效

| 现象 | 优先检查 |
| --- | --- |
| 只有“打开方式”，没看到“新建” | 点文件夹内的空白处，别右键单个文件 |
| 新建列表里找不到笔记 | 重新展开菜单，再到新窗口对照。核对 `.md` 前面的点、`ShellNew` 的位置、`NullFile` 是否为字符串值，以及文件类型是否有说明。也可对照“显示更多选项 → 新建” |
| 有入口但图标不对 | 检查程序是否移动、完整路径末尾是否有 `,0`，也可先不指定图标 |
| 能创建但双击进了其他程序 | 到“默认应用”核对 `.md`。若只在库外打开失败，检查 Obsidian 桌面版和安装程序版本 |
| 新文件不在笔记库里 | 新建位置就是右键所在的文件夹。需要归入笔记库时，在库内新建或自行移入 |

本次配置时还调用了 `SHChangeNotify`（通知 Windows 外壳发生变更），传入 `SHCNE_ASSOCCHANGED`（文件关联已变更）以提示系统刷新。菜单可能稍后才更新。无需为此手改缓存或强行结束资源管理器。参见 [Microsoft Learn 的变更通知说明](https://learn.microsoft.com/en-us/windows/win32/api/shlobj_core/nf-shlobj_core-shchangenotify)。

### 如何撤销

- 对照备份，确认 `.md\ShellNew` 整项是自己新增且后来没人再改过，才移除这个子项。若原先已有设置，只恢复本人改过的值。保留 `.md` 本身及其他子项。
- 将类型项的 `(默认)` 恢复到原状态。本例原先是“数值未设置”，应只删除新增的默认值数据，保留 `md_auto_file` 项和它的打开命令。导入旧备份不会自动清除后来新增的所有值。
- 如果另行改过默认应用，在 Windows 设置中选回原应用。撤销菜单不会删除已经建好的笔记。

## 图片与视频

| 卡片 | 手机阅读重点 |
| --- | --- |
| [01-new-note.png](01-new-note.png) | 在当前文件夹创建笔记，双击交给默认应用 |
| [02-find-file-type.png](02-find-file-type.png) | 查 `.md` 的默认值，备份相关注册表项 |
| [03-shellnew-values.png](03-shellnew-values.png) | 区分空文件设置与可选图标 |
| [04-menu-label.png](04-menu-label.png) | 找到类型项，补上显示名 |
| [05-verify-note.png](05-verify-note.png) | 核对入口、中文名称、扩展名与实际打开的文件 |

[发布文案](Content.md)对应五张卡片。使用内置 `image_gen` 生成，逐张复核了中文、英文、文件扩展名和注册表路径。第 2 张修正了点号间距及反斜杠数量，最终五张均为 1086 × 1448、3:4 竖图。完整提示词和输入图用途见[绘图记录](PROMPTS.md)。

[无声短视频](shorts.mp4)按文件名顺序每张显示 4 秒，共 20 秒。用 `ffprobe` 核对单条 H.264 High 视频流，1080 × 1920、每秒 30 帧、600 帧，像素格式 `yuv420p`，色彩空间、原色、传递特性均为 `bt709`，范围 `tv`（有限范围），无音轨。抽查第 2、6、10、14、18 秒画面，标题、正文和底栏完整。

从仓库根目录可重建视频。`--overwrite` 替换本目录的视频，`-v error` 只输出错误信息，`-count_frames` 实际计帧，`-show_streams` 和 `-show_format` 分别显示媒体流和容器参数。

```powershell
.\card-video-generator\dist\knowcraft-video.exe assets/00107_20261224_01_obsidian-markdown-shellnew-cards --overwrite
ffprobe -v error -count_frames -show_streams -show_format assets/00107_20261224_01_obsidian-markdown-shellnew-cards/shorts.mp4
```

**复现边界。** 实测覆盖一台 Windows 11 电脑的默认右键菜单、创建空文件、中文重命名及双击打开。公开示例的 PowerShell 代码通过了语法检查。用模拟对象验证了正常配置和六种停止写入的情况，包括类型不符、已有直接或嵌套的新建项、已有默认说明或友好名称、程序路径无效。未在另一台电脑实际写入。其他环境仍需人工确认文件类型、已有模板和类型名称、图标路径、写入权限及 Obsidian 对库外文件的支持。
