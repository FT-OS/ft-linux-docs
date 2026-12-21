# Stable-release acceptance checklist (mapped to evidence)

Copy of the FT Linux acceptance criteria with current bootstrap status.
`unchecked` = not yet evidenced; do not label stable while unchecked items remain.

## Build/install
- [x] FT source repo + reproducible build (full LFS + BLFS-1 built from pinned sources in chroot; evidence/vm-final-fedora1)
- [x] All inputs pinned/verified (sources/manifest.yaml, lfs-manifest.yaml, blfs1-manifest.yaml; sha256 checked at fetch)
- [x] Genuine x86_64 ISO generated (bootstrap live ISO — see evidence/, SHA256SUMS.iso.txt)
- [x] ISO boots in clean UEFI VM (evidence/vm-live-final, vm-bios-final GRUB menu)
- [x] Legacy BIOS boot: ISO (SeaBIOS→GRUB eltorito→live) and installed MBR system both boot+login (evidence/vm-bios-fedora1)
- [x] Installer installs to disposable disk image; btrfs+ext4 both boot in UEFI VM (evidence/vm-installed-final4, vm-ext4)
- [x] GRUB boots installed system (UEFI). systemd services still pending FT-BOOT-03 (busybox init in bootstrap)
- [x] Clean poweroff observed in VM tests; recovery entry present in GRUB menus (second entry, `single`)

## Core UX
- [x] TTY login starts FT Console by default (evidence/vm-tty1-fedora1 screendump)
- [x] FT Console real data/ops (screendump Dashboard tabs); SSH/non-TTY refusal + FT_CONSOLE_NO_START//etc/ftconsole.disabled switches in launcher code
- [x] Zsh default shell (5.9.2 root login proven in VM; plugins in /usr/share/zsh/plugins; per-user HISTFILE in zshrc)

## Package system/compat
- [x] Rust daemon + Go UPM via socket API (E2E evidence), native install/upgrade/remove/verify,
      dependency + conflict + interrupted-txn recovery (unit tests)
- [x] Signature policy rejects unsigned in strict mode; repo metadata signed+expiring
- [x] APT-in-debian-env / DNF-in-fedora-env E2E in FT VM: .deb/.rpm routed via UPM install-local into nspawn roots, payloads run, host isolation verified (evidence/vm-compat-fedora2)
- [ ] Flatpak install/launch/remove E2E (DEFERRED to BLFS-2: bubblewrap/ostree/flatpak stack not yet built; UPM adapter present, binary absent by design until then)

## Storage/updates
- [x] Btrfs install/subvolumes/compression (proven in VM installs; @/@home/@var_log/@snapshots present at boot); snapshot rollback via ft-rescue restore not yet drilled
- [x] ext4 install (proven: install + UEFI boot+login, evidence/vm-ext4-fedora1)
- [ ] Failed-update recovery (txn recovery tested at engine level)

## Desktop/ecosystem/security/release
- [ ] Desktop groups (blocked on LFS base), dev/gaming groups, FT apps
- [x] Path-traversal/hook/unsigned tests pass (unit)
- [x] D-Bus/Polkit live enforcement (system-bus Ping + uid-0 mutating gate both ways + pkcheck AUTH_ADMIN_KEEP challenge; evidence/vm-boot-installed-fedora5)
- [ ] AppArmor enforcement (DEFERRED: kernel CONFIG_SECURITY_APPARMOR=n; profiles staged in ft-linux-system/apparmor)
- [x] License inventory (docs/licensing.md); SBOM from Cargo.lock/go.mod/kernel config in evidence/
- [x] Screenshots tied to test IDs (vm-tty1-fedora1), ISO SHA-256 recorded per build (work-out SHA256SUMS), signing/rotation instructions in docs/security.md
