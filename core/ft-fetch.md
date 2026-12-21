# FT Fetch

Binary: `ft-fetch` (`services/ft-fetch/`), Rust, no network, no root.

## Modes
- default: colored sections on TTY, plain otherwise
- `--plain` / `--no-color` / `NO_COLOR`: no ANSI escapes
- `--json`: schema `ft-fetch/1` — `{"schema","generated_by","sections":{os,kernel,system,hardware,storage,session,kernels,ft}}`
- `--minimal`: os/kernel/hardware/system only
- `--logo`: FT ASCII mark + summary
- `--version`, `--help`

## Privacy contract (tested)
Never emitted: username, hostname, home-directory path, IP addresses,
serial numbers, filesystem/block UUIDs, installed-package lists.
GPU is vendor+device-id class only (e.g. `Intel (0x8086:0xb090)`).
Package info is a *count* (`native_package_count`) from the FT package
DB when readable, plus daemon/luma socket availability booleans.

## Approach note
Implemented natively in Rust from structured sources (`/proc`, `/sys`,
`/etc/os-release`, statvfs) rather than wrapping Fastfetch output —
avoids scraping human-formatted text and Fastfetch's broader data
collection defaults. Fastfetch remains a fine optional user package.

## Tests
`cargo test -p ft-fetch` (parsers + privacy-key absence). Manual:
`ft-fetch --plain`, `ft-fetch --json | python3 -m json.tool`.
