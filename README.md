# vovoBox 主插件分发

主插件 **1.7.6**，配合 **vovoBox 1.1.3 或更新版本**使用。

- [下载主插件 ZIP（推荐）](https://github.com/rixi-zs/vovoBox-Plugins/releases/download/main-plugin-v1.7.6/vovoBox-MainPlugin-1.7.6.zip)
- [主插件 1.7.6 附件与 SHA-256 校验](https://github.com/rixi-zs/vovoBox-Plugins/releases/tag/main-plugin-v1.7.6)
- [启动器下载](https://github.com/rixi-zs/vovoBox-Updates)

## 安装

退出游戏，将 ZIP 内的 `Plugins/主插件` 文件夹放到启动器的 `Plugins` 下；启用目录切换时，放到当前选择的插件目录。DLL 名称为 `YsFpsUnlock.dll`，配置为同目录 `config.ini`。已有配置先备份并按需合并，不要直接覆盖个人设置。无需自动安装或启用插件。

普通帧率模板为 151，四挡为 F8/F7/F6/F11 → 60/90/120/144，切帧总开关默认关闭。1.7.6 支持四挡独立开关。当前主插件未接入常驻启停接口，启用和停用需重启游戏；不支持强行卸载。

## 文件与校验

Release 提供 DLL、配套 config.ini、ZIP、SHA256SUMS.txt 四个附件。下载后在同一目录用 PowerShell `Get-FileHash .\vovoBox-MainPlugin-1.7.6.zip -Algorithm SHA256` 与校验文件比对。ZIP 内保留原许可证及原有源码入口。

本公开仓库只保存分发说明和原始许可证，不包含主插件源码。对应源码入口保持现状：[vovoBox v1.1.3 / native/MainPlugin](https://github.com/rixi-zs/vovoBox/tree/v1.1.3/native/MainPlugin)，该仓库目前为私有，访问需要现有权限。GitHub 自动生成的 Source code 压缩包只含本分发仓库说明和许可证，不是插件项目源码。

原项目的版权与 AGPL-3.0 许可证保留在 `LICENSE` 中。该版本为预发布；完整游戏内验收未执行。