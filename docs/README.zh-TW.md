<p align="center">
  <img src="../assets/im.png" alt="IM.codes Logo" width="64" />
</p>

<h1 align="center">AIKVM / AIKVM.net</h1>

<p align="center">
  <strong>為人類與 AI 編程代理打造的 BIOS 級 IP-KVM —— 整套成本約 $15（¥100 以內）</strong>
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
  <a href="./README.zh-CN.md">简体中文</a> ·
  <strong>繁體中文</strong> ·
  <a href="./README.ja.md">日本語</a> ·
  <a href="./README.ko.md">한국어</a> ·
  <a href="./README.es.md">Español</a> ·
  <a href="./README.ru.md">Русский</a>
</p>

---

**AIKVM**（[**AIKVM.net**](https://aikvm.net)）是 [**IM.codes**](https://im.codes) 的硬體/BIOS 級 IP-KVM 控制層，與 [**AIDesk.to**](https://aidesk.to)（[`im4codes/aidesk`](https://github.com/im4codes/aidesk)）雙層協同。只需一台約 $15 的 **AIKVMbox**，或接入既有的 **One-KVM**、**PiKVM**、**NanoKVM**、**JetKVM** 設備，即可獲得低延遲 WebRTC 遠端主控台，同時支援**人類與 AI 代理**操作。

> **倉庫說明：** 本倉為 AIKVM 的獨立文件與落地頁入口倉。核心執行期程式碼（`crates/imcodes-edge/src/kvm/`、`crates/imcodes-aikvm-bridge/` 與 `scripts/aikvm-lan-provision.mjs`）位於主倉 [`im4codes/imcodes`](https://github.com/im4codes/imcodes)（BSL 1.1）。

## 實機截圖

| `1920×1080` 原生 `V4L2 M2M` H.264 控制畫面 | 虛擬媒體（Virtual Media / MSD）掛載 |
| --- | --- |
| ![AIKVM Control Console H.264](../assets/aikvm-control-h264.png) | ![AIKVM Virtual Media MSD](../assets/aikvm-virtual-media.png) |

*實機拍攝於 **AIKVMbox**（`V4L2 + HID`、`H.264 Native V4L2 M2M`、`1920×1080`），被控 Windows 主機執行 `aiDesk.to by IM.codes`，裝置 ID 已去識別化。*

## 架構與 ~$15 參考拓撲

![AIKVM Hardware and Control Topology](../assets/aikvm-topology.svg)

### ~$15 參考硬體清單（AIKVMbox）

| 配件 | 規格 / 用途 | 參考價格 |
| --- | --- | --- |
| 二手 **OneCloud 玩客雲** | Amlogic S805 · 1GB RAM · 8GB eMMC · Gigabit 乙太網路 | **$4–8**（¥20–50） |
| **MS2109** HDMI→USB 擷取卡 | 支援最高 `1920×1080` 影像擷取 | **$5–6**（¥30–40） |
| 線材 | USB 雙公線（OTG HID）、HDMI 線、網路線（選配 GPIO ATX 電源線） | **約 $2–4** |
| **合計** | 完整頻外 BIOS 級 IP-KVM | **約 $15（¥100 以內）** |

## 核心規格一覽

| 亮點 | 說明 |
| --- | --- |
| **`1080p · 最高 60 FPS`** | WebRTC P2P 直連不設人為幀率上限，中轉依頻寬自適應控流 |
| **`Hardware H.264`** | 低延遲流暢畫面，異常自動回退 MJPEG 並自動復原 |
| **`~$15 AIKVMbox`** | BIOS 級控機、虛擬光碟 ISO、ATX 電源與 USB HID |
| **`7.5 MB`** | 單一靜態執行檔，零系統相依，即插即用 |

*擷取卡原生支援最高 60Hz（1080p/720p），實際幀率隨硬體效能變化（ARMv7 / ARM64 / x86）。*

- **最新硬體與易用性升級：** 原生 `/dev/gpiochipN` ATX 自動相容 One-KVM SQLite 設定；7 級硬體序號自動命名綁定；Armbian 終端免首次設密精靈直進 root Shell；`imcodes-aikvm-bridge` CDC-ACM 繞過輸入法直輸 + UI 樹；被控機作業系統偵測/記憶與跨系統鍵位映射對齊；固定單行狀態列不擠壓畫面高度。

## 核心能力

- **原生影像擷取與硬編：** 直接透過 `V4L2` 擷取並使用 **`V4L2 M2M` H.264** 硬體編碼，異常時自動回退至 **MJPEG** 並執行退避復原。
- **免驅動鍵鼠與虛擬光碟：** 支援 USB OTG ConfigFS **HID**（或 **CH9329** 序列 HID）與 **Virtual Media (MSD)** 遠端掛載 ISO（`https://`、`smb://`、`nfs://`）。
- **ATX 電源控制：** 透過 `/dev/gpiochipN` 控制開關機與重啟，支援自動辨識 **One-KVM SQLite** 腳位設定。
- **WebRTC P2P / TURN 串流：** 無需公網 IP 或連接埠轉發即可在瀏覽器、桌面與行動端低延遲存取。
- **多後端相容：** 相容 **One-KVM v2**、**PiKVM (`kvmd`)**、**NanoKVM**、**JetKVM** 與原生 **`V4L2 + HID`**。
- **免驅 AI 序列橋（`imcodes-aikvm-bridge`）：** 選配 Windows 使用者態序列橋（`/dev/ttyGS0` ↔ `usbser.sys` `COMx`），提供 `ui_tree` 介面樹讀取與繞過輸入法的 `type_text` Unicode 文字輸入。

## 與 AIDesk 雙層協同

搭配 [**AIDesk / AIDesk.to**](https://github.com/im4codes/aidesk) 涵蓋完整遠端生命週期：

- **AIDesk（OS 層）：** 免費不限速 4K 遠端桌面、多機桌面牆（最多 16 台）與 [RCU (Remote Computer Use)](https://github.com/im4codes/remote-computer-use)。
- **AIKVM（BIOS / 硬體層）：** UEFI/BIOS 調試、系統當機救援、虛擬 ISO 安裝與 ATX 硬體重開機。

## 快速開始

### 最快方式：One-KVM Web 終端一鍵安裝（推薦）

1. **開啟 AIDesk 下載頁：** 登入 [IM.codes](https://im.codes) / [AIDesk.to](https://aidesk.to)（或你自部署的 [`im4codes/imcodes`](https://github.com/im4codes/imcodes) 實例），前往 **AIDesk → 下載** 頁面。
2. **複製 `ARMv7` 安裝指令：** 找到 **`Linux ARMv7`（`AIKVMbox · 無頭版`）**（64 位元 ARM 裝置選 `Linux ARM64`），直接複製單行安裝指令。
3. **在 One-KVM Web Terminal 執行：** 在瀏覽器開啟 **One-KVM 的 Web 終端（Web Terminal）**，貼上指令並按 Enter 執行——無需 SSH 工具、無需複製程式碼倉庫。
4. **開啟主控台：** 安裝完成後節點會自動上線，隨時可從 IM.codes / AIDesk 網頁版、桌面版、iPad 或 iPhone 存取並操控。

### 選配 / 進階方式

- **區網批次配網：** 如需無 Web 終端的區網指令碼批次部署，可使用主倉 [`im4codes/imcodes`](https://github.com/im4codes/imcodes) 中的 `scripts/aikvm-lan-provision.mjs`。
- **選配 Windows AI 序列橋：** 在 ConfigFS 啟用 `acm.usb0` 並在目標 Windows 執行 `imcodes-aikvm-bridge.exe`（詳見 [`crates/imcodes-aikvm-bridge/README.md`](https://github.com/im4codes/imcodes/blob/main/crates/imcodes-aikvm-bridge/README.md)）。

## 開源 KVM 專案引用與相容性說明

AIKVM 僅與下列開源專案進行**協定相容性對接**與致謝，**本倉與 IM.codes 均不包含任何 GPL/AGPL 原始碼。**

| 專案 | Star 數 | 授權條款 | 文件 | 對接說明 |
| --- | --- | --- | --- | --- |
| [mofeng-git/One-KVM](https://github.com/mofeng-git/One-KVM) | 2,676★ | `AGPL-3.0` | [docs.one-kvm.cn](https://docs.one-kvm.cn) | `one_kvm_v2` 協定與 SQLite ATX 腳位自動辨識 |
| [pikvm/pikvm](https://github.com/pikvm/pikvm) | 10,652★ | `GPL-3.0` | [pikvm.org](https://pikvm.org) | `kvmd` 協定驅動相容 |
| [sipeed/NanoKVM](https://github.com/sipeed/NanoKVM) | 6,667★ | `GPL-3.0` | [wiki.sipeed.com/nanokvm](https://wiki.sipeed.com/nanokvm) | `nanokvm_driver` 協定驅動相容 |
| [jetkvm/kvm](https://github.com/jetkvm/kvm) | 5,596★ | `GPL-2.0` | [jetkvm.com](https://jetkvm.com) | `jetkvm_driver` 協定驅動相容 |

詳見 [NOTICE.md](../NOTICE.md) 與 [LICENSE](../LICENSE)。

---

<p align="center">
  <strong>Powered by <a href="https://im.codes">IM.codes</a></strong> ·
  <a href="https://github.com/im4codes/imcodes">主倉</a> ·
  <a href="https://aikvm.net">AIKVM.net</a> ·
  <a href="https://aidesk.to">AIDesk.to</a> ·
  <a href="https://github.com/im4codes/aikvm">im4codes/aikvm</a> ·
  <a href="https://github.com/im4codes/aidesk">AIDesk</a>
</p>
