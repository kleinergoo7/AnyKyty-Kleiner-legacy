# GTA VI (PPSA38500) test harness

This directory holds everything used to prepare, run and verify the GTA VI
title (`PPSA38500`, 01.002.001) with AnyKyty. It is intentionally separate from
the emulator sources so the runtime data, logs and evidence are easy to audit.

## Status

- The emulator builds cleanly from source in the Ubuntu 24.04 build rootfs with
  PGO disabled (Release, libc++, LLD, full ThinLTO, `x86-64-v3`).
- The title streams directly from the original FPKG; no full extraction.
- The VideoOut window attaches and the title/legal screen renders at ~30 FPS.
  A pristine-build run rendered the title artwork and exited cleanly; evidence
  is in [`evidence/2026-12-07/`](evidence/2026-12-07/). An intermittent guest
  progress stall is documented separately.
- The KytyPS5 ImGui performance overlay is built in: `KYTY_PERF_OVERLAY=1`, F2 toggles it, Shift+F2 switches compact/detailed.
- With asynchronous pipelines off, the night-city world and a character render
  at about 0.4 FPS. Asynchronous pipelines reach 14–18 FPS but hit the
  pixel-loop, device-memory and dirty-state limits tracked in
  [KNOWN_ISSUES.md](KNOWN_ISSUES.md). This is not part of the pristine-build
  acceptance criterion.

## Layout

```text
gta6/
  README.md          this file
  BUILD.md           pristine build and test commands
  RUNTIME.md         prepare, launch and observe a run
  KNOWN_ISSUES.md    current runtime gaps
  VERIFICATION.md    build/run evidence for the pristine build
  tools/             path-independent run harness
  docs/              dated handoff, environment and watchdog notes
  evidence/          dated screenshots, session summaries and log tails
```

## Tools

| Tool | Purpose |
|---|---|
| `tools/prepare_game.py` | Streams the executable, guest modules and small `/app0` metadata out of the FPKG. |
| `tools/apply_preset.py` | Applies the launcher's hardware-derived preset to a profile. |
| `tools/run_session.py` | Spawns one run, records a session log and enforces the safety watchdog. |
| `tools/launch_game.py` | Builds the launch environment and execs the prepared ELF. |
| `tools/enter_env.sh` | Enters the Ubuntu 24.04 build rootfs through `noble-run.sh` (builds only). |

All tools resolve the run root from `ANYKYTY_RUN_ROOT`. They do not start,
enter or depend on a container, VM or host-exec helper.

## Requirements

- The original FPKG at a path you control; it is never copied into the repo.
- A prepared run root containing `opt/` (launcher and libraries), a data
  directory and the profile tree.
- For builds only: the existing Ubuntu 24.04 rootfs and `noble-run.sh`.
- For runtime: a working X11 display and a Vulkan driver on the current host.

The 198 GB FPKG, prepared `app.elf`, PRX binaries, shader caches and runtime
directories are deliberately **not** committed.
