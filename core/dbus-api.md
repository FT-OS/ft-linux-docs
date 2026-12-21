# FT package daemon API (v1)

Interface: `org.ftlinux.Package1`
Object: `/org/ftlinux/Package1`
Policy: see `system/org.ftlinux.Package.xml` (D-Bus conf) and
`system/polkit/50-ftlinux-package.rules`. Mutating methods require
Polkit action `org.ftlinux.package.manage` (auth_admin_keep for
install/remove/upgrade). Read methods require an active local session.

| Method | Args | Returns | Notes |
|---|---|---|---|
| Ping | -> | s (version string) | liveness |
| List | -> | a{sa{ss}} | installed packages (name, version) |
| Get | s name -> | (ssas) | control summary + files |
| Search | s query, as repos -> | a{...} | FT repo search |
| Install | s path -> | s name | path must be absolute, inside daemon-allowed dirs; verifies sig+hashes |
| Remove | s name, b allow_protected -> | b | refuses protected unless allowed |
| Verify | s name -> | as | mismatched files |

Errors: `org.ftlinux.Package1.Error` with message strings mirroring
ft-pkg PkgError Display output.

Transport note: the tested core in this repository is the identical
operation set over a Unix socket (`services/ft-pkgd`), with SO_PEERCRED
uid checks standing in for Polkit in the socket deployment. The D-Bus
binding (zbus) is the production wrapper around the same Engine; it is
tracked in requirements FT-PKG-04 notes.
