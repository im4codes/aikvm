# Notice & Third-Party Acknowledgements

## Repository Scope

This repository (`im4codes/aikvm`) is the public **documentation and landing-page portal** for **AIKVM**, powered by [IM.codes](https://im.codes).

The AIKVM runtime components (`crates/imcodes-edge/src/kvm/`, `crates/imcodes-aikvm-bridge/`, and provisioning scripts) live in the main repository:

- **IM.codes Main Repository**: <https://github.com/im4codes/imcodes> (Business Source License 1.1 / BSL 1.1)
- **Website**: <https://im.codes>
- **Companion Software Remote Desktop**: **AIDesk / AIDesk.to** — <https://github.com/im4codes/aidesk>

No BSL 1.1 runtime source code, GPL code, or AGPL code is copied into this repository.

## Open-Source KVM Compatibility & Acknowledgements

AIKVM interoperates with and credits the following open-source IP-KVM projects for protocol compatibility and community hardware ecosystems. **No source code from any GPL or AGPL project below is copied or bundled in this repository or in IM.codes.**

| Project | Repository | Docs / Website | License | GitHub Stars* | Relationship |
| --- | --- | --- | --- | --- | --- |
| **One-KVM** | [mofeng-git/One-KVM](https://github.com/mofeng-git/One-KVM) | [docs.one-kvm.cn](https://docs.one-kvm.cn) | `AGPL-3.0` | 2,676★ | Protocol compatibility (`one_kvm_v2`, SQLite ATX pin auto-detection) |
| **PiKVM** | [pikvm/pikvm](https://github.com/pikvm/pikvm) | [pikvm.org](https://pikvm.org) | `GPL-3.0` | 10,652★ | Protocol compatibility (`kvmd` driver) |
| **NanoKVM** | [sipeed/NanoKVM](https://github.com/sipeed/NanoKVM) | [wiki.sipeed.com/nanokvm](https://wiki.sipeed.com/nanokvm) | `GPL-3.0` | 6,667★ | Protocol compatibility (`nanokvm_driver`) |
| **JetKVM** | [jetkvm/kvm](https://github.com/jetkvm/kvm) | [jetkvm.com](https://jetkvm.com) | `GPL-2.0` | 5,596★ | Protocol compatibility (`jetkvm_driver`) |

\* Star counts recorded as of repository publication snapshot.

- **Remote Computer Use (RCU) Portal**: <https://github.com/im4codes/remote-computer-use>
