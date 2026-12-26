<p align="center">
  <img src="../assets/im.png" alt="IM.codes Logo" width="64" />
</p>

<h1 align="center">AIKVM / AIKVM.net</h1>

<p align="center">
  <strong>为人类与 AI 编程代理打造的 BIOS 级 IP-KVM —— 整套成本约 ¥100（~$15）</strong>
</p>

<p align="center">
  <a href="https://aikvm.net"><img src="https://img.shields.io/badge/Official-AIKVM.net-0ea5e9?style=flat-square" alt="AIKVM.net" /></a>
  <a href="https://im.codes"><img src="https://img.shields.io/badge/Powered%20by-IM.codes-38bdf8?style=flat-square" alt="Powered by IM.codes" /></a>
  <a href="https://github.com/im4codes/imcodes"><img src="https://img.shields.io/badge/Runtime-im4codes%2Fimcodes%20(BSL%201.1)-6366f1?style=flat-square" alt="Runtime License" /></a>
  <a href="https://aidesk.to"><img src="https://img.shields.io/badge/Companion-AIDesk.to%204K-34d399?style=flat-square" alt="AIDesk.to Companion" /></a>
  <a href="https://github.com/im4codes/remote-computer-use"><img src="https://img.shields.io/badge/RCU-Remote%20Computer%20Use-22d3ee?style=flat-square" alt="Remote Computer Use (RCU)" /></a>
</p>

<p align="center">
  <a href="../README.md">English</a> ·
  <strong>简体中文</strong> ·
  <a href="./README.zh-TW.md">繁體中文</a> ·
  <a href="./README.ja.md">日本語</a> ·
  <a href="./README.ko.md">한국어</a> ·
  <a href="./README.es.md">Español</a> ·
  <a href="./README.ru.md">Русский</a>
</p>

---

