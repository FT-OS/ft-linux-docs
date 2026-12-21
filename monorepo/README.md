# FT Linux

Independent x86_64 Linux distribution (LFS/BLFS-based target; this tree
currently ships a tested bootstrap build — see `docs/architecture.md`
and `docs/requirements.yaml` for exact implemented/tested/blocked status).

## What is implemented and tested

- Rust package engine + privileged daemon (`ft-pkgd`): signed .ftpkg
  format, dependency resolution, transactional install/remove with
  crash recovery, signed repositories.
- Universal Package Manager (Go, upstream @ bf8dbe4, MIT) integrated in
  `upm/` with an FT-native daemon adapter and isolated Debian/Fedora
  compat adapters (systemd-nspawn). On FT systems UPM never touches the
  host root with apt/dnf.
- FT Console (Rust/Ratatui TTY dashboard, real /proc data).
- FT installer (GPT, Btrfs subvolumes or ext4, GRUB EFI) with explicit
  destructive-operation guards.
- Bootstrap live ISO builder (pinned kernel 6.18.68 + static BusyBox):
  `build/build-live-image.sh`.

## Quick start (dev host)

```sh
bootstrap/check-host.sh
cargo test -p ft-pkg
(cd upm && go test ./...)
./target/debug/ft-pkgd keygen --write-secret /tmp/repo.key
```

Full LFS base build, VM evidence and known limitations:
`docs/requirements.yaml`, `docs/acceptance.md`, `evidence/`.
