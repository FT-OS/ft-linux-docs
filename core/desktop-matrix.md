# Desktop compatibility matrix (to be filled with test evidence)

Status legend: unverified = not yet built/tested on FT. Nothing below is
claimed supported until a VM login/session test passes and is recorded
in evidence/.

| Desktop | Upstream (to pin) | Display | Compositor/session | Graphics req | Dependencies | Test result |
|---|---|---|---|---|---|---|
| KDE Plasma | Frameworks 6.33 pinned (ft-gui-build) | Wayland + X11 | KWin | GPU/GL4 or llvmpipe fallback | SDDM, PipeWire, xdg-desktop-portal | PRIMARY TRACK (in preparation: ft-gui-build stages G1-G6) |
| XFCE | pending BLFS | X11 (Wayland in development) | xfwm4 | modest | SDDM, PipeWire | unverified |
| GNOME | pending BLFS | Wayland + X11 | Mutter | GPU/GL | SDDM (GNOME uses GDM upstream; SDDM session must be tested) | unverified |
| Deepin | pending upstream check | X11/Wayland per upstream | DDE | per upstream | verify maintenance/license first | unverified |
| Cutefish | pending upstream check | X11 | Cutefish WM | verify maintenance, deps, license before packaging | — | unverified, do not package until verified |

Display manager for all FT graphical installs: SDDM (optional package
group; base ISO is CLI/TUI only).
