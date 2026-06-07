# MACMIAO-TOOL
帮助更好的玩转mac电脑

## 使用教程（合并自 MACMIAO-教程.md）

**Mac喵助手 v1.0.43 使用教程**

- **概述**: 该文档基于用户提供的产品说明整理，面向 macOS 14 及以上，支持 Intel 与 Apple Silicon（M1-M5）。本版本为 v1.0.43（初版），功能丰富但可能存在若干 bug。

**系统要求**
- macOS 14 及以上
- 支持 Intel 与 Apple Silicon（M1/M2/M3/M4/M5）

**安装与首次运行**
- 下载 `.dmg` 或 `.pkg`，双击安装并按提示操作。
- 首次运行请在“系统设置 → 隐私与安全”中授予必要权限（辅助功能、完全磁盘访问、屏幕录制等）。

**主要功能与快速使用**
- 启动台增强：在“启动台”模块搜索应用，调整启动台自动隐藏延迟。适合快速找到本地应用。
- 打开任何来源 / 自签：允许安装非 App Store 应用并解决弹窗（按提示操作，风险自负）。
- 界面增强：一键显示隐藏文件、路径栏、状态栏等 Finder 设置。
- 磁盘管理：图形化展示磁盘占用、清理大文件、卸载应用、空间优化。谨慎使用清理功能并先备份重要数据。
- 图床：将图片上传为外链，一键复制分享链接。
- 图压：批量压缩图片以减小体积（可选画质/压缩等级）。
- 短链接：一键将长链接缩短并复制到剪贴板。
- 视频解析与下载：粘贴视频链接后选择清晰度下载（对 B 站支持最好），支持转 mp3 与获取封面。若在线解析失败，可尝试插件版或备用方案。
- 视频号与视频号下载：提供两种解析方案（在线与插件），支持多格式下载。
- 上班摸鱼（伪装升级）：在屏幕显示伪装升级界面，用于短时间伪装（注意合规与职业风险）。
- 吱一声（活着么）：定期自动发送邮件或提醒给指定联系人，记录“是否在线/活着”。
- 悬浮窗（系统监控）：实时显示内存、网络、CPU 等信息（适合游戏或监控场景）。

**常见设置建议**
- 重要操作前请先备份：使用 Time Machine 或其他备份工具。
- 权限问题：若功能无法启用，检查“隐私与安全”权限并重启应用或系统。
- 网络问题：视频解析/图床功能依赖网络与解析接口，解析失败时可重试或切换网络。

**常见故障与排错**
- 功能无法启动：确认已授予权限并重启；必要时重装或查看日志。
- 视频解析失败：更换解析方案、更新到最新版本或使用插件版。
- 清理误删文件：立即停止写盘并尝试从备份恢复（Time Machine）。
- 重启 Dock（解决启动台/程序坞问题）：在 Terminal 中执行 `killall Dock`。

**安全与合规提醒**
- 部分功能（自签、去水印、视频下载）可能涉及版权或系统安全限制，请在合法合规前提下使用，尊重第三方版权与隐私。

**反馈与赞助**
- 当前版本为作者初版，欢迎提交 bug 与功能建议。赞助可获得设备密钥与专属支持。

**结语**
- 如需我把其中某一模块（例如“磁盘管理”或“视频解析”）扩展为更详细的分步教程或截图说明，请回复说明模块名称，我会继续完善。

---
文档来源：合并自 [MACMIAO-教程.md](MACMIAO-教程.md)。

## 软件截图

下面为软件的功能与界面截图预览：

<div align="center">

[![主界面](images/thumbs/8eb32d9bly1id9js08zg2j20x80m2ac5.jpg)](images/8eb32d9bly1id9js08zg2j20x80m2ac5.jpg)

**主界面：** 软件主导航与常用功能入口。

[![视频解析示例](images/thumbs/8eb32d9bly1idlfo25m4uj21yq1a2kjl.jpg)](images/8eb32d9bly1idlfo25m4uj21yq1a2kjl.jpg)

**视频解析：** 支持粘贴链接解析并下载（对 B 站支持良好）。

[![视频解析方案图](images/thumbs/8eb32d9bly1idlfpjzfmxj22bg1j4qv6.jpg)](images/8eb32d9bly1idlfpjzfmxj22bg1j4qv6.jpg)

**解析方案说明图。**

