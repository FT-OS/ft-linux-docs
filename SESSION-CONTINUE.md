# SESSION CONTINUE — FT Linux (written 2026-12-20, before host OS reinstall)

Read this file first in the new session. It is the handoff state for the
FT Linux work. Live details: `README.md` (index), `MIGRATION-MAP.md`
(source->destination map) in this same `ft-linux-docs/` folder.

## 0. Where everything is

- New home partition: `/dev/sda3`, ext4, **label `ft-linux`**, 200.5 GiB.
  Mounted in old OS at `/mnt/ft-linux-org`. Organization root:
  `/mnt/ft-linux-org/ft-linux-organization/`.
- Same disk `/dev/sda`: `sda1` 16 MiB MSR; `sda2` NTFS **731 GiB, owner's
  important personal data — DO NOT DELETE/FORMAT**. It was shrunk from
  931.5 GiB to make room; verified intact read-only after shrink. Windows
  may schedule a chkdsk on next boot (ntfsresize schedules it) — let it run.
- Internal NVMe `/dev/nvme0n1` = old OS, to be wiped only AFTER step 1.

## 1. FIRST: verify the copy before deleting anything

Old OS source (pre-wipe): `/root/ft-linux/` (~43 GiB: monorepo `ft-linux/`,
built `lfs-root/`, `work/`, `assets/`, `upm-upstream/`).

The organized copy completed successfully (rc=0) on 2026-12-20 and was
verified: all small source trees diff-identical to destinations, mirror at
`d848065`, uncommitted fixes present in destination (`ft-installer` `exec -a`
fix, build tzdata/gshadow/GRUB-EFI fixes). Before wiping, re-confirm in the
old OS (or compare against the mirror below after reinstall):

```bash
tail -20 /tmp/organize.log          # expect: DONE organize-copy
du -sh /mnt/ft-linux-org/ft-linux-organization/*
du -sh /root/ft-linux/*                       # source sizes, should match categories
```

Destination size sanity: repos are tiny (<1 MiB each except assets 11 MiB);
`testing-debug/` ~288 MiB; `local-builds/` ~40 GiB (rust-target 2.3G,
work-out 16G, lfs-sources ~3.6G, lfs-root ~20G).

Safety net regardless: `local-builds/monorepo-mirror.git` (bare mirror of
the full monorepo history at HEAD `d848065`) + `local-builds/monorepo-snapshot/`
(root Cargo manifests + `status.txt`/`log.txt`/`uncommitted.patch`).

**Only wipe the internal disk after this verification passes.**

## 2. Organization layout (summary — details in README.md / MIGRATION-MAP.md)

- `ft-linux-docs/` — NON-REPO. All markdowns/know-how. Start here.
- Repos (fresh git, initial commit by `init-repos.sh`): `ft-pkg`, `ft-pkgd`
  (path-dep `../ft-pkg`), `ft-console`, `ft-fetch`, `ft-luma`, `ft-installer`
  (Rust, split from the old workspace; uncommitted fixes included),
  `ft-linux-installer` + `ft-software` (owner archives, verbatim),
  `upm` (Go), `ft-linux-system`, `ft-linux-build`, `ft-linux-assets`.
- `testing-debug/` — local-only, never commit (tests/, evidence/, logs/).
- `local-builds/` — local-only, never commit (target/, work-out/, lfs-root/,
  lfs-sources/, upm-upstream/, monorepo mirror/snapshot, source archives,
  ntfs debs, migration-scripts/).
- Migration helper scripts are preserved in `local-builds/migration-scripts/`
  (`organize-ft-linux.sh`, `init-repos.sh`) — the `/tmp` originals do not
  survive a reinstall. If repos are not yet git-initialized, run `init-repos.sh`.

## 3. Project state (what was already built/proven — do not redo)

FT Linux = independent x86_64 LFS 12.4-stable + FT kernel **6.18.68 LTS**,
systemd 257.8, Rust `ft-pkg`/`ft-pkgd` (socket + zbus D-Bus `org.ftlinux.Package1`),
Go UPM frontend, FT Console (tty1 autostart screenshot-verified), Zsh default shell.

