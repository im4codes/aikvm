<p align="center">
  <img src="../assets/im.png" alt="IM.codes Logo" width="64" />
</p>

<h1 align="center">AIKVM / AIKVM.net</h1>

<p align="center">
  <strong>IP-KVM уровня BIOS для людей и ИИ-агентов — всего от ~$15</strong>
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
  <a href="./README.ko.md">한국어</a> ·
  <a href="./README.es.md">Español</a> ·
  <strong>Русский</strong>
</p>

---

**AIKVM** ([**AIKVM.net**](https://aikvm.net)) — это аппаратный уровень IP-KVM/BIOS платформы [**IM.codes**](https://im.codes) в паре с [**AIDesk.to**](https://aidesk.to) ([`im4codes/aidesk`](https://github.com/im4codes/aidesk)). Работает на **AIKVMbox** (~$15) — или с существующими **One-KVM**, **PiKVM**, **NanoKVM**, **JetKVM** — в WebRTC-консоль с низкой задержкой для **людей и ИИ-агентов**.

> **Портальный репозиторий:** здесь хранятся документация, схемы и статический лендинг. Исходный код среды выполнения находится в [`im4codes/imcodes`](https://github.com/im4codes/imcodes) (BSL 1.1).

## Реальные скриншоты

| Консоль `1920×1080` `V4L2 M2M` H.264 | Виртуальные носители (MSD) |
| --- | --- |
| ![AIKVM Control Console H.264](../assets/aikvm-control-h264.png) | ![AIKVM Virtual Media MSD](../assets/aikvm-virtual-media.png) |

*Снято на реальном **AIKVMbox** (`V4L2 + HID`, `H.264 Native V4L2 M2M`, `1920×1080`). Идентификаторы устройств скрыты.*

## Архитектура и сборка за ~$15

![AIKVM Hardware and Control Topology](../assets/aikvm-topology.svg)

| Компонент | Характеристики / назначение | Ориентировочная цена |
| --- | --- | --- |
| Б/у **OneCloud** | Amlogic S805 · 1 ГБ RAM · 8 ГБ eMMC · Gigabit Ethernet | **$4–8** (¥20–50) |
| Карта захвата **MS2109** | HDMI→USB до `1920×1080` | **$5–6** (¥30–40) |
| Кабели | USB-A папа-папа (OTG HID), HDMI, Ethernet (ATX GPIO опц.) | **~$2–4** |
| **Итого** | Полноценный out-of-band IP-KVM уровня BIOS | **~$15** (< ¥100) |

## Ключевые показатели

| Показатель | Описание |
| --- | --- |
| **`1080p · До 60 FPS`** | Прямой WebRTC P2P без искусственного лимита FPS; релей адаптируется по полосе |
| **`Hardware H.264`** | Плавное видео с низкой задержкой, автооткат на MJPEG и автовосстановление |
| **`~$15 AIKVMbox`** | Контроль уровня BIOS, виртуальные ISO, питание ATX и USB HID |
| **`7.5 MB`** | Один статический бинарник, ноль системных зависимостей, готов к работе |

*Карта захвата аппаратно поддерживает до 60Hz (1080p/720p); фактическая частота кадров зависит от производительности железа (ARMv7 / ARM64 / x86).*

- **Последние обновления:** Нативный `/dev/gpiochipN` ATX с автоопределением One-KVM SQLite; 7-уровневое автоименование и привязка по серийному номеру железа; терминал Armbian сразу в root Shell без мастера первого пароля; `imcodes-aikvm-bridge` CDC-ACM с вводом в обход IME и `ui_tree`; определение/память ОС целевого хоста и выравнивание кросс-ОС раскладок; фиксированная однострочная строка состояния без урезания высоты видео.

## Основные возможности

- **Нативный `V4L2` и H.264 `V4L2 M2M`:** с автоматическим откатом на **MJPEG** и backoff-восстановлением.
- **HID и MSD без драйверов:** USB OTG ConfigFS **HID** (или **CH9329**) и монтирование ISO (`https://`, `smb://`, `nfs://`).
- **Управление питанием ATX:** `/dev/gpiochipN` и автоопределение пинов из SQLite **One-KVM**.
- **WebRTC P2P / TURN:** работа без белого IP и проброса портов.
- **Мультибэкенд:** **One-KVM v2**, **PiKVM (`kvmd`)**, **NanoKVM**, **JetKVM** и нативный **`V4L2 + HID`**.
- **`imcodes-aikvm-bridge`:** мост USB **CDC-ACM** (`/dev/ttyGS0` ↔ `usbser.sys`) с `ui_tree` и Unicode-вводом `type_text` в обход IME.

## Быстрый старт

### Самый быстрый способ: One-KVM Web Terminal (рекомендуется)

1. **Откройте загрузки AIDesk:** Войдите в [IM.codes](https://im.codes) / [AIDesk.to](https://aidesk.to) (или в свой self-hosted [`im4codes/imcodes`](https://github.com/im4codes/imcodes)) и перейдите в раздел **AIDesk → Загрузки**.
2. **Скопируйте команду для `ARMv7`:** Найдите **`Linux ARMv7` (`AIKVMbox · Без GUI`)** (или `Linux ARM64` для 64-битных ARM-плат) и скопируйте однострочную команду установки.
3. **Запустите в One-KVM Web Terminal:** Откройте **Web Terminal в интерфейсе One-KVM** в браузере, вставьте команду и нажмите Enter — без SSH и клонирования репозитория.
4. **Откройте консоль:** Узел AIKVM автоматически появится в сети внутри IM.codes / AIDesk в любом браузере, десктопном приложении, на iPad или iPhone.

### Дополнительно / Для продвинутых

- **Массовое развёртывание в LAN:** Для сценарной установки без Web Terminal используйте `scripts/aikvm-lan-provision.mjs` из [`im4codes/imcodes`](https://github.com/im4codes/imcodes).
- **Опциональный Windows AI UI Bridge:** Скопируйте `imcodes-aikvm-bridge.exe` на целевой Windows-хост и включите `acm.usb0` в ConfigFS — см. [`crates/imcodes-aikvm-bridge/README.md`](https://github.com/im4codes/imcodes/blob/main/crates/imcodes-aikvm-bridge/README.md).

## Совместимость с open-source KVM

**Ни этот репозиторий, ни IM.codes не содержат исходный код GPL/AGPL.**

| Проект | Звёзды | Лицензия | Документация | Интеграция |
| --- | --- | --- | --- | --- |
| [mofeng-git/One-KVM](https://github.com/mofeng-git/One-KVM) | 2,676★ | `AGPL-3.0` | [docs.one-kvm.cn](https://docs.one-kvm.cn) | `one_kvm_v2` и SQLite ATX-пины |
| [pikvm/pikvm](https://github.com/pikvm/pikvm) | 10,652★ | `GPL-3.0` | [pikvm.org](https://pikvm.org) | Драйвер `kvmd` |
| [sipeed/NanoKVM](https://github.com/sipeed/NanoKVM) | 6,667★ | `GPL-3.0` | [wiki.sipeed.com/nanokvm](https://wiki.sipeed.com/nanokvm) | Драйвер `nanokvm_driver` |
| [jetkvm/kvm](https://github.com/jetkvm/kvm) | 5,596★ | `GPL-2.0` | [jetkvm.com](https://jetkvm.com) | Драйвер `jetkvm_driver` |

См. [NOTICE.md](../NOTICE.md) и [LICENSE](../LICENSE).

---

<p align="center">
  <strong>Powered by <a href="https://im.codes">IM.codes</a></strong> ·
  <a href="https://github.com/im4codes/imcodes">Основной репозиторий</a> ·
  <a href="https://aikvm.net">AIKVM.net</a> ·
  <a href="https://aidesk.to">AIDesk.to</a> ·
  <a href="https://github.com/im4codes/aikvm">im4codes/aikvm</a> ·
  <a href="https://github.com/im4codes/aidesk">AIDesk</a>
</p>
