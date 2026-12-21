# FT Linux Organization

Top level of the FT Linux project organization. This folder is **not** a git
repository. Each component folder below it is a separate git repository,
except the two local-only folders (`testing-debug/`, `local-builds/`) which
are never committed.

Canonical location: partition labelled `ft-linux` (`/dev/sda3`, ext4),
mounted at `/mnt/ft-linux-org`, organization root
`/mnt/ft-linux-org/ft-linux-organization/`.

## Repositories

| Folder | Contents | Former monorepo path |
|---|---|---|
| `ft-pkg/` | Rust core package engine library | `services/ft-pkg/` |
| `ft-pkgd/` | Rust package daemon (socket + D-Bus `org.ftlinux.Package1`); path-depends on sibling `../ft-pkg` | `services/ft-pkgd/` |
| `ft-console/` | Rust ratatui TUI console | `services/ft-console/` |
| `ft-fetch/` | Rust native system fetch (`ft-fetch/1` JSON) | `services/ft-fetch/` |
| `ft-luma/` | Rust PSI/cgroup observer & governor (experimental) | `services/ft-luma/` |
| `ft-installer/` | Rust CLI installer engine (UEFI/BIOS, btrfs/ext4) | `services/ft-installer/` |
| `ft-linux-installer/` | GTK4 + Bash live-ISO installer (owner archive, adopted) | `apps/ft-linux-installer/` |
| `ft-software/` | GTK4 Python software centre (owner archive, backend adaptation pending) | `apps/ft-software/` |
| `upm/` | Go Universal Package Manager frontend | `upm/` |
| `ft-linux-system/` | systemd units, Polkit, skel, Zsh config, compat helpers | `system/` |
| `ft-linux-build/` | LFS build scripts, bootstrap check, pinned source manifests | `build/`, `bootstrap/`, `sources/` |
| `ft-linux-assets/` | Owner wallpapers (6) + logo -> `/usr/share/backgrounds/ft/` | `assets/` |

## Non-repository folders

- `ft-linux-docs/` — **this documentation folder (not a git repo).** All
  markdown know-how for every folder lives here: `core/` (former `docs/*.md`
  + `requirements.yaml`), `components/` mirrors (installer, FT Software,
  UPM, monorepo READMEs/docs). Start here.
- `testing-debug/` — local-only, never commit: VM/integration test harnesses
  (`tests/`), all VM evidence/logs (`evidence/`), build logs (`logs/`).
- `local-builds/` — local-only, never commit: Rust `target/`, ISO `work-out/`,
  built `lfs-root/`, downloaded `lfs-sources/`, upstream UPM reference clone,
  monorepo mirror (`monorepo-mirror.git`, history archive), monorepo snapshot
  (root manifests + uncommitted-patch record), owner source archives, and the
  directly-downloaded ntfs-3g `.deb` files used for partitioning.

## Rules

1. Code changes go in the component repository, not in the docs/local folders.
2. Documentation changes go in `ft-linux-docs/` (non-repo, backed up with the disk).
3. Anything bulky, generated, or test-only goes in `testing-debug/` or
   `local-builds/` — never into a component repository.
4. The original monorepo on the internal disk (`/root/ft-linux/`) is retained
   as the pre-move copy until the owner decides to delete it.

See `MIGRATION-MAP.md` for the exact source -> destination mapping and
verification record.
