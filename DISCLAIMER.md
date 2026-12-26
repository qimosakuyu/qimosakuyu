# 免责声明与合规边界 / Disclaimer & Compliance Notice

本文件为 [qimosakuyu](https://github.com/qimosakuyu) 旗下开源外设工具、固件研究脚本及游戏配置助手的统一免责声明母版。各子仓库具体许可条款以对应仓库根目录下的 LICENSE 文件为准。

## 1. 独立项目与商标声明 / Non-Affiliation & Trademarks
- 所有仓库均为社区维护的独立项目，与 Razer Inc.、Valve Corporation、Electronic Arts Inc.、Respawn Entertainment 及其他软硬件厂商无官方隶属、授权、赞助或背书关系。
- 文中提及的品牌名、型号及 USB VID/PID 仅用于说明硬件或软件兼容性（指示性合理使用），商标权归各自权利人所有。

## 2. 零专有二进制再分发 / No Proprietary Binaries
- 本系列仓库不包含、不托管、亦不再分发任何受版权保护的官方闭源驱动、原厂固件镜像或第三方专有二进制文件。
- 固件工具仓仅提供自主编写的分析说明与补丁脚本，用户须自行从合法渠道获取原厂文件并在本地使用。

## 3. 按原样提供与硬件安全红线 / AS-IS & Hardware Safety Redline
- 所有软件与脚本均依据各自仓库的 LICENSE 按“原样（AS-IS）”提供，不附带任何明示或默示担保。
- 底层 HID 写入或固件刷写存在设备异常、保修失效或变砖风险；刷前请务必核对精确型号与 USB PID、校验 SHA-256 并备好原厂回滚包，一切风险由用户自担。

## 4. 技术边界与反作弊责任 / Technical Boundaries & Anti-Cheat
- **外设轻驱动（RazerConfig / ViperConfig / ViperV4ProConfig）**：仅用户态 HID/WinUSB 读写配置，零内核驱动、零进程注入/内存读写、零宏或自动化；建议写入板载后完全退出再启动竞技游戏。
- **游戏配置与视觉助手（Starlight-FPS-Hub）**：仅本地公开配置编辑与纯视觉叠加，零内存读写、零进程注入。
- 本系列项目未获 EAC / VAC / Vanguard / FACEIT AC 等白名单认证，不作“防封”承诺；游戏条款与赛事合规由用户自负。

## 5. 第三方外链中立 / Third-Party Links Neutrality
- 社区 Mod 或外部链接仅作索引，不托管、不镜像第三方文件，版权归原作者所有；下载前请自行核验来源与文件安全。

## 6. 非商用许可与防骗提示 / Non-Commercial License & Anti-Scam
- 本系列仓库均采用非商用许可协议（详见各仓库根目录 LICENSE：仅限个人非商业使用，严禁商用、付费倒卖或去署名原样搬运）。
- 完整源码与官方发布包均在 GitHub 免费获取。二手平台上的付费链接均非官方渠道，作者不提供付费服务或售后；第三方文件无法保证未被篡改，风险与损失自担。

## 7. 权利人沟通与移除通道 / Rights-Holder Contact
- 如任何厂商或原作者对内容或收录链接有异议，请前往对应仓库 GitHub Issues 或 [总索引 Issues](https://github.com/qimosakuyu/qimosakuyu/issues) 提交说明与权属依据，核实后将在合理期限（通常 24–48 小时）内及时更正或移除。