[![吱一声功能](images/thumbs/8eb32d9bly1idovavxv17j21wy184hdt.jpg)](images/8eb32d9bly1idovavxv17j21wy184hdt.jpg)

**吱一声：** 定期发消息/邮件检测对方是否在线。

[![吱一声界面2](images/thumbs/8eb32d9bly1idovbh4zqvj21v018akjl.jpg)](images/8eb32d9bly1idovbh4zqvj21v018akjl.jpg)

**吱一声界面示例。**

[![摸鱼伪装](images/thumbs/8eb32d9bly1idovbrlnebj21v218me81.jpg)](images/8eb32d9bly1idovbrlnebj21v218me81.jpg)

**上班摸鱼（伪装升级）：** 屏幕伪装示例（请合理使用）。

[![打开任何来源](images/thumbs/8eb32d9bly1idgfi94gncj221q1eq1ky.jpg)](images/8eb32d9bly1idgfi94gncj221q1eq1ky.jpg)

**打开任何来源：** 解决来源限制与自签名相关操作。

[![启动台功能](images/thumbs/8eb32d9bly1idgfjq2l4uj220g1d0qv5.jpg)](images/8eb32d9bly1idgfjq2l4uj220g1d0qv5.jpg)

**启动台增强：** 快速查找本地 App 与调整隐藏延迟。

[![图床/图压](images/thumbs/8eb32d9bly1idgfklaguij21zs1dykjl.jpg)](images/8eb32d9bly1idgfklaguij21zs1dykjl.jpg)

**图床 / 图压：** 一键上传与压缩图片。

[![短链接功能](images/thumbs/8eb32d9bly1idgflcluexj220u1d4qv5.jpg)](images/8eb32d9bly1idgflcluexj220u1d4qv5.jpg)

**短链接：** 将长链接一键缩短复制分享。

[![暗号功能](images/thumbs/8eb32d9bly1idgflz1w7cj220w1dmnpd.jpg)](images/8eb32d9bly1idgflz1w7cj220w1dmnpd.jpg)

**暗号功能（内部）：** 支持多种加密/解密方式（内部人专享）。

[![程序坞单应用模式](images/thumbs/8eb32d9bly1idgfp2j3ttj22001cinpd.jpg)](images/8eb32d9bly1idgfp2j3ttj22001cinpd.jpg)

**程序坞：** 单应用模式展示。

[![视频下载界面](images/thumbs/8eb32d9bly1idgfpn5fvej21z01ewhdt.jpg)](images/8eb32d9bly1idgfpn5fvej21z01ewhdt.jpg)

**视频下载：** 下载设置与格式选择界面。

[![系统信息](images/thumbs/8eb32d9bly1idgfqxm6h3j222y1d4qv5.jpg)](images/8eb32d9bly1idgfqxm6h3j222y1d4qv5.jpg)

**系统信息：** 一键查看并分享电脑配置信息。

[![高级工具](images/thumbs/8eb32d9bly1idgfrcjlfxj223m1ewhdt.jpg)](images/8eb32d9bly1idgfrcjlfxj223m1ewhdt.jpg)

**高级工具：** 系统级隐藏功能与更多设置。

[![悬浮窗示例](images/thumbs/8eb32d9bly1idgfsg50s8j22ck1bkqv5.jpg)](images/8eb32d9bly1idgfsg50s8j22ck1bkqv5.jpg)

**悬浮窗：** 实时监控内存/CPU/网速等。

[![磁盘工具](images/thumbs/8eb32d9bly1idgftb0ccnj21za1csb29.jpg)](images/8eb32d9bly1idgftb0ccnj21za1csb29.jpg)

**磁盘工具：** 可视化磁盘占用与清理建议（谨慎使用）。

[![会员激活](images/thumbs/8eb32d9bly1idgfu2ldnvj220k1duqv5.jpg)](images/8eb32d9bly1idgfu2ldnvj220k1duqv5.jpg)

**会员激活：** 输入激活码与管理授权设备。

[![关于与赞赏](images/thumbs/8eb32d9bly1idgfugzjp0j22361e8u0x.jpg)](images/8eb32d9bly1idgfugzjp0j22361e8u0x.jpg)

**关于与赞赏：** 开发者信息与赞助入口。

[![更多截图](images/thumbs/8eb32d9bly1idgfuozqbij22061e0e81.jpg)](images/8eb32d9bly1idgfuozqbij22061e0e81.jpg)

**额外截图集。**

</div>

