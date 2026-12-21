# Migration Map — internal disk -> `ft-linux` partition organization

Date: 2026-12-20. Method: copy-first (source retained), fresh git repos at
current **working-tree** state (includes uncommitted installer/build fixes,
not only HEAD `d848065`). Partition: `/dev/sda3`, ext4, label `ft-linux`,
200.5 GiB, carved from the end of the existing NTFS data partition
(NTFS shrunk 931.5 GiB -> 731 GiB; data verified intact read-only after).

| Source (internal) | Destination (organization) | Notes |
|---|---|---|
| `ft-linux/docs/*.md`, `docs/requirements.yaml` | `ft-linux-docs/core/` | all core markdowns |
| `ft-linux/apps/ft-linux-installer/README.md` + `docs/*.md` | `ft-linux-docs/components/ft-linux-installer/` | mirror copies |
| `ft-linux/apps/ft-software/README.md` | `ft-linux-docs/components/ft-software/` | mirror copy |
| `ft-linux/upm/README.md` | `ft-linux-docs/components/upm/` | mirror copy |
| `ft-linux/README.md` | `ft-linux-docs/monorepo/` | mirror copy |
| `ft-linux/services/ft-pkg/` | `ft-pkg/` (repo) | Rust library |
| `ft-linux/services/ft-pkgd/` | `ft-pkgd/` (repo) | path dep `../ft-pkg` kept, works as siblings |
| `ft-linux/services/ft-console/` | `ft-console/` (repo) | Rust TUI |
| `ft-linux/services/ft-fetch/` | `ft-fetch/` (repo) | Rust |
| `ft-linux/services/ft-luma/` | `ft-luma/` (repo) | Rust |
| `ft-linux/services/ft-installer/` | `ft-installer/` (repo) | incl. uncommitted `bash exec -a` mkfs.btrfs fix |
| `ft-linux/apps/ft-linux-installer/` | `ft-linux-installer/` (repo) | verbatim owner archive |
| `ft-linux/apps/ft-software/` | `ft-software/` (repo) | verbatim; APT/DNF backend must be adapted before shipping (see core/inspected-archives.md) |
| `ft-linux/upm/` | `upm/` (repo) | Go frontend |
| `ft-linux/system/` | `ft-linux-system/` (repo) | units/configs |
| `ft-linux/build/` + `bootstrap/` + `sources/` | `ft-linux-build/{build,bootstrap,sources}/` (repo) | incl. uncommitted tzdata/gshadow/GRUB-EFI fixes |
| `/root/ft-linux/work/download-lfs*.sh` | `ft-linux-build/scripts/download/` | |
| `/root/ft-linux/assets/` (= `ft-linux/assets/`, verified identical) | `ft-linux-assets/` (repo) | 6 wallpapers + logo |
| `ft-linux/tests/` | `testing-debug/tests/` | local-only |
| `ft-linux/evidence/` | `testing-debug/evidence/` | local-only, incl. untracked VM runs |
| `/root/ft-linux/work/*.log` | `testing-debug/logs/` | local-only |
| `ft-linux/target/` | `local-builds/rust-target/` | local-only |
| `ft-linux/work-out/` | `local-builds/work-out/` | local-only ISOs/payloads |
| `/root/ft-linux/lfs-root/` | `local-builds/lfs-root/` | local-only; pseudo-FS contents (`dev/`,`proc/`,`sys/`) excluded, dirs kept |
| `/root/ft-linux/work/lfs-sources/` | `local-builds/lfs-sources/` | local-only tarball cache |
| `/root/ft-linux/upm-upstream/` | `local-builds/upm-upstream/` | local-only reference clone (own .git kept) |
| `ft-linux/.git` | `local-builds/monorepo-mirror.git` | local-only bare mirror; history archived, component repos start fresh |
| `ft-linux/{Cargo.toml,Cargo.lock,.gitignore,README.md,LICENSE}` + status/log/diff | `local-builds/monorepo-snapshot/` | provenance of pre-split state |
| `/home/arc/Downloads/ft-linux-installer.zip`, `FT-Software-0.1.0.tar.gz` | `local-builds/source-archives/` (+ `SHA256SUMS.txt`) | owner originals |
| Debian pool `ntfs-3g` + `libntfs-3g92` `.deb` (downloaded directly; apt/dpkg was wedged) | `local-builds/ntfs-3g-debs/` (+ sums) | extracted binaries in a scratch dir used for partition |

Empty/omitted: `ft-linux/release/` was empty. Internal source tree remains
untouched until owner-verified deletion.

## Known follow-ups (do next, in order)

1. Rewire absolute paths inside `ft-linux-build/` scripts (they reference
   `/root/ft-linux/...`) to the organization root on the `ft-linux` partition.
2. In `ft-pkgd/`, confirm `cargo test` with sibling `../ft-pkg`; generate/commit
   per-repo `Cargo.lock` where missing.
3. Continue the paused installer milestone: rebuild payload/ISO from the new
   location, rerun `tests/vm-install-from-live.py` (now under
   `testing-debug/tests/`), then BLFS-1 (GLib/Polkit/NetworkManager prereqs).
4. Repair host dpkg: an orphaned dpkg maintainer script (systemctl hang)
   still holds the lock from the wedged apt run; finish with
   `dpkg --configure -a` once killed, or reinstall ntfs-3g from
   `local-builds/ntfs-3g-debs/ntfs-3g.deb` via downloaded-file route.
