# FT LFS/BLFS build guide

## Builder environment (recorded 2026-12-19)
- Host: Debian GNU/Linux forky/sid, kernel 7.2.12+deb14-amd64, x86_64
- CPU 6 cores, RAM 15 GiB, disk ≥240 GiB free required (LFS tree + ISO)
- Host tools: gcc 16.2.0 (Debian), binutils (host), make, curl/wget,
  python3, xz, meson/ninja (for systemd stage — install on builder),
  debootstrap (compat roots), qemu-system-x86_64, xorriso, grub2 tools
- Locale: C/POSIX for builds (`LC_ALL=POSIX` inside chroot), umask 022
- LFS root: `/root/ft-linux/lfs-root` ($LFS), sources:
  `/root/ft-linux/work/lfs-sources` (official stable wget-list + md5sums,
  verified; ncurses snapshot→6.5 release deviation recorded in
  `sources/lfs-manifest.yaml`)

## Versions (pinned, `sources/lfs-manifest.yaml` + `sources/manifest.yaml`)
LFS stable set incl. binutils 2.45, gcc 15.2.0, glibc 2.42, systemd 257.8,
bash 5.3. FT kernel: linux-6.18.68 LTS (deviation from book kernel, by design).
Deviations (all logged in build-script comments):
- `--enable-default-hash-style=both` (binutils 2.45 dropped `long`)
- `--disable-gprofng` (gprofng vs glibc 2.41+ `_Generic` strstr macro)
- Host compilers gcc-14/g++-14 for toolchain pass 1 (GCC 15.2 sources vs host GCC 16 headers: char8_t/libcody failure)
- ncurses 6.5 release tarball instead of rotated snapshot (manifest note)

## Commands
```sh
# download sources (recorded in work/lfs-sources; verify md5sums)
sh build/build-lfs.sh prepare
sh build/build-lfs.sh toolchain1          # binutils1, gcc1, headers, glibc1, libstdc++
sh build/run-chroot-stage.sh toolchain2   # tcl/expect/m4/make/bash, binutils2, gcc2, glibc final
sh build/run-chroot-stage.sh base         # chapter-8 core packages
sh build/run-chroot-stage.sh systemd-kernel
```
Each stage is resumable via `$LFS/.ft-stages/*.done` markers; logs are in
the invoking terminal output (redirect to `$LFS/ft-stage-logs/`).

## Known script caveats (fix during first full run, logged upstream)
- `generic_pkg` drives most base packages with book-standard configure;
  packages with non-autotools builds (bzip2, zlib is configure-based)
  or special staging (perl, python, texinfo, shadow, util-linux,
  e2fsprogs, ncurses, openssl) may need per-package adjustments —
  recorded in `build/base-packages.list` comments as they are fixed.
- Test suites are skipped in automated FT builds (documented deviation).
- DejaGnu skipped in toolchain2 (test harness only).
