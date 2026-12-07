# Verification

Date: 2026-12-07 (Europe/Berlin). Host: RX 580 (RADV POLARIS10), Fedora
userspace, X11.

## Build

| Item | Value |
|---|---|
| Source | `AnyKyty-Public`, `pristine` branch; artifact hashes below identify the build |
| Build directory | `/home/reng/arch-work/noble-linux-pristine` |
| Generator | Ninja |
| Configuration | Release, Clang 20, libc++, LLD, full ThinLTO, `x86-64-v3` |
| PGO | **disabled** (`ANYPS5_PGO` empty; no profile path) |
| Tests | `BUILD_TESTING=ON` |

The tree was configured from scratch in an empty directory and built without
reusing objects or caches from the earlier release build.

```text
CMAKE_BUILD_TYPE=Release
ANYPS5_MARCH=x86-64-v3
ANYPS5_LTO=ON
ANYPS5_KYTY_THIN_LTO=ON
ANYPS5_USE_LIBCXX=ON
ANYPS5_USE_LLD=ON
ANYPS5_PGO=
ANYPS5_PGO_PROFILE=
ANYPS5_KYTY_PGO=
```

### Result

- Configure: success.
- Full build: `ninja -j8` completed every target with exit 0.
- Follow-up pass: `ninja -j8` completed with exit 0 and no compiler errors.
- One test source did not compile at first:
  `libSceNKWebKit/tests/RegionGeometry.cpp` used a two-argument `Region`
  constructor that the ABI wrapper does not declare. The test now builds the
  same null-shape region through the public `m_bounds`/`m_shape` fields. This
  is the only build fix required by the pristine build.
- Remaining output is pre-existing `-Wreturn-type-c-linkage` warnings from the
  guest ABI headers; they are not errors.

### Artifacts

```text
233f4d761068e06a9551f26f00d26fa5d8372da93c8ace1d37ec6c777ad1fde6  libSceAgcDriver.prx
a0e77455d711f07c317695a06bc8569615cf7a98fe5b1b5091a9628076d46429  libSceVideoOut.prx
5ee5420f1f7313f2ab122bc10313149991f443259a2bd77f639d0588a853b4ca  libkernel.prx
```

## Tests

Command:

```sh
ctest --output-on-failure -R \
  "^(guest_owned_memory|kyty_shim_buffer_bounds_replay|guest_savedata_icon_buffer_bounds|guest_savedata_mount_status|direct_memory_cap|guest_equeue_events|guest_direct_memory_pages_demand|buffer_bounds)$"
```

| Result | Count |
|---|---:|
| Passed | 6 |
| Skipped | 1 (`kyty_shim_buffer_bounds_replay`) |
| Failed | 2 |

The two failures are `guest_savedata_icon_buffer_bounds` and
`guest_savedata_mount_status`. Both fail the same way in the existing
`noble-linux-release` build, so they are pre-existing SaveData test gaps, not a
regression from this build or from the mirror/window changes. They are recorded
here rather than hidden or patched around.

## Runtime

The pristine libraries were installed into the prepared run root and launched
through the checked-in harness:

```sh
ANYKYTY_RUN_ROOT=/home/reng/arch-work/anykyty-runs/2026-12-06-gta6 \
python3 gta6/tools/run_session.py --duration 120 --mem-limit-mib 512 \
  --env ANYPS5_FULLSCREEN=windowed --env SDL_VIDEODRIVER=x11
```

Evidence: [`evidence/2026-12-07/`](evidence/2026-12-07/).

```text
[videoout] window created id=1 title='Grand Theft Auto VI' size=1116x628
[videoout] attaching window ...
[videoout] window attached (stop=0)
[videoout] present loop running
[videoout] present loop exiting (stop=1)
[videoout] window destroyed id=1
session end exit=0 duration=56s aborted=False
```

- `title-screen.png`: correctly rendered GTA VI title artwork, window title
  reporting about 30 FPS.
- No guest abort, no SIGSEGV.
- No new MCE or AMDGPU reset; GPU about 48 C.

Gameplay/character rendering remains out of scope for this verification and is
tracked in [KNOWN_ISSUES.md](KNOWN_ISSUES.md).

## Review passes

1. **Source review.** Diff contains only the mirror/DirectMemory fix, the
   VideoOut window fix and diagnostics, the RegionGeometry test fix, and the
   `gta6/` harness/docs. Submodule dirt is build-time patching, not committed.
2. **Configuration review.** PGO is empty, no profile path exists in the tree or
   documentation, and ThinLTO/libc++/LLD/`x86-64-v3` are enabled.
3. **Harness review.** Tools resolve the run root from `ANYKYTY_RUN_ROOT`, no
   hard-coded machine path is required, and legacy data-directory names are
   accepted explicitly.
4. **Runtime review.** Window attach, rendered title screen, clean teardown and
   host safety checks were observed with the pristine libraries.

## Status

**Pristine build complete.** The branch is ready for manual testing.

## Performance overlay

- Upstream KytyPS5 `performanceOverlay.cpp` / ImGui panel built into the Kyty backend.
- `KYTY_PERF_OVERLAY=1` shows it from the first frame.
- F2 toggles it; Shift+F2 switches compact/detailed without changing the window mode.
- `ToggleBorderless` moved from F2 to F3 so Shift+F2 belongs to the overlay only.
- Evidence: `evidence/2026-12-07/overlay-detailed.png`.

## Mirror admission

- `AdmitMirrorGrowth` now runs before `MapWindows`, and refuses growth above
  `device budget - 1 GiB` (submission reserve) after evicting cold blocks.
- `RequestRange` and `ObtainReach` fall back instead of binding on refusal.
- Verified with the 4.5 GiB target: device-local memory 4.58/4.60 GiB,
  board 5.68 GB, no `Not enough memory for command submission` and no device
  loss during the 5+ minute shader-compile window.
- Evidence: `evidence/2026-12-07/mirror-admission-fix.png`.
