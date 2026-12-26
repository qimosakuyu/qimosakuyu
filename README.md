# Hi, I'm qimosakuyu 👋

轻量级雷蛇鼠标纯 C 原生驱动、离线固件研究工具箱与 FPS 竞技辅助工具。  
Lightweight pure-C native Win32 drivers for Razer gaming mice, offline firmware unlock toolkits, and FPS utilities.

> **新手先看这一句 / Quick Start for New Users**  
> **普通玩家不需要刷固件！** 直接下载对应驱动，原厂固件开箱即用（DPI / 回报率 / LOD / 休眠 / 按键映射全支持）。  
> 只有想解锁传感器底层高帧率、防休眠或实验性硬件帧同步的进阶玩家，才需要按下方型号进入对应固件仓在本地离线合成固件。

---

## 1. 先选电脑端驱动（只有 2 个主力驱动） / Step 1: Pick Your Driver

| 适用鼠标 / Target Mice | 推荐驱动 / Driver | 说明 / Notes |
|---|---|---|
| **雷蛇全系主流鼠标与接收器（共覆盖 91 个已知硬件 PID）**，含毒蝰 V3 Pro / V2 Pro / Mini SE / 终极版 / 8K、炼狱蝰蛇 V4 Pro / V3 Pro / V3 有线 / V3 极速版 / V2 等 | **[RazerConfig](https://github.com/qimosakuyu/RazerConfig)** | 纯 C 单文件免安装，原厂固件开箱即用；刷入对应解锁固件后自动开放该芯片支持的底层寄存器项。 |
| **毒蝰 V4 Pro**（有线 `0x00E5` / 无线 `0x00E6`，Focus Pro 50K Gen-3） | **[ViperV4ProConfig](https://github.com/qimosakuyu/ViperV4ProConfig)** | 专版纯 C 驱动（完整保留原作者 `Qiye-Theideamaker & loannes` 协议），支持 4 档大白话手感预设、16K 锁相 / 自由异步与板载 Flash 持久化。 |
| 毒蝰 V3 Pro（**旧版单机型，仅维护修补，新用户优先选 RazerConfig**） | [ViperConfig](https://github.com/qimosakuyu/ViperConfig) | 早期单机型版本（未归档，仅作安全/兼容修补）；毒蝰 V3 Pro 新用户请优先使用上方主力的 **RazerConfig**。 |

---

## 2. 进阶：按鼠标型号找离线固件解锁仓 / Step 2: Model-Specific Offline Firmware Toolkits

> **重要说明 / Important**：所有固件仓库均严格遵循**零厂商专有文件分发原则**，**Releases 中只放校验文件，不提供现成 EXE**。请进入对应型号仓库，自备雷蛇官方原版升级器，按首页 3 步命令在自己电脑上离线合成解锁包与回滚包。

### Focus Pro 50K Gen-3
| 鼠标型号 | 硬件 PID（有线 / 无线） | 固件仓库 | 核心能力 |
|---|---|---|---|
| **毒蝰 V4 Pro** (Viper V4 Pro) | `00E5` / `00E6` | **[ViperV4ProFirmwareTools](https://github.com/qimosakuyu/ViperV4ProFirmwareTools)** | `0B:86` 实时通道 + `Block_A102` 板载掉电持久化 + 16K 锁相 / 自由异步（衍生自 `Qiye-Theideamaker & loannes`） |

### PAW3950 (Focus Pro 30K / 35K / 45K)
| 鼠标型号 | 硬件 PID（有线 / 无线） | 固件仓库 | 核心能力 |
|---|---|---|---|
| **毒蝰 V3 Pro** (Viper V3 Pro) | `00C0` / `00C1` | **[ViperV3ProFirmwareTools](https://github.com/qimosakuyu/ViperV3ProFirmwareTools)** | 解锁 8 项 PAW3950 底层调参 + **实验性硬件 Frame Sync 帧同步**（`v1.17.00-r3c`） |
| **毒蝰 V2 Pro** (Viper V2 Pro) | `00A5` / `00A6` | **[ViperV2ProFirmwareTools](https://github.com/qimosakuyu/ViperV2ProFirmwareTools)** | 解锁 8 项 PAW3950 底层调参（8 档帧率/落地响应/死区/平滑等）+ RAM 16 槽重放 + 实验性硬件帧同步构建器（断电恢复原厂，帧同步尚未真机验收） |
| **毒蝰 Mini SE** (Viper Mini SE) | `009E` / `009F` | **[ViperMiniSEFirmwareTools](https://github.com/qimosakuyu/ViperMiniSEFirmwareTools)** | 解锁 8 项 PAW3950 底层调参（8 档帧率/落地响应/死区/平滑等）+ RAM 16 槽重放 + 实验性硬件帧同步构建器（断电恢复原厂，帧同步尚未真机验收） |
| **炼狱蝰蛇 V3 Pro** (DeathAdder V3 Pro) | `00B6` / `00B7`（原装）<br>`00C2` / `00C3`（Alt USB / 8K 接收器） | **[DeathAdderV3ProFirmwareTools](https://github.com/qimosakuyu/DeathAdderV3ProFirmwareTools)** | 解锁 8 项 PAW3950 底层调参（8 档帧率/落地响应/死区/平滑等）+ RAM 16 槽重放 + 实验性硬件帧同步构建器（断电恢复原厂，帧同步尚未真机验收） |
| **炼狱蝰蛇 V3 有线** (DeathAdder V3 Wired) | `00B2`（纯有线 8K） | **[DeathAdderV3WiredFirmwareTools](https://github.com/qimosakuyu/DeathAdderV3WiredFirmwareTools)** | 开机默认锁 20,000 FPS & 关 Motion Sync + 解锁 8 项 PAW3950 调参 + RAM 16 槽挂起唤醒重放（不含帧同步） |
| **炼狱蝰蛇 V4 Pro** (DeathAdder V4 Pro) | `00BE` / `00BF` | **[DeathAdderV4ProFirmwareTools](https://github.com/qimosakuyu/DeathAdderV4ProFirmwareTools)** | SUIT `#radio` 离线阈值补丁与回滚校验工具（**暂不含 `0B:86` 实时 SPI 调参与帧同步**） |

### PAW3399 (Focus+ 20K) & Focus X 26K
| 鼠标型号 | 硬件 PID（有线 / 无线） | 固件仓库 | 核心能力（RazerConfig 白名单实证） |
|---|---|---|---|
| **毒蝰终极版** (Viper Ultimate) | `007A` / `007B` | **[ViperUltimateFirmwareTools](https://github.com/qimosakuyu/ViperUltimateFirmwareTools)** | 3 项原生解锁：扫描帧率 2 档 (`07:42`) + Motion Sync (`0D:48`) + 防休眠 (`00:40`) + RAM 16 槽重放（最高 1000Hz） |
| **毒蝰 8KHz** (Viper 8KHz) | `0091`（纯有线 8K） | **[Viper8KFirmwareTools](https://github.com/qimosakuyu/Viper8KFirmwareTools)** | 3 项原生解锁：扫描帧率 2 档 (`07:42`) + Motion Sync (`0D:48`) + 防休眠 (`00:40`) + RAM 16 槽重放 |
| **炼狱蝰蛇 V2 Pro** (DeathAdder V2 Pro) | `007C` / `007D` | **[DeathAdderV2ProFirmwareTools](https://github.com/qimosakuyu/DeathAdderV2ProFirmwareTools)** | 3 项原生解锁：扫描帧率 2 档 (`07:42`) + Motion Sync (`0D:48`) + 防休眠 (`00:40`) + RAM 16 槽重放（最高 1000Hz） |
| **炼狱蝰蛇 V2 有线** (DeathAdder V2 Wired) | `0084`（纯有线 1K） | **[DeathAdderV2WiredFirmwareTools](https://github.com/qimosakuyu/DeathAdderV2WiredFirmwareTools)** | 3 项原生解锁：扫描帧率 2 档 (`07:42`) + Motion Sync (`0D:48`) + 防休眠 (`00:40`) + RAM 16 槽重放 |
| **炼狱蝰蛇 V3 极速版** (DeathAdder V3 HyperSpeed) | `00C4` / `00C5` | **[DeathAdderV3HyperSpeedFirmwareTools](https://github.com/qimosakuyu/DeathAdderV3HyperSpeedFirmwareTools)** | 2 项原生解锁：Focus X 26K 扫描帧率 2 档 (`07:42`/`06:62`) + 防休眠 (`00:40`) + RAM 16 槽重放（不含 Motion Sync） |

### PMW3389
| 鼠标型号 | 硬件 PID | 固件仓库 | 核心能力 |
|---|---|---|---|
| **毒蝰有线版** (Viper Wired) | `0078`（纯有线 1K） | **[ViperWiredFirmwareTools](https://github.com/qimosakuyu/ViperWiredFirmwareTools)** | 4 项底层解锁：硬件角度旋转微调 (±30°) + 防休眠 + 直线修正 + 静默高度 (LOD)（实验性，RAM 仅限当前会话） |

---

## 3. 其他工具 / Other Utilities

- **[Starlight-FPS-Hub](https://github.com/qimosakuyu/Starlight-FPS-Hub)**：轻量级本地优先 Windows FPS 配置与社区服工作台（支持 CS2 社区服/Mod 管理与 Apex Legends 参数/拉伸分辨率联动）。

---

## 4. 开源协议与底线 / License & Notice

- **15 个原创工具仓库**均采用 **自定义非商用与实质二次开发协议**（`Non-Commercial Personal Use & Substantive Derivative License`）：欢迎个人免费自用、学习、改自己喜欢的 UI、优化底层逻辑；**严禁任何商业倒卖/收费代刷，严禁原样搬运或换皮重发**（公开发布衍生版须包含实质原创改动并保留署名；此前曾以 MIT 发布的早期历史版本/提交仍按当时协议有效，新协议不具追溯力）。
- **2 个毒蝰 V4 Pro 上游衍生仓库**（`ViperV4ProConfig`、`ViperV4ProFirmwareTools`）完整保留原作者 `Qiye-Theideamaker & loannes` 的非商用、禁止转载与署名协议。
- 所有固件工具均与 Razer Inc. 无任何隶属或授权关系；修改/刷写固件风险自担，切勿拿唯一主力鼠标盲刷未经真机验证的实验版本。

<!-- LEGAL-NOTICE:START -->
## 免责声明与合规边界 / Disclaimer
- 所有仓库均为独立社区项目，与 Razer、Valve、EA 等厂商无关联，不含官方闭源固件或第三方二进制；均依据各仓 LICENSE（非商用许可）按原样（AS-IS）提供。
- 完整源码与发布包均在 GitHub 免费获取，严禁商用及二手平台付费倒卖搬运；权利人异议请提交 [GitHub Issues](https://github.com/qimosakuyu/qimosakuyu/issues) 核实处理。
- 完整条款见统一母版：[DISCLAIMER.md](https://github.com/qimosakuyu/qimosakuyu/blob/main/DISCLAIMER.md)。
<!-- LEGAL-NOTICE:END -->
