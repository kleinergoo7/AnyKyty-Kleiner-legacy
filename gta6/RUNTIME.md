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

Do not cap VRAM; the runtime uses an adaptive budget. Do not use
`distrobox-host-exec` or any container command to launch the game.
