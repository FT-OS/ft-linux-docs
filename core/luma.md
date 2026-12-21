# FT LUMA — workload awareness (status: experimental, implemented)

Binary: `ft-luma` (`services/ft-luma/`). Nonessential advisory observer:
reads kernel PSI (`/proc/pressure/*` avg60) + cgroup v2 memory counter,
smooths with EMA (alpha 0.3), publishes `credits` (0–100) and state
(idle/balanced/pressured/disabled/degraded) over Unix socket
`/run/ft-luma.sock` (`{"op":"status"|"pause"|"resume"|"reset"}`).

Safety gate:
- Never launches applications, never reads document/keyboard/password/
  history data. Action log records only advisory hints
  ("suspend-speculative") for consumers to enforce on their own work.
- Kill switches: `/etc/ftlinux/luma.disabled`, socket `pause`, SIGTERM;
  daemon crash leaves the OS fully functional.
- Bounded: 2 s sampling, ≤32-entry action log, no per-sample logging.

Measured overhead (2026-12-19, this host, `tests/luma-bench.py`):
FT Console pty time-to-first-render median 205.7 ms (LUMA off, n=5) vs
205.3 ms (on, n=5) — **no measurable regression** at that scale.
This is a startup-latency micro-benchmark only; cold/warm-cache workload
studies (PSI, faults, frame times) remain TODO before any production
benefit claim. LUMA is therefore labelled **experimental**: enabled by
default in the bootstrap rootfs rcS, trivially disableable, with no
claimed user-visible benefit yet.
