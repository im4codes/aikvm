<p align="center">
  <img src="../assets/im.png" alt="IM.codes Logo" width="64" />
</p>

<h1 align="center">AIKVM / AIKVM.net</h1>

<p align="center">
  <strong>사람과 AI 코딩 에이전트를 위한 BIOS 레벨 IP-KVM — 약 $15부터</strong>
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
  <a href="./README.zh-TW.md">繁體中文</a> ·
  <a href="./README.ja.md">日本語</a> ·
  <strong>한국어</strong> ·
  <a href="./README.es.md">Español</a> ·
  <a href="./README.ru.md">Русский</a>
</p>

---

**AIKVM**([**AIKVM.net**](https://aikvm.net))은 [**IM.codes**](https://im.codes)의 하드웨어/BIOS 레벨 IP-KVM 계층입니다([**AIDesk.to**](https://aidesk.to) / [`im4codes/aidesk`](https://github.com/im4codes/aidesk) 연동). 약 $15의 **AIKVMbox** 또는 기존 **One-KVM**, **PiKVM**, **NanoKVM**, **JetKVM** 장치를 사람과 AI 에이전트가 함께 사용하는 저지연 WebRTC 원격 콘솔로 전환합니다.

> **저장소 안내:** 이 저장소는 문서 및 랜딩 페이지 포털입니다. 런타임 코드(`crates/imcodes-edge/src/kvm/`, `crates/imcodes-aikvm-bridge/`, `scripts/aikvm-lan-provision.mjs`)는 [`im4codes/imcodes`](https://github.com/im4codes/imcodes)(BSL 1.1)에 있습니다.

## 실기기 스크린샷

| `1920×1080` 네이티브 `V4L2 M2M` H.264 콘솔 | 가상 미디어 (Virtual Media / MSD) |
| --- | --- |
| ![AIKVM Control Console H.264](../assets/aikvm-control-h264.png) | ![AIKVM Virtual Media MSD](../assets/aikvm-virtual-media.png) |

***AIKVMbox**(`V4L2 + HID`, `H.264 Native V4L2 M2M`, `1920×1080`)에서 캡처했으며 기기 ID는 비식별화되었습니다.*

## 아키텍처 및 ~$15 하드웨어 구성

![AIKVM Hardware and Control Topology](../assets/aikvm-topology.svg)

| 부품 | 사양 / 역할 | 예상 가격 |
| --- | --- | --- |
| 중고 **OneCloud** | Amlogic S805 · 1GB RAM · 8GB eMMC · Gigabit LAN | **$4–8** (¥20–50) |
| **MS2109** HDMI→USB 캡처 | 최대 `1920×1080` 영상 캡처 | **$5–6** (¥30–40) |
| 케이블 | USB 양쪽 수 케이블(OTG HID), HDMI, 이더넷(선택 GPIO ATX) | **약 $2–4** |
| **합계** | 완전한 대역 외 BIOS 레벨 IP-KVM | **약 $15** (¥100 미만) |

## 핵심 사양 한눈에 보기

| 항목 | 설명 |
| --- | --- |
| **`1080p · 최대 60 FPS`** | WebRTC P2P 직연결 시 인위적 FPS 상한 없음, 릴레이는 대역폭에 따라 자동 제어 |
| **`Hardware H.264`** | 저지연의 부드러운 화면, 장애 시 MJPEG 자동 폴백 및 자동 복구 |
| **`~$15 AIKVMbox`** | BIOS 레벨 제어, 가상 ISO, ATX 전원 및 USB HID |
| **`7.5 MB`** | 단일 정적 바이너리, 시스템 의존성 제로, 플러그 앤 플레이 |

*캡처 카드는 네이티브 최대 60Hz(1080p/720p)를 지원하며, 실제 프레임레이트는 하드웨어 성능에 따라 달라집니다(ARMv7 / ARM64 / x86).*

- **최신 하드웨어·사용성 업그레이드:** One-KVM SQLite 설정 자동 호환 네이티브 `/dev/gpiochipN` ATX, 7단계 하드웨어 시리얼 자동 명명/바인딩, 최초 비밀번호 마법사 없이 root Shell로 진입하는 Armbian 터미널, `imcodes-aikvm-bridge` CDC-ACM IME 우회 직접 입력 + UI 트리, 대상 OS 감지·기억 및 크로스 OS 키맵 정렬, 영상 높이를 차지하지 않는 고정 1줄 상태 표시줄.

## 핵심 기능

- **네이티브 `V4L2` + `V4L2 M2M` H.264:** 하드웨어 인코딩과 **MJPEG 자동 폴백** 및 백오프 복구.
- **무드라이버 HID & 가상 MSD:** USB OTG ConfigFS **HID**(**CH9329** 지원) 및 ISO 마운트(`https://`, `smb://`, `nfs://`).
- **ATX 전원 제어:** `/dev/gpiochipN` 제어 및 **One-KVM SQLite** 핀 자동 인식.
- **WebRTC P2P / TURN:** 공인 IP나 포트 포워딩 없이 브라우저/데스크톱/모바일에서 접속.
- **멀티 백엔드 호환:** **One-KVM v2**, **PiKVM(`kvmd`)**, **NanoKVM**, **JetKVM**, 네이티브 **`V4L2 + HID`**.
- **`imcodes-aikvm-bridge`:** USB **CDC-ACM** 시리얼(`/dev/ttyGS0` ↔ `usbser.sys` `COMx`) 기반 `ui_tree` 및 IME 우회 `type_text`.

## 빠른 시작

### 가장 빠른 방법: One-KVM Web Terminal 원라인 설치 (권장)

1. **AIDesk 다운로드 열기:** [IM.codes](https://im.codes) / [AIDesk.to](https://aidesk.to)(또는 자체 호스팅 [`im4codes/imcodes`](https://github.com/im4codes/imcodes))에 로그인해 **AIDesk → 다운로드**로 이동합니다.
2. **`ARMv7` 설치 명령 복사:** **`Linux ARMv7` (`AIKVMbox · 헤드리스`)**(64비트 ARM 보드는 `Linux ARM64`) 항목에서 한 줄 설치 명령을 복사합니다.
3. **One-KVM Web Terminal에서 실행:** 브라우저에서 **One-KVM Web Terminal**을 열고 복사한 명령을 붙여넣어 실행하면 완료됩니다(SSH 클라이언트나 저장소 클론 불필요).
4. **콘솔 열기:** 설치가 끝나면 AIKVM 노드가 IM.codes / AIDesk(브라우저, 데스크톱 앱, iPad, iPhone)에 자동으로 온라인 표시됩니다.

### 선택 / 고급

- **LAN 일괄 프로비저닝:** Web Terminal 없이 스크립트로 다수 장비를 구성하려면 [`im4codes/imcodes`](https://github.com/im4codes/imcodes)의 `scripts/aikvm-lan-provision.mjs`를 사용하세요.
- **선택 Windows AI UI 브리지:** 대상 Windows에 `imcodes-aikvm-bridge.exe`를 복사하고 ConfigFS에서 `acm.usb0`를 활성화하세요(자세한 내용: [`crates/imcodes-aikvm-bridge/README.md`](https://github.com/im4codes/imcodes/blob/main/crates/imcodes-aikvm-bridge/README.md)).

## 오픈소스 KVM 호환성 및 출처

**이 저장소 및 IM.codes에는 어떠한 GPL/AGPL 소스 코드도 포함되어 있지 않습니다.**

| 프로젝트 | Star | 라이선스 | 문서 | 연동 내용 |
| --- | --- | --- | --- | --- |
| [mofeng-git/One-KVM](https://github.com/mofeng-git/One-KVM) | 2,676★ | `AGPL-3.0` | [docs.one-kvm.cn](https://docs.one-kvm.cn) | `one_kvm_v2` 호환 및 SQLite ATX 핀 자동 인식 |
| [pikvm/pikvm](https://github.com/pikvm/pikvm) | 10,652★ | `GPL-3.0` | [pikvm.org](https://pikvm.org) | `kvmd` 프로토콜 드라이버 |
| [sipeed/NanoKVM](https://github.com/sipeed/NanoKVM) | 6,667★ | `GPL-3.0` | [wiki.sipeed.com/nanokvm](https://wiki.sipeed.com/nanokvm) | `nanokvm_driver` 프로토콜 드라이버 |
| [jetkvm/kvm](https://github.com/jetkvm/kvm) | 5,596★ | `GPL-2.0` | [jetkvm.com](https://jetkvm.com) | `jetkvm_driver` 프로토콜 드라이버 |

자세한 내용은 [NOTICE.md](../NOTICE.md) 및 [LICENSE](../LICENSE)를 확인하세요.

---

<p align="center">
  <strong>Powered by <a href="https://im.codes">IM.codes</a></strong> ·
  <a href="https://github.com/im4codes/imcodes">메인 저장소</a> ·
  <a href="https://aikvm.net">AIKVM.net</a> ·
  <a href="https://aidesk.to">AIDesk.to</a> ·
  <a href="https://github.com/im4codes/aikvm">im4codes/aikvm</a> ·
  <a href="https://github.com/im4codes/aidesk">AIDesk</a>
</p>
