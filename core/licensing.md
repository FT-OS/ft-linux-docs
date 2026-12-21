# License inventory (bootstrap build)

| Component | License | Source | Notes |
|---|---|---|---|
| FT-owned code (services/, build/, system/, docs/) | MIT (see LICENSE) | this repo | — |
| UPM + adapters | MIT © 2026 ARC | github arc2898/Universal-Package-Manager @ bf8dbe4 | LICENSE preserved in upm/ |
| Linux kernel 6.18.68 | GPL-2.0-only | kernel.org | COPYING in kernel tree |
| BusyBox 1.37.0 | GPL-2.0-only | busybox.net | static binary built from source |
| Zsh 5.9.2 + plugins | MIT/BSD variants per plugin | zsh.org / upstream repos | packaged as system files only |
| GRUB 2.14 (dev host modules) | GPL-3.0+ | gnu.org | bootloader modules in ISO |
| Rust crates (serde, tar, sha2, ed25519-dalek, ratatui, crossterm, libc, rand_core, thiserror) | MIT/Apache-2.0 per crate | crates.io | Cargo.lock records exact versions |
| Go stdlib + module (no external deps in UPM) | BSD-3-Clause (Go) | go.dev | upstream go.mod only |

No proprietary firmware, codecs or vendor drivers are bundled.
NVIDIA/Steam/proprietary gaming components remain optional user-fetched
items (docs/roadmap.md). Firmware blobs for hardware support are not
redistributed in this bootstrap image beyond what the upstream kernel
source tree itself contains under linux-firmware licensing — a full
firmware audit is required before any stable release (FT-REL-01).
