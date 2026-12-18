# Patches

Applied in name order on top of the official NUT source release, before `configure`.

| patch | why |
|---|---|
| `getprocname-macos.patch` | `getprocname()` reads a process name only from `/proc` (and the WIN32 API); macOS has neither, so `upsmon` could not tell its own PID file's process from another one. A PID reused by another process (after a reboot, or on a long-running system) then looked like a running `upsmon`, and the new one exited at start. The patch asks the kernel with `proc_pidpath()`. Upstreamable. |
