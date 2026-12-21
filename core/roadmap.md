# Roadmap beyond bootstrap (dependency order)

1. FT-BOOT-03: full LFS 12.4 + BLFS build on dedicated builder → systemd/glibc
   base rootfs, then re-run all tests against it; FT Console/installer move
   unchanged (they are distro-agnostic binaries).
2. Compat E2E: build debian/fedora roots (system/ft-compat-create.sh),
   automated nspawn install/search/local-file tests in VM.
3. D-Bus binding for ft-pkgd (zbus) + Polkit enforcement test on live system.
4. Desktop matrix execution (docs/desktop-matrix.md): KDE Plasma first
   (Wayland+X11), then XFCE, GNOME; Deepin/Cutefish only after upstream
   maintenance verification.
5. Dev/gaming groups as .ftpkg bundles (Rust/Go/Python/Node toolchains via
   upstream version managers inside user environments; Steam/Wine/Gamescope
   only where licensing permits redistribution or via vendor fetch).
6. FT apps: wrap mature upstreams (7-Zip/PeaZip → FT Extract candidate,
   aria2 → FT Download, qBittorrent → FT Torrent, KRunner-style monitors)
   only after maintenance/license verification; no mock UIs.
