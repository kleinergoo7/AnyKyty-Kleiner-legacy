# Prepare and run GTA VI

The runtime is a direct child of the current shell. It uses the current X11
display and DRM devices, and starts no container, VM or host-exec helper.

Run the tools from this checkout (`gta6/tools/`) with `ANYKYTY_RUN_ROOT`
pointing at the prepared run root. Installed copies resolve the same paths; the
source checkout is only needed by `prepare_game.py` for `tools/unwrap_self.py`.

## 1. Point the tools at a run root

```sh
export ANYKYTY_RUN_ROOT=/home/reng/arch-work/anykyty-runs/2026-12-06-gta6
```

The run root contains `opt/` (launcher and libraries), the launcher data
directory and the prepared profile. Either `data/` or the legacy
`launcher-data/` / `distrobox-data/` label is accepted; `distrobox-data` is only
an on-disk name and does not imply a container engine.

## 2. Prepare the title

```sh
python3 gta6/tools/prepare_game.py "/path/to/PPSA38500.pkg"
python3 gta6/tools/apply_preset.py --key PPSA38500-01.002.001-974ea4e5be4cbcfa
```

Preparation streams only the executable, the two guest modules and small
`/app0` metadata from the FPKG. The package itself is never extracted or copied.

`prepare_game.py` always materializes `sce_sys/icon0.png`. The VideoOut window
reads it while it is created; if it is left archive-only, window creation throws
and the whole video output fails. This is a startup requirement, not decoration.

The title also expects writable save directories. Create the two directories
searched at startup (empty is enough for the mount):

```sh
RUN=$ANYKYTY_RUN_ROOT/data/profiles/PPSA38500-01.002.001-974ea4e5be4cbcfa/run
mkdir -p "$RUN/_sd/SAVEDATAPlayer" "$RUN/_sd/SAVEDATASettingsProfileSettings"
```

An empty `Player` file is accepted by the mount/open path but is not a valid
game save. Do not treat it as one.

## 3. Run

```sh
python3 gta6/tools/run_session.py \
  --duration 600 --mem-limit-mib 512 \
  --env ANYPS5_FULLSCREEN=windowed --env SDL_VIDEODRIVER=x11
```

Without `--data-dir`, the tools use the data directory that exists in the run
root (`data`, or the legacy `launcher-data` / `distrobox-data` name).

`run_session.py` spawns `launch_game.py`, records `logs/session-*.log` and
`evidence/session-*.json`, and aborts only on real host danger (new MCE, AMDGPU
ring timeout/reset, >95 C, low RAM/swap/disk, no log growth). VRAM is monitored
but is not a kill criterion.

### CPU utilization and shader-compile threads

`KYTY_COMPILE_WORKERS` is clamped to 16, and a 16-thread CPU (Ryzen 7 5800X)
already runs the maximum. Raising it further does nothing. The low CPU seen on
the loading screen is a serial shader dependency, not a worker shortage.

Asynchronous pipeline creation is what raises CPU use, because the render
thread no longer stalls on every driver pipeline:

```sh
--env KYTY_COMPILE_WORKERS=16
--env KYTY_ASYNC_PIPELINES=1
--env KYTY_ASYNC_PIPELINE_THREADS=8
--env KYTY_PIPELINE_CHAIN_THREADS=16
```

Measured at 480p with the 4.5 GiB budget:

| Setting | CPU | Instantaneous FPS |
|---|---|---|
| async off | about 300 % of 1600 % | 0.39 |
| async on, 8 workers | about 485 % of 1600 % | 14.5 |

`KYTY_PIPELINE_CHAIN_THREADS` is inert on RADV: graphics pipeline libraries are
disabled there because some fast-linked pipelines hang the GPU, so no chain
threads start. Device-local memory stays at the 4.58/4.60 GiB target with this
profile, and the mirror admission refuses growth above the budget minus the
1 GiB submission reserve.

The higher throughput also runs the title's pixel-shader warm-up far enough to
expose a runaway pixel loop. The loop is in the guest shader (a list walk that
misses its terminator); without a graphics-stage loop guard it keeps the GPU
busy until AMDGPU resets the graphics ring. Add the guard in the same profile:

```sh
--env KYTY_DEBUG_LOOP_ITERATIONS=16384
```

`16384` enables graphics-stage guarding and caps both graphics and compute
loops at 16,384 iterations. A run with it completed 902 s with no ring reset
and reached PS 451 / CS 749; the guard reported
`[HACK] compute loop left by the loop guard` for
`0x35062359573ec117` and `0x02defa99cc8f3d1e`. `KYTY_GUARD_PIXEL_LOOPS=1`
uses 100,000 instead and reached PS 477 / CS 777.

The guest mirror now admits a range that is over the device target and lets the
chunk allocator spill a 32 MiB chunk to system memory, instead of refusing the
range. `KYTY_GUEST_MIRROR_MAX_MIB` is a soft eviction hint, not a hard cap; use
`0` to disable it and let host spill grow.

The fast profile is still not stable. Capping every compute loop at 16k avoids
the GPU resets but truncates compute data, and the title then `SIGSEGV`s in
guest code around PS 450–460. Leaving compute at 1M moves the hang to other
indirect compute dispatches (`fb3ca6c727da6121`, then the
`bbaaaaa9e966055a` / `01a41c887b7d7b42` pair). A targeted 262k cap on one hash
only moves the hang earlier. This is the old shader/refit model limitation, not
a memory limit. See
[KNOWN_ISSUES.md](KNOWN_ISSUES.md#7-amdgpu-device-loss-during-heavy-shader-work-mostly-fixed).

## 4. Observe

```sh
grep -a '\[videoout\]' logs/session-*.log
wmctrl -l | grep -F 'Grand Theft Auto VI'
```

Expected in a healthy run:

```text
[videoout] window created ...
[videoout] attaching window ...
[videoout] window attached (stop=0)
[videoout] present loop running
```

The title/legal screen should render at roughly 30 FPS. Capture evidence with
the window focused:

```sh
python3 -c "from PIL import ImageGrab; ImageGrab.grab().save('title.png')"
```

## Runtime environment

The launcher sets the required variables. The important ones:

| Variable | Meaning |
|---|---|
| `ANYKYTY_RUN_ROOT` | Prepared run root for the Python tools. |
| `ANYPS5_GPU=radeon` | Refuse a silent llvmpipe fallback. |
| `KYTY_GUEST_MIRROR=0` | Segmented 40 GiB guest mirror (RADV Polaris `maxBufferSize` is 4 GiB). |
| `ANYPS5_FULLSCREEN=windowed` | Keep a normal desktop window. |
| `SDL_VIDEODRIVER=x11` | Use the X11 video driver. |

The verified low profile caps the device-local target with
`KYTY_MEMORY_BUDGET_MB=4608`; mirror admission enforces it. Do not use
`distrobox-host-exec` or any container command to launch the game.
