<p align="center">
  <img src="../assets/im.png" alt="IM.codes Logo" width="64" />
</p>

<h1 align="center">AIKVM / AIKVM.net</h1>

<p align="center">
  <strong>人間と AI コーディングエージェントのための BIOS レベル IP-KVM — 約 $15 から</strong>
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
  <strong>日本語</strong> ·
  <a href="./README.ko.md">한국어</a> ·
  <a href="./README.es.md">Español</a> ·
  <a href="./README.ru.md">Русский</a>
</p>

---

**AIKVM**（[**AIKVM.net**](https://aikvm.net)）は [**IM.codes**](https://im.codes) のハードウェア / BIOS レベル IP-KVM レイヤーです（[**AIDesk.to**](https://aidesk.to) / [`im4codes/aidesk`](https://github.com/im4codes/aidesk) と連携）。約 $15 の **AIKVMbox**、または既存の **One-KVM**・**PiKVM**・**NanoKVM**・**JetKVM** を、人間と AI エージェントの両方が操作できる低遅延 WebRTC コンソールへ変えます。

> **リポジトリ構成:** 本リポジトリはドキュメントおよびランディングページ専用ポータルです。ランタイムコード（`crates/imcodes-edge/src/kvm/`、`crates/imcodes-aikvm-bridge/`、`scripts/aikvm-lan-provision.mjs`）は [`im4codes/imcodes`](https://github.com/im4codes/imcodes)（BSL 1.1）にあります。

## 実機スクリーンショット

| `1920×1080` ネイティブ `V4L2 M2M` H.264 コンソール | 仮想メディア（Virtual Media / MSD） |
| --- | --- |
| ![AIKVM Control Console H.264](../assets/aikvm-control-h264.png) | ![AIKVM Virtual Media MSD](../assets/aikvm-virtual-media.png) |

***AIKVMbox**（`V4L2 + HID`、`H.264 Native V4L2 M2M`、`1920×1080`）上で取得。デバイス ID はマスク済みです。*

## アーキテクチャと約 $15 構成

![AIKVM Hardware and Control Topology](../assets/aikvm-topology.svg)

| 部品 | 仕様 / 用途 | 参考価格 |
| --- | --- | --- |
| 中古 **OneCloud** | Amlogic S805 · 1GB RAM · 8GB eMMC · GbE | **$4–8**（¥20–50） |
| **MS2109** HDMI→USB キャプチャ | 最大 `1920×1080` 映像取得 | **$5–6**（¥30–40） |
| ケーブル類 | USB オス-オス（OTG HID）、HDMI、LAN（任意 GPIO ATX 配線） | **約 $2–4** |
| **合計** | BIOS レベル帯域外 IP-KVM | **約 $15**（100元以下） |

## 主な仕様ハイライト

| 項目 | 説明 |
| --- | --- |
| **`1080p · 最大 60 FPS`** | WebRTC P2P 直結は人為的な FPS 上限なし、リレーは帯域幅に応じて自動制御 |
| **`Hardware H.264`** | 低遅延で滑らかな映像、異常時は MJPEG に自動切替・自動復旧 |
| **`~$15 AIKVMbox`** | BIOS レベル制御、仮想 ISO、ATX 電源、USB HID |
| **`7.5 MB`** | 単一の静的バイナリ、システム依存ゼロ、プラグアンドプレイ |

*キャプチャカードはネイティブ最大 60Hz（1080p/720p）対応。実際のフレームレートはハードウェア性能により異なります（ARMv7 / ARM64 / x86）。*

- **最新アップデート：** One-KVM SQLite 設定を自動認識するネイティブ `/dev/gpiochipN` ATX、7 段階ハードウェアシリアル自動命名・紐付け、初回パスワード設定ウィザードをスキップして root Shell に入る Armbian ターミナル、`imcodes-aikvm-bridge` CDC-ACM IME バイパス直接入力 + UI ツリー、対象 OS 検出・記憶とクロス OS キーマップ整合、映像領域を圧迫しない固定 1 行ステータスバー。

## 主な機能

- **ネイティブ `V4L2` キャプチャ & `V4L2 M2M` H.264:** ハードウェアエンコードに加え、障害時の **MJPEG 自動フォールバック**とバックオフ復旧に対応。
- **ドライバレス HID / 仮想 MSD:** USB OTG ConfigFS **HID**（または **CH9329**）と ISO マウント（`https://`、`smb://`、`nfs://`）。
- **ATX 電源制御:** `/dev/gpiochipN` 経由の電源操作と **One-KVM SQLite** ピン自動検出。
- **WebRTC P2P / TURN:** パブリック IP・ポート開放不要でブラウザ / デスクトップ / iPad / iPhone から操作。
- **マルチバックエンド互換:** **One-KVM v2**、**PiKVM (`kvmd`)**、**NanoKVM**、**JetKVM**、ネイティブ **`V4L2 + HID`**。
- **`imcodes-aikvm-bridge`:** USB **CDC-ACM** シリアル経由（`/dev/ttyGS0` ↔ `usbser.sys` `COMx`）で `ui_tree` と IME 非依存 `type_text` を提供。

## クイックスタート

### 最速：One-KVM Web Terminal でワンライン実行（推奨）

1. **AIDesk のダウンロード画面を開く：** [IM.codes](https://im.codes) / [AIDesk.to](https://aidesk.to)（またはセルフホストの [`im4codes/imcodes`](https://github.com/im4codes/imcodes)）にログインし、**AIDesk → ダウンロード** を開きます。
2. **`ARMv7` インストールコマンドをコピー：** **`Linux ARMv7`（`AIKVMbox · ヘッドレス`）**（64 ビット ARM ボードの場合は `Linux ARM64`）を選び、1 行のインストールコマンドをコピーします。
3. **One-KVM Web Terminal で実行：** ブラウザで **One-KVM の Web Terminal** を開き、そのまま貼り付けて Enter を押すだけ（SSH クライアントやリポジトリのクローンは不要です）。
4. **コンソールを開く：** ノードが自動的にオンラインになり、ブラウザ / デスクトップアプリ / iPad / iPhone の IM.codes / AIDesk からすぐ操作できます。

### オプション / 上級者向け

- **LAN 一括プロビジョニング：** Web Terminal を使わずにスクリプトで一括導入する場合は、[`im4codes/imcodes`](https://github.com/im4codes/imcodes) の `scripts/aikvm-lan-provision.mjs` を利用できます。
- **オプションの Windows AI UI ブリッジ：** ターゲットの Windows に `imcodes-aikvm-bridge.exe` を配置し、ConfigFS で `acm.usb0` を有効化してください（詳細は [`crates/imcodes-aikvm-bridge/README.md`](https://github.com/im4codes/imcodes/blob/main/crates/imcodes-aikvm-bridge/README.md)）。

## オープンソース KVM 互換性・謝辞

**本リポジトリおよび IM.codes には GPL/AGPL ソースコードは一切含まれていません。**

| プロジェクト | Star | ライセンス | ドキュメント | 統合内容 |
| --- | --- | --- | --- | --- |
| [mofeng-git/One-KVM](https://github.com/mofeng-git/One-KVM) | 2,676★ | `AGPL-3.0` | [docs.one-kvm.cn](https://docs.one-kvm.cn) | `one_kvm_v2` 互換・SQLite ATX ピン自動検出 |
| [pikvm/pikvm](https://github.com/pikvm/pikvm) | 10,652★ | `GPL-3.0` | [pikvm.org](https://pikvm.org) | `kvmd` プロトコルドライバ |
| [sipeed/NanoKVM](https://github.com/sipeed/NanoKVM) | 6,667★ | `GPL-3.0` | [wiki.sipeed.com/nanokvm](https://wiki.sipeed.com/nanokvm) | `nanokvm_driver` プロトコルドライバ |
| [jetkvm/kvm](https://github.com/jetkvm/kvm) | 5,596★ | `GPL-2.0` | [jetkvm.com](https://jetkvm.com) | `jetkvm_driver` プロトコルドライバ |

詳細は [NOTICE.md](../NOTICE.md) と [LICENSE](../LICENSE) を参照してください。

---

<p align="center">
  <strong>Powered by <a href="https://im.codes">IM.codes</a></strong> ·
  <a href="https://github.com/im4codes/imcodes">メインリポジトリ</a> ·
  <a href="https://aikvm.net">AIKVM.net</a> ·
  <a href="https://aidesk.to">AIDesk.to</a> ·
  <a href="https://github.com/im4codes/aikvm">im4codes/aikvm</a> ·
  <a href="https://github.com/im4codes/aidesk">AIDesk</a>
</p>