Verified: installed-system UEFI btrfs + ext4 boots/logins (`10.0.2.15` DHCP),
BIOS boot, LFS live ISO boots/logs in (empty live root password), UPM reaches
ft-pkgd. Owner's `validate-rootfs.py` (in `ft-linux-installer/scripts/`) now
PASSES the payload after fixes it found (FT `/etc/os-release` ID=ftlinux,
tzdata+tzcode, `/etc/gshadow`, `/boot/config*`, GRUB x86_64-efi modules).
Evidence: `testing-debug/evidence/`.

**Paused milestone (installer end-to-end):** `ft-installer` tarball payload now
extracts directly to target (no tmpfs temp copy); `mkfs.btrfs` argv0 fixed via
`bash exec -a` (installed binary built). NOT yet re-proven end-to-end.
Next: rebuild payload+ISO from new location, rerun install-from-live test
(`testing-debug/tests/vm-install-from-live.py`), boot installed target.

Order of work (owner rules): finish CLI/systemd system -> Xorg+Wayland
compositors -> SDDM+GDM+LightDM -> DM themes -> GNOME-or-KDE. Stability
before features; test every milestone. No GUI work before CLI milestone.

Gotchas: `ft-linux-build/` scripts still contain pre-move absolute paths
(`/root/ft-linux/...`) — rewire to the org root first. `ft-software` as-is
uses host APT/DNF via a pkexec helper — FORBIDDEN for FT (compat only inside
nspawn roots); backend rewrite required (see `core/inspected-archives.md`).
VM test root password (test-only): `testft123`. Git identity used:
`FT Linux Dev <dev@ft-linux.local>`.

## 4. Host OS decision: Fedora vs Debian (recommendation given to owner)

**Recommendation: Fedora Workstation.** Newest GCC/kernel/QEMU/meson/Rust/Go
toolchains match LFS/BLFS hosts with less friction; dnf is native for the
Fedora compat environment; escapes the wedged apt/dpkg state. Caveats:
6-month release cadence (upgrade ~2x/year), set SELinux permissive during
LFS chroot work (`sudo setenforce 0`), install third-party codecs as needed.
Choose **Debian stable** (NOT sid/testing) instead only if set-and-forget
multi-year stability outweighs toolchain freshness.

Host packages (Fedora): `@development-tools`, `gcc gcc-c++ make cmake meson
ninja-build cargo rust golang python3 python3-gobject gtk4-devel libadwaita-devel
qemu-system-x86_64 xorriso mtools dosfstools parted e2fsprogs btrfs-progs rsync
curl wget git jq debootstrap` (debootstrap for Debian compat nspawn roots).
(Debian equivalents via apt: build-essential, cargo, golang-go, qemu-system-x86,
xorriso, mtools, dosfstools, btrfs-progs, debootstrap, python3-gi gir1.2-gtk-4.0.)

## 5. Immediate next steps in new OS

1. Mount `ft-linux` partition; verify org tree (step 1 sizes; `git -C` each repo `log -1`).
2. Run/confirm `init-repos.sh` results; copy `README.md`/`MIGRATION-MAP.md` from
   `local-builds/migration-scripts/` staging if not yet in `ft-linux-docs/`
   (they should already be installed there by the previous session).
3. Rewire `ft-linux-build/` absolute paths; rebuild payload+ISO; rerun
   install-from-live VM test; boot installed system. Commit fixes per-repo.
4. BLFS-1: GLib + Polkit (duktape already fetched in sources) + NetworkManager prereqs.
5. Keep `testing-debug/` for all new VM evidence/logs; never commit it.

## Addendum 2026-12-20 (Fedora 45 host, session continuation)

- Host: Fedora 45; org mounted at `/run/media/arc/ft-linux` (udisks
  automount; build scripts derive the org root from their own path, so the
  mount point does not matter). Repos/docs chowned to `arc`; `local-builds/`
  stays root-owned (payload/ISO builds run via sudo to preserve rootfs
  ownership).
