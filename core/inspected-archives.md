# Owner-supplied archives — inspection record (2026-12-20)

Source files (owner: /home/arc/Downloads/, received via Downloads):
- `ft-linux-installer.zip` — 39 KiB, SHA-256 `273c7a780f6564e522fedcf5675301455900f7f647c026e57332a7a3b70e832d`
- `FT-Software-0.1.0.tar.gz` — 20 KiB, SHA-256 `2ea98fd633bc60ec5b4ca26d396bebb79c6c09f2036a45805974480ce3703d26`

Both trees are **source-only** (no binaries; verified with `file` over all
24 files), MIT-licensed (© 2026 FT Linux contributors). Copied verbatim into
`apps/ft-linux-installer/` and `apps/ft-software/`. Nothing was executed
from them during inspection except the installer's read-only
`validate-rootfs.py` run against our payload (below).

## ft-linux-installer verdict: ADOPT (adapted) for the graphical installer milestone
- GTK4/PyGObject frontend (704 lines) + 993-line Bash backend
  (`set -Eeuo pipefail`, JSON config via jq, phased preflight incl.
  loopback-image filesystem/mount-option tests, GPT table verified on a
  sparse temp image before touching the real disk, lock+phase state,
  manual/alongside mode, os-prober discovery, optional swap, GRUB
  skip, full user/locale/keymap config). No eval/sh -c patterns found.
- Covers most of TODO FT-INST-TUI-01 plus manual partition mode, which
  our Rust installer lacks. Integration requirements before use:
  live env must provide jq, os-prober, efibootmgr, GTK4 stack (all BLFS
  desktop-stage packages — after CLI milestone); its rootfs path
  contract (`/run/ftlinux/rootfs`) and GRUB approach (grub-install)
  must be reconciled with our payload tarball + grub-mkimage flow;
  its validator should be adopted immediately (see below).
- Immediate use made: `validate-rootfs.py` run against our LFS payload
  found three real gaps, all fixed: missing FT `/etc/os-release`,
  missing tzdata, missing kernel config in /boot. Validator re-run is
  now part of payload QA (target: clean pass).

## FT-Software verdict: ADAPT (backend rewrite required) for FT Store
- GTK4/libadwaita Python software centre: AppStream catalog reader,
  Flatpak listing, local .deb/.rpm inspection, AppImage registration,
  narrow pkexec helper with fixed operations + argument validation
  (well-written; no shell-string execution).
- **Blocking architecture conflict as-is:** it installs .deb via APT
  and .rpm via DNF on the *host root* through its pkexec helper. FT
  policy forbids this (APT/DNF only inside compat environments; native
  packages only via ft-pkgd). Its own README documents the cross-database
  dangers honestly.
- Reusable: UI shell, AppStream catalog, Flatpak listing, collision
  warnings, helper validation patterns. Required adaptation (desktop
  milestone): replace backends with FT-native (ft-pkgd D-Bus/socket via
  UPM FtnativeManager semantics) + compat-environment routing for
  .deb/.rpm (UPM InstallLocalFile) + Flatpak via UPM; drop host apt/dnf
  and the pkexec helper for package ops (keep it, if at all, only for
  repo-source file edits behind PolicyKit).
- Toolkit note: GTK4/libadwaita vs ADR-001 Qt6/QML decision — FT Store
  may remain GTK4 as a documented per-app exception (upstream GNOME
  stack) OR be ported; decision deferred to desktop milestone with
  both costs judged then. Do not ship FT-Software as-is.
