# 右键新建 Obsidian 笔记

Windows 11 配好后，在文件夹空白处右键，点“新建 → Obsidian Markdown 笔记”。要双击打开，先在“设置 → 应用 → 默认应用”里为 `.md` 选择 Obsidian。

**先查再改。** 用 `regedit` 打开注册表编辑器，找到当前用户的 `HKEY_CURRENT_USER\Software\Classes\.md`。记下“(默认)”的值，先导出要改的项。路径或默认值缺失时别照搬。

**加入口。** 在 `.md` 下新建 `ShellNew` 子项，在里面新建字符串值 `NullFile`，数据留空。想指定图标，可再建字符串值 `IconPath`，填 `Obsidian.exe` 的实际完整路径，末尾加 `,0`。已有配置别覆盖。

**写菜单名。** 本例查到 `md_auto_file`，就在 `.md` 旁找到这个同名项，把未设置的默认值填成“Obsidian Markdown 笔记”。保留 `.md` 原值。

**验收。** 新建空文件，用中文命名，确认后缀仍是 `.md`，再双击核对笔记。打开库外文件需桌面版 1.14 或更高版本及最新安装程序。