- MIGRATION-MAP follow-up 1 done: `ft-linux-build` rewired to organization
  layout (`c843971`, `e0121da`, `e472873`); `ft-linux-system` fixes `63ccbdd`
  (ft-luma `ReadWritePaths=/run`, zshrc invalid option removed);
  `ft-installer` `537cabd` (prefer real `/usr/bin/mkfs.btrfs`).
- **Paused installer milestone PROVEN end-to-end**: payload + LFS ISO rebuilt
  from the new location (ISO SHA256 `167693bbf172…`), install-from-live
  completes (btrfs), installed system boots and logs in (root/`testft123`),
  `systemctl is-system-running` = `running`, ft-pkgd/ft-luma/dbus active.
  Evidence: `testing-debug/evidence/vm-install-from-live-fedora2/`,
  `vm-boot-installed-fedora2/`.
- Root cause found en route: payload script symlinked `/usr/sbin/mkfs.btrfs`
  to the multicall `btrfs` (no argv0 dispatch in btrfs-progs v6.14; rejects
  `-f` with exit 129). Upstream ships a separate real binary at
  `/usr/bin/mkfs.btrfs`; symlink now points there.
- Next: BLFS-1 (GLib + Polkit + NetworkManager prerequisites), then compat
  E2E (debian/fedora nspawn roots). Test harness notes: keep QEMU
  socket/output paths short (<108 chars);
  `vm-boot-installed.py` boots installed disks.

## Addendum 2026-12-21 — CLI milestone complete

BLFS-1 built (pcre2, GLib, duktape, Linux-PAM, Polkit, libnl, libndp,
libmnl/libnftnl/nftables, libxml2/libxslt, NetworkManager; pins in
`ft-linux-build/sources/blfs1-manifest.yaml`). NetworkManager is the
default networking stack (systemd-networkd service+socket masked).

Proven end-to-end in VMs (evidence under `testing-debug/evidence/`):
UEFI btrfs + ext4 install/boot/login (`vm-final-fedora1`,
`vm-ext4-fedora1`); BIOS ISO boot + MBR installed boot
(`vm-bios-fedora1`); FT Console on tty1 with live data
(`vm-tty1-fedora1`); D-Bus system-bus Ping + uid-0 mutating gate both
ways + Polkit AUTH_ADMIN_KEEP challenge (`vm-boot-installed-fedora5`);
Debian+Fedora compat: apt/dnf metadata, UPM search both envs,
install-local .deb/.rpm routed into nspawn roots and payloads run,
host isolation verified (`vm-compat-fedora2`); UPM native signed-repo
install/run/remove (`vm-upm-fedora1`); ft-rescue list/inspect/health
from live ISO (`vm-rescue-fedora1`); zsh 5.9.2 default + plugins.

Notable fixes: payload `mkfs.btrfs` symlink to the real binary;
ISO BIOS image via `grub-mkimage -O i386-pc-eltorito` (plain i386-pc
lacks the cdboot stub and hung); ft-luma/ft-pkgd sandbox
ReadWritePaths (enumerated, `+`-prefixed for optional dirs);
UPM ftnative downloads into `/var/lib/ftpkg/packages` (daemon
PrivateTmp hid /tmp); installer firmware auto-detect; compat roots
need resolv.conf as a regular file (Fedora stub symlink dangles).

Explicitly deferred (documented in requirements/acceptance):
Flatpak stack (BLFS-2: bubblewrap/ostree/flatpak + TLS deps) and
AppArmor enforcement (kernel `CONFIG_SECURITY_APPARMOR=n`).
Snapshot-rollback and interrupted-update *live* drills remain
engine-tested only. GUI work stays behind the owner order:
compositors (Xorg+Wayland) → SDDM/GDM/LightDM → DM themes →
GNOME-or-KDE.

VM test workspace: use `/home/arc/vmtest/` (NVMe), NOT `/tmp`
(tmpfs quota killed a run; socket paths stay <108 chars there too).
