# FT Linux architecture (as implemented in this bootstrap build)

## Identity
FT Linux is an independent x86_64 distribution. Target base: LFS 12.4 (stable)
+ BLFS (stable), glibc, systemd, GRUB, Btrfs default. This repository
currently contains a **bootstrap prototype**: a live/installable image built
from a pinned stable kernel (6.18.68 LTS) and a statically linked BusyBox
userland (built from source), plus FT's own Rust/Go components. It proves
boot, install, package transactions, UPM and FT Console paths. It is **not**
yet the full LFS/systemd release (see FT-BOOT-03 in requirements.yaml).

## Components
- `services/ft-pkg` (Rust): .ftpkg format, Ed25519/sha256 verification,
  dependency resolver, journalled transactional engine with crash recovery.
- `services/ft-pkgd` (Rust): privileged daemon. Unix-socket JSON API is the
  tested core; D-Bus interface XML (`system/org.ftlinux.Package.xml`) defines
  the production D-Bus surface with Polkit rules (`system/polkit/`).
  Mutating socket ops require uid 0 peer credentials unless an explicit
  dev flag is passed.
- `upm/` (Go, from arc2898/Universal-Package-Manager @ bf8dbe4, MIT):
  unified frontend. On FT systems it registers only `ftnative`, Flatpak and
  the two compat adapters — never host apt/dnf. `ftnative` talks to
  ft-pkgd's socket; it cannot write protected paths.
- Compat (`compat-debian`, `compat-fedora`): systemd-nspawn containers with
  roots under `/var/lib/ftcompat/{debian,fedora}`. Local .deb/.rpm files are
  read-only bind-mounted into the container. See `system/ft-compat-create.sh`.
- `services/ft-console` (Rust/Ratatui): TTY dashboard from live /proc, /sys
  and argv diagnostic tools. SSH/non-TTY autostart refused in code and in
  `system/ft-console-launcher.sh`.
- `services/ft-installer` (Rust): GPT + ESP + swap + Btrfs/ext4 root,
  subvolumes, GRUB EFI, fstab, users. Destructive actions need an explicit
  `--confirm <basename>` and refuse the running host disk by default.
- Kernel: pinned upstream stable 6.18.68 (`sources/manifest.yaml`),
  defconfig + Btrfs/ext4/VFAT/squashfs/virtio/serial enabled.

## Trust boundaries
1. ft-pkgd (root) is the only writer of FT-owned package files.
2. UPM (user or root) may only ask ft-pkgd; the daemon re-verifies
   signatures, hashes, paths, conflicts and dependencies.
3. Compat containers never get the host root writable; Flatpak keeps its
   own sandbox model.
4. Signing keys: dev keys are generated outside the repo (`keygen`), never
   committed. Production key creation/rotation/revocation: docs in
   `docs/security.md`.
