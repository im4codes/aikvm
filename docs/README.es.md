<p align="center">
  <img src="../assets/im.png" alt="IM.codes Logo" width="64" />
</p>

<h1 align="center">AIKVM / AIKVM.net</h1>

<p align="center">
  <strong>IP-KVM a nivel de BIOS para humanos y agentes de IA — desde ~$15</strong>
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
  <strong>Español</strong> ·
  <a href="./README.ru.md">Русский</a>
</p>

---

**AIKVM** ([**AIKVM.net**](https://aikvm.net)) es la capa IP-KVM a nivel de hardware/BIOS de [**IM.codes**](https://im.codes), junto con [**AIDesk.to**](https://aidesk.to) ([`im4codes/aidesk`](https://github.com/im4codes/aidesk)). Convierte tu **AIKVMbox** (~$15) — o un dispositivo **One-KVM**, **PiKVM**, **NanoKVM** o **JetKVM** — en una consola remota WebRTC de baja latencia para **humanos y agentes de IA**.

> **Repositorio portal:** Este repositorio aloja documentación, diagramas y la landing estática. El código de ejecución vive en [`im4codes/imcodes`](https://github.com/im4codes/imcodes) bajo BSL 1.1.

## Capturas en vivo

| Consola `1920×1080` nativa `V4L2 M2M` H.264 | Medios virtuales (MSD) |
| --- | --- |
| ![AIKVM Control Console H.264](../assets/aikvm-control-h264.png) | ![AIKVM Virtual Media MSD](../assets/aikvm-virtual-media.png) |

*Capturado en **AIKVMbox** real (`V4L2 + HID`, `H.264 Native V4L2 M2M`, `1920×1080`). Los IDs de dispositivo están censurados.*

## Arquitectura y lista de ~$15

![AIKVM Hardware and Control Topology](../assets/aikvm-topology.svg)

| Componente | Especificación / Función | Precio aprox. |
| --- | --- | --- |
| **OneCloud** usado | Amlogic S805 · 1 GB RAM · 8 GB eMMC · Gigabit Ethernet | **$4–8** (¥20–50) |
| Capturadora **MS2109** | HDMI→USB hasta `1920×1080` | **$5–6** (¥30–40) |
| Cables | USB-A macho-macho (OTG HID), HDMI, Ethernet (ATX GPIO opcional) | **~$2–4** |
| **Total** | IP-KVM fuera de banda a nivel de BIOS | **~$15** (< ¥100) |

## Resumen clave

| Aspecto | Descripción |
| --- | --- |
| **`1080p · Hasta 60 FPS`** | WebRTC P2P directo sin límite artificial de FPS; el relay se adapta al ancho de banda |
| **`Hardware H.264`** | Vídeo fluido de baja latencia, con respaldo automático a MJPEG y recuperación |
| **`~$15 AIKVMbox`** | Control a nivel BIOS, ISO virtual, energía ATX y USB HID |
| **`7.5 MB`** | Binario estático único, cero dependencias del sistema, listo para usar |

*La capturadora admite nativamente hasta 60Hz (1080p/720p); la tasa de fotogramas real varía según el rendimiento del hardware (ARMv7 / ARM64 / x86).*

- **Últimas mejoras:** ATX nativo `/dev/gpiochipN` con autodetección SQLite de One-KVM; autonomenclatura/vinculación por serie de hardware en 7 niveles; terminal Armbian directa a root Shell sin asistente inicial; `imcodes-aikvm-bridge` CDC-ACM con `type_text` sin IME y `ui_tree`; detección/memoria de SO destino y mapeo de teclado multi-SO; barra de estado fija de una línea que no reduce la altura de vídeo.

## Capacidades principales

- **Captura nativa `V4L2` y H.264 `V4L2 M2M`:** Con respaldo automático a **MJPEG** y recuperación con backoff.
- **HID y MSD sin controladores:** USB OTG ConfigFS **HID** (o **CH9329**) y montaje de ISOs (`https://`, `smb://`, `nfs://`).
- **Control ATX:** `/dev/gpiochipN` con detección automática de pines SQLite de **One-KVM**.
- **WebRTC P2P / TURN:** Sin IP pública ni redirección de puertos.
- **Compatibilidad multibackend:** **One-KVM v2**, **PiKVM (`kvmd`)**, **NanoKVM**, **JetKVM** y **`V4L2 + HID`** nativo.
- **`imcodes-aikvm-bridge`:** Puente serie USB **CDC-ACM** (`/dev/ttyGS0` ↔ `usbser.sys`) con `ui_tree` y `type_text` Unicode sin IME.

## Inicio rápido

### Más rápido: One-KVM Web Terminal (Recomendado)

1. **Abre Descargas de AIDesk:** Inicia sesión en [IM.codes](https://im.codes) / [AIDesk.to](https://aidesk.to) (o en tu instancia propia de [`im4codes/imcodes`](https://github.com/im4codes/imcodes)) y ve a **AIDesk → Descargas**.
2. **Copia el comando de `ARMv7`:** Busca **`Linux ARMv7` (`AIKVMbox · Sin GUI`)** (o `Linux ARM64` para placas ARM de 64 bits) y copia el comando de instalación en una línea.
3. **Ejecútalo en One-KVM Web Terminal:** Abre el **Web Terminal de One-KVM** en tu navegador, pega el comando y pulsa Enter — sin SSH ni clonar repositorios.
4. **Abre la consola:** Tu nodo AIKVM aparecerá en línea automáticamente dentro de IM.codes / AIDesk desde cualquier navegador, app de escritorio, iPad o iPhone.

### Opcional / Avanzado

- **Aprovisionamiento LAN por script:** Para despliegues masivos en LAN sin Web Terminal, usa `scripts/aikvm-lan-provision.mjs` en [`im4codes/imcodes`](https://github.com/im4codes/imcodes).
- **Puente Windows AI UI opcional:** Copia `imcodes-aikvm-bridge.exe` al equipo Windows y habilita `acm.usb0` en ConfigFS — consulta [`crates/imcodes-aikvm-bridge/README.md`](https://github.com/im4codes/imcodes/blob/main/crates/imcodes-aikvm-bridge/README.md).

## Compatibilidad y agradecimientos open-source

**Ni este repositorio ni IM.codes incluyen código fuente GPL o AGPL.**

| Proyecto | Estrellas | Licencia | Documentación | Integración |
| --- | --- | --- | --- | --- |
| [mofeng-git/One-KVM](https://github.com/mofeng-git/One-KVM) | 2,676★ | `AGPL-3.0` | [docs.one-kvm.cn](https://docs.one-kvm.cn) | `one_kvm_v2` y detección ATX SQLite |
| [pikvm/pikvm](https://github.com/pikvm/pikvm) | 10,652★ | `GPL-3.0` | [pikvm.org](https://pikvm.org) | Controlador `kvmd` |
| [sipeed/NanoKVM](https://github.com/sipeed/NanoKVM) | 6,667★ | `GPL-3.0` | [wiki.sipeed.com/nanokvm](https://wiki.sipeed.com/nanokvm) | Controlador `nanokvm_driver` |
| [jetkvm/kvm](https://github.com/jetkvm/kvm) | 5,596★ | `GPL-2.0` | [jetkvm.com](https://jetkvm.com) | Controlador `jetkvm_driver` |

Consulta [NOTICE.md](../NOTICE.md) y [LICENSE](../LICENSE).

---

<p align="center">
  <strong>Powered by <a href="https://im.codes">IM.codes</a></strong> ·
  <a href="https://github.com/im4codes/imcodes">Repo principal</a> ·
  <a href="https://aikvm.net">AIKVM.net</a> ·
  <a href="https://aidesk.to">AIDesk.to</a> ·
  <a href="https://github.com/im4codes/aikvm">im4codes/aikvm</a> ·
  <a href="https://github.com/im4codes/aidesk">AIDesk</a>
</p>
