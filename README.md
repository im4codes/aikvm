<p align="center">
  <img src="./assets/im.png" alt="IM.codes Logo" width="64" />
</p>

<h1 align="center">AIKVM / AIKVM.net</h1>

<p align="center">
  <strong>BIOS-level IP-KVM built for Humans &amp; AI Coding Agents — starting at ~$15</strong>
</p>

<p align="center">
  <a href="https://aikvm.net"><img src="https://img.shields.io/badge/Official-AIKVM.net-0ea5e9?style=flat-square" alt="AIKVM.net" /></a>
  <a href="https://im.codes"><img src="https://img.shields.io/badge/Powered%20by-IM.codes-38bdf8?style=flat-square" alt="Powered by IM.codes" /></a>
  <a href="https://github.com/im4codes/imcodes"><img src="https://img.shields.io/badge/Runtime-im4codes%2Fimcodes%20(BSL%201.1)-6366f1?style=flat-square" alt="Runtime License" /></a>
  <a href="https://aidesk.to"><img src="https://img.shields.io/badge/Companion-AIDesk.to%204K-34d399?style=flat-square" alt="AIDesk.to Companion" /></a>
  <a href="https://github.com/im4codes/remote-computer-use"><img src="https://img.shields.io/badge/RCU-Remote%20Computer%20Use-22d3ee?style=flat-square" alt="Remote Computer Use (RCU)" /></a>
</p>

<p align="center">
  <strong>English</strong> ·
  <a href="./docs/README.zh-CN.md">简体中文</a> ·
  <a href="./docs/README.zh-TW.md">繁體中文</a> ·
  <a href="./docs/README.ja.md">日本語</a> ·
  <a href="./docs/README.ko.md">한국어</a> ·
  <a href="./docs/README.es.md">Español</a> ·
  <a href="./docs/README.ru.md">Русский</a>
</p>

---

