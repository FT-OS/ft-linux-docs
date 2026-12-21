# Trusted Fetch Infrastructure

One verification policy, two implementations of the same primitives:
- Build/repository tooling: `ft-pkgd fetch` (Rust, `services/ft-pkgd/src/fetch.rs`)
- UPM downloads: Go `locateOrDownload` in `upm/internal/adapters/ftnative.go`

## Policy
1. HTTPS only in production (file:// and http://127.0.0.1 accepted for
   tests/dev mirrors). Normal certificate validation; no `-k`.
2. Expected SHA-256 comes from signed metadata (repo.json `artifact_sha256`
   or `sources/*.yaml` pins), never from the same unauthenticated channel
   as the payload.
3. Download to `<out>.part` with `curl -C -` resume, bounded connect/total
   timeouts and retries; **re-hash before publish**; atomic rename.
4. Ordered mirror list: `ft-pkgd fetch --mirrors base1,base2` tries the
   primary URL then each mirror (mirror + basename). Hash/network failure
   on one mirror falls through to the next; partials are deleted.
5. Cache index (JSONL, `--cache-index`): `{url,out,sha256,size,source,verified_at}`.
   A cached file is **re-hashed on every use**; existence alone is never
   trusted. Offline operation = previously verified cache.
6. Disk-space precheck (statvfs free ≥ 1 MiB) before downloading.
7. Downgrade/freeze resistance: repository metadata carries `expires_at`
   and is Ed25519-signed (ft-pkg `RepoIndex::verify`); UPM refuses
   unsigned metadata when `FT_PKG_PUBKEY` is set. Key rotation/revocation:
   `docs/security.md`.

## Tested
Local HTTP server test (2026-12-19): download, verified-cache reuse,
offline reuse after server stop, and SHA-mismatch rejection all pass
(see session evidence; re-run: `ft-pkgd fetch` against any local mirror).
