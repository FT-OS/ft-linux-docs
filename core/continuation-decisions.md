# Continuation decisions (owner, 2026-12-19)

Recorded from owner Q&A at session resumption. Order is mandatory:

1. **Complete the full CLI version first** (LFS/systemd base, boot/install/
   recovery/package/UPM/Console/Zsh milestones). No GUI implementation
   before the CLI milestone passes.
2. Then **compositors (all candidates)**: build and make each work,
   verified one by one.
3. Then **display managers (all)**: SDDM + GDM + LightDM, SDDM remaining
   the FT default.
4. Then **theme for each display manager**.
5. Then **one desktop (GNOME or KDE)** — chosen by milestone results
   (whichever builds/tests cleaner on the LFS base), not pre-decided.
6. Icon/cursor packs chosen wisely at the desktop milestone
   (evaluate upstream packs vs FT-custom; see docs/assets.md).
7. Branding of FT apps and improvement of existing FT components
   (Console, Fetch, LUMA, Rescue, UPM) throughout — **stability before
   features**; test at every milestone; fix faults immediately.
8. Assets: all 6 owner wallpapers ship (docs/assets.md).

GUI toolkit ADR (docs/gui-decision.md, Qt6/QML) stands, but no GUI
application work starts before step 2 completes.

## GUI track started (2026-12-21, CLI milestone complete)

CLI milestone signed off (see SESSION-CONTINUE addendum 2026-12-21).
GUI work proceeds in the separate `ft-gui-build` repo (Arch-style:
GUI packages/stages separate from the CLI base in `ft-linux-build`).

**Desktop decision: KDE Plasma first** (GNOME stays documented
alternative). Rationale: ADR-001 Qt6/QML aligns FT apps, Plasma and
SDDM on one toolkit/theme/portal stack; KWin covers Wayland+X11.
Stage order per owner sequence: G1 graphics prerequisites → G2 Xorg
→ G3 Qt6 → G4 compositors (wlroots/sway, weston, KWin) → G5 display
managers (SDDM default, GDM, LightDM) → G6 KF6+Plasma. Each stage
is VM-gated (boot to graphical login/session) before the next.