**AIKVM** ([**AIKVM.net**](https://aikvm.net)) is the hardware/BIOS-level IP-KVM layer of [**IM.codes**](https://im.codes), paired with [**AIDesk.to**](https://aidesk.to) ([`im4codes/aidesk`](https://github.com/im4codes/aidesk)). It runs on **AIKVMbox** (~$15 total reference build) — or an existing **One-KVM**, **PiKVM**, **NanoKVM**, or **JetKVM** device — into a low-latency, WebRTC-streamed remote console usable by both **humans** and **AI agents**.

> **Portal Repository:** This repo hosts documentation, diagrams, and the static landing page for AIKVM. The runtime code (`crates/imcodes-edge/src/kvm/`, `crates/imcodes-aikvm-bridge/`, and `scripts/aikvm-lan-provision.mjs`) lives in [`im4codes/imcodes`](https://github.com/im4codes/imcodes) under BSL 1.1.

## Live Hardware Screenshots

| `1920×1080` Native `V4L2 M2M` H.264 Control Console | Virtual Media (MSD) Mounting |
| --- | --- |
| ![AIKVM Control Console H.264](./assets/aikvm-control-h264.png) | ![AIKVM Virtual Media MSD](./assets/aikvm-virtual-media.png) |

*Captured live on **AIKVMbox** (`V4L2 + HID`, `H.264 Native V4L2 M2M`, `1920×1080`) managing a Windows host running `aiDesk.to by IM.codes`. Device IDs have been redacted.*

## Architecture & ~$15 Reference Topology

![AIKVM Hardware and Control Topology](./assets/aikvm-topology.svg)

### ~$15 Reference Hardware BOM (AIKVMbox)

| Part | Spec / Role | Approx. Price |
| --- | --- | --- |
| Used **OneCloud** (玩客云) | Amlogic S805 · 1 GB RAM · 8 GB eMMC · Gigabit Ethernet | **$4–8** (¥20–50) |
| **MS2109** HDMI→USB capture card | Captures target HDMI up to `1920×1080` | **$5–6** (¥30–40) |
| Cables | USB-A dual-male (OTG HID), HDMI cable, Ethernet (optional GPIO ATX jumper) | **~$2–4** |
| **Total** | Full out-of-band BIOS-level IP-KVM | **~$15** (under ¥100) |

## Highlights at a Glance

| Highlight | Description |
| --- | --- |
| **`1080p · Up to 60 FPS`** | WebRTC P2P direct with no artificial FPS cap; relay adapts by bandwidth |
| **`Hardware H.264`** | Low-latency smooth video with automatic MJPEG fallback and recovery |
| **`~$15 AIKVMbox`** | BIOS-level control, virtual ISO media, ATX power, and USB HID |
| **`7.5 MB`** | Single static binary, zero system dependencies, plug-and-play |

*Capture card natively supports up to 60Hz (1080p/720p); actual frame rate varies with hardware performance (ARMv7 / ARM64 / x86).*

- **Latest Hardware & Usability Upgrades:** Native `/dev/gpiochipN` ATX with One-KVM SQLite auto-compatibility; 7-tier hardware serial auto-naming & binding; Armbian terminal bypassing the first-boot password wizard straight into a root shell; `imcodes-aikvm-bridge` CDC-ACM IME-bypassing `type_text` + `ui_tree`; target OS detection/memory with cross-OS keymap alignment; fixed single-line status bar that never shrinks video height.

## Core Capabilities

- **Native Video Capture & Encoding:** Direct `V4L2` capture with hardware **`V4L2 M2M` H.264** encoding, plus automatic **MJPEG fallback** and backoff recovery when hardware encoders are unavailable or reset.
- **Zero-Driver Keyboard, Mouse & Media:** USB OTG ConfigFS **HID** keyboard/mouse (or **CH9329** serial HID) and **Virtual Media (MSD)** for mounting/pulling ISO images directly from the console (`https://`, `smb://`, `nfs://`).
- **ATX Power Control:** Physical power/reset control via `/dev/gpiochipN`, with automatic **One-KVM SQLite** pin configuration discovery.
- **WebRTC P2P / TURN Streaming:** Low-latency browser, desktop, and mobile console streaming over WebRTC with outbound TLS signaling — no public IP or port forwarding required.
- **Multi-Backend Compatibility:** Built-in drivers for **One-KVM v2**, **PiKVM (`kvmd`)**, **NanoKVM**, **JetKVM**, and **native `V4L2 + HID`**.
- **Driverless AI UI Bridge (`imcodes-aikvm-bridge`):** Optional Windows user-space bridge over USB **CDC-ACM** serial (`/dev/ttyGS0` ↔ built-in `usbser.sys` `COMx`) providing:
  - `ui_tree` — UI Automation tree inspection (`get_ui_tree`)
  - `type_text` — IME-bypassing Unicode text input (`SendInput(KEYEVENTF_UNICODE)`) with safe UIPI fallback to physical USB HID (`input_blocked`) and fail-closed `direct_input_partial_delivery` protection.

## Two-Layer Control with AIDesk

Pair **AIKVM** with [**AIDesk / AIDesk.to**](https://github.com/im4codes/aidesk) for full lifecycle control:

- **AIDesk (OS-level):** Free, unthrottled 4K remote desktop, Desktop Wall (up to 16 hosts), and [RCU (Remote Computer Use)](https://github.com/im4codes/remote-computer-use).
- **AIKVM (BIOS/Hardware-level):** Pre-boot UEFI/BIOS access, OS crashes, recovery, virtual ISO installs, and hard ATX power cycles.

## Quick Start

### Fastest: One-KVM Web Terminal (Recommended)

1. **Open AIDesk Downloads:** Sign in to [IM.codes](https://im.codes) / [AIDesk.to](https://aidesk.to) (or your self-hosted [`im4codes/imcodes`](https://github.com/im4codes/imcodes) instance) and open **AIDesk → Downloads**.
2. **Copy the `ARMv7` Install Command:** Find **`Linux ARMv7` (`AIKVMbox · Headless`)** (or `Linux ARM64` for 64-bit ARM boards) and copy the one-line install command.
3. **Run in One-KVM Web Terminal:** Open your **One-KVM Web Terminal** in the browser, paste the command, and press Enter — no SSH setup or repo cloning needed.
4. **Open Console:** Your AIKVM node comes online automatically inside IM.codes / AIDesk from any browser, desktop app, iPad, or iPhone.

### Optional / Advanced

- **Batch LAN Provisioning:** For scripted multi-device LAN rollout without Web Terminal, use `scripts/aikvm-lan-provision.mjs` from [`im4codes/imcodes`](https://github.com/im4codes/imcodes).
- **Optional Windows AI UI Bridge:** Copy `imcodes-aikvm-bridge.exe` to a Windows target and enable `acm.usb0` in ConfigFS — see [`crates/imcodes-aikvm-bridge/README.md`](https://github.com/im4codes/imcodes/blob/main/crates/imcodes-aikvm-bridge/README.md).

## Open-Source KVM Compatibility & Acknowledgements

AIKVM provides **protocol compatibility** with the following open-source projects. **No GPL or AGPL source code is copied or bundled in this repository or in IM.codes.**

| Project | Stars | License | Docs | Integration |
| --- | --- | --- | --- | --- |
| [mofeng-git/One-KVM](https://github.com/mofeng-git/One-KVM) | 2,676★ | `AGPL-3.0` | [docs.one-kvm.cn](https://docs.one-kvm.cn) | `one_kvm_v2` driver & SQLite ATX pin detection |
| [pikvm/pikvm](https://github.com/pikvm/pikvm) | 10,652★ | `GPL-3.0` | [pikvm.org](https://pikvm.org) | `kvmd` protocol driver |
| [sipeed/NanoKVM](https://github.com/sipeed/NanoKVM) | 6,667★ | `GPL-3.0` | [wiki.sipeed.com/nanokvm](https://wiki.sipeed.com/nanokvm) | `nanokvm_driver` protocol driver |
| [jetkvm/kvm](https://github.com/jetkvm/kvm) | 5,596★ | `GPL-2.0` | [jetkvm.com](https://jetkvm.com) | `jetkvm_driver` protocol driver |

See [NOTICE.md](./NOTICE.md) and [LICENSE](./LICENSE) for full repository scope and licensing details.

---

<p align="center">
  <strong>Powered by <a href="https://im.codes">IM.codes</a></strong> ·
  <a href="https://aikvm.net">AIKVM.net</a> ·
  <a href="https://aidesk.to">AIDesk.to</a> ·
  <a href="https://github.com/im4codes/imcodes">Main Repo</a> ·
  <a href="https://github.com/im4codes/aikvm">im4codes/aikvm</a> ·
  <a href="https://github.com/im4codes/aidesk">im4codes/aidesk</a>
</p>