**AIKVM**（[**AIKVM.net**](https://aikvm.net)）是 [**IM.codes**](https://im.codes) 的硬件/BIOS 级 IP-KVM 控制层，与 [**AIDesk.to**](https://aidesk.to)（[`im4codes/aidesk`](https://github.com/im4codes/aidesk)）双层协同。只需一台约 ¥100 / ~$15 的 **AIKVMbox**，或者接入你已有的 **One-KVM**、**PiKVM**、**NanoKVM**、**JetKVM** 设备，即可获得面向**人类与 AI 代理**的低延迟 WebRTC 远程控制台。

> **仓库说明：** 本仓为 AIKVM 的独立文档与落地页入口仓。核心运行时代码（`crates/imcodes-edge/src/kvm/`、`crates/imcodes-aikvm-bridge/` 与 `scripts/aikvm-lan-provision.mjs`）位于主仓 [`im4codes/imcodes`](https://github.com/im4codes/imcodes)（BSL 1.1）。

## 实机截图

| `1920×1080` 原生 `V4L2 M2M` H.264 控制画面 | 虚拟媒体（Virtual Media / MSD）挂载 |
| --- | --- |
| ![AIKVM Control Console H.264](../assets/aikvm-control-h264.png) | ![AIKVM Virtual Media MSD](../assets/aikvm-virtual-media.png) |

*实机拍摄于 **AIKVMbox**（`V4L2 + HID`、`H.264 Native V4L2 M2M`、`1920×1080`），被控 Windows 主机正运行 `aiDesk.to by IM.codes`，设备 ID 已打码脱敏。*

## 架构与 ~$15 参考拓扑

![AIKVM Hardware and Control Topology](../assets/aikvm-topology.svg)

### ~$15（¥100 以内）参考硬件清单（AIKVMbox）

| 配件 | 规格 / 用途 | 参考价格 |
| --- | --- | --- |
| 二手 **OneCloud 玩客云** | Amlogic S805 · 1GB RAM · 8GB eMMC · 千兆网口 | **¥20–50**（~$4–8） |
| **MS2109** HDMI→USB 采集卡 | 支持最高 `1920×1080` 视频采集 | **¥30–40**（~$5–6） |
| 线材 | USB 双公线（OTG HID）、HDMI 线、网线（可选 GPIO ATX 电源线） | **约 ¥15–30** |
| **合计** | 完整带外 BIOS 级 IP-KVM | **约 $15（¥100 以内）** |

## 核心规格一览

| 亮点 | 说明 |
| --- | --- |
| **`1080p · 最高 60 FPS`** | WebRTC P2P 直连不设人为帧率上限，中转按带宽自适应控流 |
| **`Hardware H.264`** | 低延迟流畅画面，异常自动回退 MJPEG 并自动恢复 |
| **`~$15 AIKVMbox`** | BIOS 级控机、虚拟光驱 ISO、ATX 电源与 USB HID |
| **`7.5 MB`** | 单个静态文件，零系统依赖，即插即用 |

*采集卡原生支持最高 60Hz（1080p/720p），实际帧率随硬件性能变化（ARMv7 / ARM64 / x86）。*

- **最新硬件与易用性升级：** 原生 `/dev/gpiochipN` ATX 自动兼容 One-KVM SQLite 配置；7 级硬件序列号自动命名绑定；Armbian 终端免首次设密向导直进 root Shell；`imcodes-aikvm-bridge` CDC-ACM 绕过输入法直输 + UI 树；被控机系统探测/记忆与跨系统键位映射对齐；固定单行状态栏不挤占画面高度。

## 核心能力

- **原生视频采集与硬编：** 直接通过 `V4L2` 采集并使用 **`V4L2 M2M` H.264** 硬件编码，编码异常或不可用时自动回退至 **MJPEG** 并执行退避恢复。
- **免驱键鼠与虚拟光驱：** 支持 USB OTG ConfigFS **HID** 键鼠（或 **CH9329** 串口 HID），以及 **Virtual Media (MSD)** 远程挂载/拉取 ISO 镜像（`https://`、`smb://`、`nfs://`）。
- **ATX 电源控制：** 通过 `/dev/gpiochipN` 控制开关机与重启，并支持自动识别 **One-KVM SQLite** GPIO 引脚配置。
- **WebRTC P2P / TURN 推流：** 低延迟跨浏览器、桌面端与移动端推流，无需公网 IP 或端口映射。
- **多后端兼容：** 内置兼容 **One-KVM v2**、**PiKVM (`kvmd`)**、**NanoKVM**、**JetKVM** 以及原生 **`V4L2 + HID`**。
- **免驱 AI 串口桥（`imcodes-aikvm-bridge`）：** 可选 Windows 用户态串口桥（Linux `/dev/ttyGS0` ↔ Windows 内置 `usbser.sys` `COMx`）：
  - `ui_tree` — UI Automation 界面树读取（`get_ui_tree`）
  - `type_text` — 绕过输入法的 Unicode 文本注入（`SendInput(KEYEVENTF_UNICODE)`），遇到 UIPI 高权限窗口自动回退物理 USB HID，部分投递失败时 fail-closed 防止重复输入。

## 与 AIDesk 双层协同

将 **AIKVM** 与 [**AIDesk / AIDesk.to**](https://github.com/im4codes/aidesk) 搭配使用，覆盖全生命周期远程控制：

- **AIDesk（OS 层）：** 免费不限速 4K 远程桌面、多机桌面墙（Desktop Wall，最多 16 台）与 [RCU (Remote Computer Use)](https://github.com/im4codes/remote-computer-use)。
- **AIKVM（BIOS / 硬件层）：** UEFI/BIOS 调试、系统崩溃恢复、虚拟 ISO 装机与 ATX 硬重启。

## 快速开始

### 最快方式：One-KVM Web 终端一键安装（推荐）

1. **打开 AIDesk 下载页：** 登录 [IM.codes](https://im.codes) / [AIDesk.to](https://aidesk.to)（或你自部署的 [`im4codes/imcodes`](https://github.com/im4codes/imcodes) 实例），进入 **AIDesk → 下载** 页面。
2. **复制 `ARMv7` 安装命令：** 找到 **`Linux ARMv7`（`AIKVMbox · 无头版`）**（64 位 ARM 设备选 `Linux ARM64`），直接复制一行安装命令。
3. **在 One-KVM Web Terminal 执行：** 在浏览器打开 **One-KVM 的 Web 终端（Web Terminal）**，粘贴命令并回车执行——无需 SSH 工具、无需拉取源码。
4. **打开控制台：** 安装完成后节点会自动上线，在 IM.codes / AIDesk 网页端、桌面端、iPad 或 iPhone 随时访问并操控。

### 可选 / 进阶方式

- **局域网批量配网：** 如需免 Web 终端批量脚本部署，可使用主仓 [`im4codes/imcodes`](https://github.com/im4codes/imcodes) 中的 `scripts/aikvm-lan-provision.mjs`。
- **可选 Windows AI 串口桥：** 在 ConfigFS 中启用 `acm.usb0` 并在目标 Windows 运行 `imcodes-aikvm-bridge.exe`（详见 [`crates/imcodes-aikvm-bridge/README.md`](https://github.com/im4codes/imcodes/blob/main/crates/imcodes-aikvm-bridge/README.md)）。

## 开源 KVM 项目引用与兼容性说明

AIKVM 仅与以下开源项目进行**协议兼容性对接**与社区致谢。**本仓库及 IM.codes 均不包含任何 GPL/AGPL 源码。**

| 项目 | Star 数 | 开源协议 | 文档 | 对接说明 |
| --- | --- | --- | --- | --- |
| [mofeng-git/One-KVM](https://github.com/mofeng-git/One-KVM) | 2,676★ | `AGPL-3.0` | [docs.one-kvm.cn](https://docs.one-kvm.cn) | `one_kvm_v2` 协议兼容及 SQLite ATX 引脚自动识别 |
| [pikvm/pikvm](https://github.com/pikvm/pikvm) | 10,652★ | `GPL-3.0` | [pikvm.org](https://pikvm.org) | `kvmd` 协议驱动兼容 |
| [sipeed/NanoKVM](https://github.com/sipeed/NanoKVM) | 6,667★ | `GPL-3.0` | [wiki.sipeed.com/nanokvm](https://wiki.sipeed.com/nanokvm) | `nanokvm_driver` 协议驱动兼容 |
| [jetkvm/kvm](https://github.com/jetkvm/kvm) | 5,596★ | `GPL-2.0` | [jetkvm.com](https://jetkvm.com) | `jetkvm_driver` 协议驱动兼容 |

完整声明请参阅 [NOTICE.md](../NOTICE.md) 与 [LICENSE](../LICENSE)。

---

<p align="center">
  <strong>Powered by <a href="https://im.codes">IM.codes</a></strong> ·
  <a href="https://github.com/im4codes/imcodes">主仓</a> ·
  <a href="https://aikvm.net">AIKVM.net</a> ·
  <a href="https://aidesk.to">AIDesk.to</a> ·
  <a href="https://github.com/im4codes/aikvm">im4codes/aikvm</a> ·
  <a href="https://github.com/im4codes/aidesk">AIDesk</a>
</p>
