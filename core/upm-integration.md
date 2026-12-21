# UPM integration provenance

- Upstream: https://github.com/arc2898/Universal-Package-Manager
- Imported commit: `bf8dbe49c360c3a15797fcf825d5405dac3ed3b4` ("new manager", 2026-11-19)
- Import method: source-tree copy (excluding .git) into `upm/` on 2026-12-19; `LICENSE` (MIT, © 2026 ARC) preserved verbatim. Re-import: `git -C upm-upstream fetch && git checkout bf8dbe4...` then re-copy, or add as submodule. Auditable path: this file + upstream commit hash.
- Inspected before modification: adapters (apt/dnf/pacman/rpm/xbps/zypper/snap/flatpak/brew/winget/choco/scoop/cargo/npm/pip/gem/portage/mas), core orchestration (concurrent search, explicit source selection, bulk ops), detectors, logger. Upstream tests passed before changes (`go test ./...`, `go vet`).

## FT changes (additive, no upstream behaviour removed on non-FT hosts)
- `internal/adapters/ftnative.go`: ft-pkgd socket client (search/install-local .ftpkg/remove, signed repo refresh with Ed25519 verify, artifact sha256 check, download from FT_PKG_REPO_URL).
- `internal/adapters/ftcompat.go`: compat-debian / compat-fedora via systemd-nspawn, ro-bind for local files.
- `internal/adapters/ft*.go` IsFTSystem(): /etc/os-release ID=ftlinux or /etc/ft-linux/release.
- `internal/core/core.go`: on FT systems register only ftnative+flatpak+compat adapters; InstallLocalFile routing (.ftpkg/.deb/.rpm, hard error otherwise — never host fallback); native preference ftnative on FT.
- `main.go`: `upm install-local <file>` command.
- New tests: adapters/ft_test.go, core/ft_test.go (fake daemon, argv, routing refusals).

## Gaps vs FT spec still open
- Compat rootfs creation/launch E2E (script in system/, launch test pending).
- Flatpak GUI/software-center integration beyond upstream CLI adapter.
- GUI frontend (FT Store) — deferred P3.
