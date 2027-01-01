# vovoBox 主插件分发

主插件 **1.7.7**，配合 **vovoBox 1.1.5 或更新版本**使用。

- [下载主插件 ZIP（推荐）](https://github.com/rixi-zs/vovoBox-Plugins/releases/download/main-plugin-v1.7.7/vovoBox-MainPlugin-1.7.7.zip)
- [主插件 1.7.7 附件与 SHA-256 校验](https://github.com/rixi-zs/vovoBox-Plugins/releases/tag/main-plugin-v1.7.7)
- [启动器下载](https://github.com/rixi-zs/vovoBox-Updates)

## 本次修复

- 普通解帧与四挡帧率更新接回实际安装的回调，修复更新逻辑漏接；开关、快捷键、帧率及预设规则不变。
- 请搭配启动器 1.1.5：注入器已修复线程退出时 TLS 原状态未恢复的问题，超时后不会在同一进程二次加载。
- 修复逻辑在本机完成手动映射验证，并经用户确认普通解帧可用；完整游戏内功能验收未执行。

## 启动器内安装

[vovoBox 1.1.7](https://github.com/rixi-zs/vovoBox-Updates/releases/tag/desktop-test-v1.1.7) 起可在插件管理点击“获取插件”，直接选择、下载和安装。更新保留已有 config.ini，新装不自动启用；支持取消、失败回滚和中断恢复。游戏运行时只下载，退出后再安装。

在线目录：[catalog.json](https://github.com/rixi-zs/vovoBox-Plugins/releases/download/plugin-catalog-v1/catalog.json) 与 [catalog.sig](https://github.com/rixi-zs/vovoBox-Plugins/releases/download/plugin-catalog-v1/catalog.sig)，首次发布修订号 r2，需由启动器验证发布者签名，勿自行修改清单。主插件 1.7.7 的原 DLL、配置、ZIP 和校验文件不变。

## 启动器 1.1.9 说明

[vovoBox 1.1.9](https://github.com/rixi-zs/vovoBox-Updates/releases/tag/desktop-test-v1.1.9) 汇总启动超时与重试、安装后启动交接、数字输入与横排箭头、注入方式局部刷新，以及国服／国际服差异快切。快切不等于完整资源校验，详见[程序分发说明](https://github.com/rixi-zs/vovoBox-Updates)。

以上属于启动器更新，不更改主插件二进制、配置模板、启用规则或插件版本。本仓库主插件仍为 **1.7.7**，原 DLL、ZIP、校验文件及 r2 在线签名目录保持不变，已有同版插件无需重复替换。

## 启动器 1.3.0

[下载启动器 1.3.0](https://github.com/rixi-zs/vovoBox-Updates/releases/tag/desktop-test-v1.3.0)。本次更新祈愿分析、界面过渡与启动加载页，不修改主插件。继续使用 1.7.7，原 DLL、配置模板、ZIP、校验文件与在线目录保持不变，无需重复替换已有同版插件。

## 启动器 1.3.1

[下载启动器 1.3.1](https://github.com/rixi-zs/vovoBox-Updates/releases/tag/desktop-test-v1.3.1)。本次放大悬浮窗、调整默认快捷键为「· / ~」、增加展开收起动效并修复设置开关显示。已有自定义快捷键保留。主插件继续使用 **1.7.7**，原 DLL、配置模板、ZIP、校验文件及签名目录不变，无需重复替换。完整游戏内验收未执行。

## 启动器 1.3.2

[下载启动器 1.3.2](https://github.com/rixi-zs/vovoBox-Updates/releases/tag/desktop-test-v1.3.2)。本次优化切服下载与缓存、新增切服残留扫描和确认清理，并调整祈愿分析布局与数据更新流程。主插件继续使用 **1.7.7**，原 DLL、配置模板、ZIP、校验文件及签名目录不变，无需重复替换。完整游戏内验收未执行。

## 启动器 1.4.0

[下载启动器 1.4.0](https://github.com/rixi-zs/vovoBox-Updates/releases/tag/desktop-test-v1.4.0)。本次新增独立头像工坊、128/512 双尺寸图片裁剪与 PNG 导出，集成配套头像组件及许可。头像组件单独打包在启动器中，主插件继续使用 **1.7.7**；原 DLL、配置模板、ZIP、校验文件及签名目录不变。实际游戏内头像注入与恢复未验收。

## 启动器 1.4.1

[下载启动器 1.4.1](https://github.com/rixi-zs/vovoBox-Updates/releases/tag/desktop-test-v1.4.1)。头像工坊加入 30 秒自动停止、可中断流程、主题跟随与返回键，并定稿入口及布局。本次不修改原生头像组件或主插件，主插件仍为 **1.7.7**；原 DLL、配置模板、ZIP、校验文件与签名目录不变。真实游戏内注入、窗口切换与恢复未验收。

## 启动器 1.4.2

[下载启动器 1.4.2](https://github.com/rixi-zs/vovoBox-Updates/releases/tag/desktop-test-v1.4.2)。本次优化悬浮窗数字键盘、拖动和过渡，增加可关闭的边缘吸附、惯性滑动与闲置淡化。主插件仍为 **1.7.7**，原 DLL、配置模板、ZIP、校验文件与签名目录不变；头像原生组件也保持不变。真实游戏独占全屏交互未验收。

## 启动器 1.4.3

本分发仓库当前为私有，下载附件需要已有仓库访问权限；匿名下载和免登录更新暂不可用。

[下载启动器 1.4.3](https://github.com/rixi-zs/vovoBox-Updates/releases/tag/desktop-test-v1.4.3)。本次优化跨区切服自适应并发、断点续传、下载合并流水线及进度统计，调整悬浮窗快捷键兜底和启动归属。主插件仍为 **1.7.7**，原 DLL、配置模板、ZIP、校验文件及签名目录不变；头像原生组件保持不变。真实网络切服测速和实际游戏验收未执行。

## 手动安装

退出游戏，将 ZIP 内的 `Plugins/主插件` 文件夹放到启动器的 `Plugins` 下；启用目录切换时，放到当前选择的插件目录。DLL 名称为 `YsFpsUnlock.dll`，配置为同目录 `config.ini`。已有配置先备份并按需合并，不要直接覆盖个人设置。无需自动安装或启用插件。

普通帧率模板为 151，四挡为 F8/F7/F6/F11 → 60/90/120/144，切帧总开关默认关闭。1.7.7 支持四挡独立开关。当前主插件未接入常驻启停接口，启用和停用需重启游戏；不支持强行卸载。

## 文件与校验

Release 提供 DLL、配套 config.ini、ZIP、SHA256SUMS.txt 四个附件。下载后在同一目录用 PowerShell `Get-FileHash .\vovoBox-MainPlugin-1.7.7.zip -Algorithm SHA256` 与校验文件比对。ZIP 内保留原许可证及原有源码入口。

本公开仓库只保存分发说明和原始许可证，不包含主插件源码。对应源码入口保持现状：[vovoBox v1.1.5 / native/MainPlugin](https://github.com/rixi-zs/vovoBox/tree/v1.1.5/native/MainPlugin)，该仓库目前为私有，访问需要现有权限。GitHub 自动生成的 Source code 压缩包只含本分发仓库说明和许可证，不是插件项目源码。

原项目的版权与 AGPL-3.0 许可证保留在 `LICENSE` 中。该版本为预发布；完整游戏内验收未执行。