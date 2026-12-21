# ADR-001: FT GUI toolkit and design system

Status: accepted (2026-12-19 continuation session). Scope: all FT-maintained
graphical applications (FT Store, FT Update, FT Settings, FT Files,
FT Monitor, FT Backup, FT Disk, FT Firewall, FT Connect, FT Extract,
FT Download, FT Torrent, FT Dev, FT Game, FT Welcome).

## Decision
**Qt 6 / QML** is the primary toolkit for FT-maintained GUI applications.

Rationale:
- KDE Plasma (reference desktop, Section 5.3) and SDDM are Qt-based;
  sharing the toolkit removes a second windowing/theme stack and gives
  native Wayland + X11 session support, fractional scaling, portals via
  xdg-desktop-portal (Qt portal integration), and AT-SPI accessibility.
- Mature localization (Qtlinguist/QML i18n), high-DPI support, and a
  long-term upstream maintenance/security track record.
- C++/QML applications consume the *same* documented service APIs as the
  CLI (ft-pkgd D-Bus `org.ftlinux.Package1`, UPM, NetworkManager,
  PipeWire) — no privileged logic in GUI processes, no sudo-from-button.

Rejected alternatives:
- GTK 4/libadwaita: excellent GNOME integration but a second theme/
  portal stack on the KDE reference desktop; kept for upstream apps
  (e.g. GNOME components) as-is, not for FT-maintained apps.
- Rust-native toolkits (iced/egui/slint): promising but smaller
  accessibility/portal/localization ecosystem today; re-evaluate at
  each major release. FT Console remains Rust (TUI, not GUI).

## Boundaries
- GUI = unprivileged client. All privileged ops via ft-pkgd D-Bus with
  Polkit; file operations via narrow helpers, never a root file manager.
- One design system (`docs/design-system.md`, tokens in
  `system/ft-design-tokens.json`): semantic colors, typography, spacing,
  radii, focus/error/destructive patterns. Same tokens across apps.
- Icons: symbolic icon family under the desktop's icon theme
  conventions (breeze/Adwaita symbolic names preferred, FT additions in
  `pixmaps/ft/`).

## Status note (honest)
This ADR and the token set are implemented. The GUI applications
themselves are **not yet built** — they depend on the LFS/BLFS systemd
base (FT-BOOT-03) providing Qt6/KF6 stack. No GUI is claimed working
until VM login + per-app tests pass (docs/desktop-matrix.md).
