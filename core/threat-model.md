# FT Linux threat model (summary, v0.1 bootstrap)

| Threat | Control | Status/test |
|---|---|---|
| Malicious/compromised repo metadata | Ed25519-signed repo.json with expiry; UPM verifies signature when FT_PKG_PUBKEY set and refuses unsigned metadata in strict mode; artifact sha256 bound in signed index | Implemented; daemon E2E |
| Tampered/malicious packages | Per-file SHA-256 in signed control.json; daemon recomputes payload hashes before install | Unit tests (checksum_tamper_*) |
| Archive path traversal / symlink escape | Entry validation (no absolute/`..`/device/fifo; symlink targets validated; payload prefix `data/` enforced), destination joins under target root | Unit tests (traversal_*); builder also rejects |
| Malicious hooks | Hooks must be listed with sha256 in control; policy `allow_hooks=false` default in strict; hooks run via `/bin/sh <file>` argv (no shell string), env-scrubbed vars FT_PKG_*, cwd=target root, logged in journal; hook failure rolls back transaction | Implemented (ft-pkg); policy tests partial |
| Privilege escalation via daemon API | Unix socket msg requires uid 0 for mutating ops (SO_PEERCRED checked); D-Bus policy + Polkit rules shipped in system/; UPM has no direct-write path | Socket E2E; D-Bus auth annotated as production-integration item |
| Compat escape / overbroad mounts | nspawn with own rootfs; local files `--bind-ro` to /ftcompat/incoming; no host-root bind; containers run as container root only | Argv unit tests; full launch test pending (FT-UPM-02) |
| Compromised signing keys | Keys generated locally, mode 0600 secret, never in repo/logs; rotation = new keypair + signed repo re-issue + pubkey update via signed metadata; revocation = expire old index (short expiry 90d) + publish new pubkey out-of-band. Compromise recovery: treat all packages signed after compromise window as untrusted, rebuild repo, roll keys | Procedure here; keygen implements generation |
| Interrupted/malicious updates | Journalled txn + pending-txn file written before mutation; backups of overwritten files; recovery on next Engine open; DB written via tmp+rename | Unit test interrupted_transaction_recovers |
| Untrusted shell config as root | System zsh plugins are root-owned packaged files under /usr/share/zsh/plugins; root zshrc loads only system plugin paths; user-writable plugin dirs not sourced for root | system/zsh/ configs |
| Unsafe installer target | Explicit --target + --confirm basename equality; refuses running host disk unless explicit override flag; tests use loop images only | Implemented; VM test pending evidence |
| Build-host compromise / source substitution | Pinned versions + sha256 in sources/manifest.yaml; kernel tarball sha256 verified at fetch (build scripts); signatures recorded where upstream provides them | Implement in build scripts; verified for kernel/busybox in this build |

Residual risks (explicit): D-Bus/polkit enforcement on a real FT system is
shipped as policy files but not yet exercised against a live system D-Bus
(FT-BOOT-03 pending); AppArmor profiles are specified in docs/security.md
but enforcement tests await a systemd base; Btrfs snapshot rollback is a
filesystem aid, not package-consistency proof — ft-pkgd DB/journal remains
the transaction authority.
