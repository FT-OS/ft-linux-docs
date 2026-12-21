# FT Linux security operations

## Signing keys
- Generate: `ft-pkgd keygen --write-secret /secure/path/repo.key` (mode 0600).
- Publish only the public key (hex) in release metadata / signed repo config.
- Rotation: generate new key, sign new repo.json with it, distribute new
  pubkey via already-trusted channel (ISO/os-release config), keep old
  index valid until expiry (≤90 days), then drop old pubkey.
- Revocation/compromise: expire index immediately by publishing a new
  signed index with the new key; packages signed after the compromise
  window must be rebuilt and re-signed; clients must update pubkey from
  the ISO/release channel — never from the repo being distrusted.
- Never commit secret keys; dev keys in evidence/ are test-only and labelled.

## Service hardening (systemd units in system/)
ft-pkgd.service: User=root (required), ProtectSystem=strict,
ReadWritePaths=/var/lib/ftpkg /run, NoNewPrivileges, PrivateTmp,
CapabilityBoundingSet limited. UPM runs unprivileged.

## Firewall
nftables default policy drop input, allow established/related, lo,
and SSH only from configured zones (system/nftables.conf template).
FT Console "security status" reads `nft list ruleset` output or reports
unavailable — it never invents state.

## AppArmor
Profiles for ft-pkgd and ft-console are staged docs (system/apparmor/);
enforcement requires kernel CONFIG_SECURITY_APPARMOR + userspace in the
LFS base (FT-BOOT-03). Not claimed as enforced in the bootstrap image.

## Secure Boot
Only EFI-capable GRUB is provided in bootstrap images. A full Secure
Boot trust chain (enrolled keys, signed shim/grub/kernel, revocation)
is NOT claimed.
