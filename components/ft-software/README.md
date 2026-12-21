# FT Software

FT Software is a new, independent software centre for FT Linux. It is not a GNOME Software fork. The first implementation uses GTK 4, PyGObject and libadwaita, with an App Store-inspired discovery screen, a left navigation rail, search, category browsing, application cards, repository management and local installer support.

## Current implementation

- GTK 4 + libadwaita UI with Home, All Apps, Installed, Updates and Repositories views.
- AppStream metadata reader for common system metadata locations, plus a Flatpak installed-app listing.
- Local installer inspection for `.ftpkg`, `.deb`, `.rpm`, `.AppImage`, `.flatpakref` and `.flatpakrepo` files. DEB/RPM metadata and transaction previews are read by the compat roots' own tools inside nspawn — never by host dpkg/rpm binaries (FT has none).
- All installs route through **UPM** (`/usr/bin/upm`) via the narrow pkexec helper: `.ftpkg` → FT native (ft-pkgd, signature-verified), `.deb` → Debian compat environment, `.rpm` → Fedora compat environment. AppStream package-name installs pick the manager (FT native / Debian env / Fedora env) in the UI and call UPM bulk mode. Host apt/dnf are never invoked on the FT root.
- AppImage copied into the user's FT Software data directory and registered with a desktop launcher. The AppImage is not executed during installation.
- User-level Flatpak remote and Flatpak reference handling (when Flatpak is installed; BLFS-2).
- Deb822 source creation inside the Debian compat root and `.repo` creation inside the Fedora compat root through the same narrow privileged helper; Debian sources require an existing keyring inside the compat root, Fedora sources require an HTTPS GPG key URL. Metadata refresh runs inside the respective nspawn root.
- A fixed-operation privileged helper (`install-local`, `install-package`, `add-debian-repo`, `add-fedora-repo`, `remove-repo`). It does not accept arbitrary shell commands and contains no host package-manager operations.

## How FT Software fits the FT package model

FT Linux keeps three package domains strictly separate, and this UI
only ever talks to them through UPM:

- **FT native** (`.ftpkg`): installed by the privileged ft-pkgd daemon
  (signature + checksum verified) into the FT host root.
- **Debian compat environment**: a full Debian rootfs under
  `/var/lib/ftcompat/debian`, operated only via `systemd-nspawn`.
  `.deb` files and Debian package names install *inside* it.
- **Fedora compat environment**: likewise under
  `/var/lib/ftcompat/fedora`; `.rpm` files install *inside* it.

APT/dpkg in the Debian env and DNF/RPM in the Fedora env never see
each other's databases and never write the FT host root — the
isolation is structural, not a warning label. Dependencies must be
satisfiable inside the target environment. Create the envs with
`ft-compat-create.sh debian|fedora` (see `ft-linux-system`).

## Snap

Snap is **not supported** on FT Linux (no snapd in the base system;
UPM on FT registers only ftnative, Flatpak and the two compat
adapters). `.snap` files are rejected at inspection with guidance to
use the Debian/Fedora compat environments or Flatpak instead.

## Requirements

The LFS build needs these available at runtime:

- Python 3.9 or newer
- GTK 4
- libadwaita 1
- PyGObject bindings for GTK 4 and libadwaita
- GLib/GIO
- `pkexec` and PolicyKit for system operations
- Required on FT Linux: `upm` (FT native + compat routing), `systemd-nspawn`, compat roots created by `ft-compat-create.sh`
- Optional providers: `flatpak` (BLFS-2 stack)

To use AppStream application discovery, enable repositories that publish AppStream metadata and keep their metadata caches current. If no metadata is found, the Home page shows clearly marked preview cards rather than claiming that those sample applications are available for installation.

## Build and install on FT Linux

```sh
meson setup build --prefix=/usr
ninja -C build
sudo ninja -C build install
```

Run:

```sh
ft-software
```

For development without installation:

```sh
PYTHONPATH="$PWD/src" python3 -m ft_software
```

The privileged helper is installed to `${libexecdir}/ft-software-helper` and is launched through `pkexec`. It performs only the fixed operations listed above, delegating installs to `upm` (run as root, so ft-pkgd's uid-0 gate passes). The Polkit action/policy for `pkexec`ing the helper from the GUI is part of the GUI-stage security review before shipping to end users.

## Project layout

```text
src/ft_software/
  app.py          GTK 4 + libadwaita application and UI
  backends.py     installer inspection and backend dispatch
  catalog.py      AppStream and installed Flatpak catalogue reader
scripts/
  ft-software             application launcher
  ft-software-helper      fixed-operation privileged helper
data/
  org.ftlinux.Software.desktop
  icons/                  FT Software icon
tests/
  test_safety_helpers.py  helper input-validation tests
```

## Status

This is an initial working-source scaffold, not a production-ready package manager. The UI source and basic installer/repository workflows are implemented, but the project still needs runtime testing on FT Linux, transaction cancellation/progress reporting, stronger cross-provider ownership checks, richer AppStream remote metadata ingestion, update execution, transaction progress/cancellation, and formal integration tests against the exact package-manager versions shipped by FT Linux.

## Basic source checks

```sh
python3 -m py_compile src/ft_software/*.py scripts/ft-software scripts/ft-software-helper
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

The GUI requires GTK 4 and libadwaita at runtime; a headless build container without PyGObject cannot execute the application window.
