# Run report — GTA VI (PPSA38500) on AnyKyty v0.1.0

> Historical report from the first FPKG/mirror investigation. Current status,
> build instructions and known issues are in [`../README.md`](../README.md) and
> [`../KNOWN_ISSUES.md`](../KNOWN_ISSUES.md).

Date: 2026-12-06 (Europe/Berlin)
Status: stopped at a hard mirror-capacity limit; no hardware fault.

> **Build note.** This historical report describes the original optimized
> build, which used PGO. The current pristine build deliberately disables PGO
> and configures no profile path.
>
> **Environment correction (same day).** The direct runs below did not use
> Podman, Docker, Distrobox or any host-exec helper. The game was launched as a
> direct child of the already-open agent shell and used that shell's X11 socket
> and DRM devices. Earlier "Distrobox"/container wording was an unverified
> label, not an execution mechanism. Only builds use the Ubuntu 24.04 rootfs
> through `noble-run.sh`.

## Build

- Archive: `AnyKyty-Linux-x86-64-v3.tar.zst`
- SHA-256: `fd48c677b92df6495010dec3b18fafd1851a24ae45ac2685e949899f1256fb15`
- Recorded revision: `b0a848d5c802019faa45c4a029b7c5976e4961eb`
- Configuration (from `build-info.json`): Release, `ANYPS5_LTO=ON`,
  `ANYPS5_KYTY_THIN_LTO=ON`, `ANYPS5_USE_LIBCXX=ON`, `ANYPS5_USE_LLD=ON`,
  `ANYPS5_PGO=use` and `ANYPS5_KYTY_PGO` with a merged profile, `x86-64-v3`,
  Clang 20.1.2. This is the optimized production build, not a debug build.

## Runtime environment

- Ubuntu 24.04.3 chroot via the existing unprivileged `noble-run.sh`.
- Rootfs Mesa 25.2.8 RADV reports `sparseAddressSpaceSize = 0xfffffffc`
  (4 GiB), below the mirror requirement.
- A precompiled noble Mesa 26.3.1 (kisak PPA) plus libLLVM 21, libdrm 2.4.134,
  libdisplay-info 0.1.1 and libz3-4 were extracted under `mesa26/` and selected
  with `LD_LIBRARY_PATH`, `VK_ICD_FILENAMES` and `VK_DRIVER_FILES`. Nothing was
  installed and the rootfs was not modified.
- Mesa 26.3.1 RADV on the RX 580 (Polaris): `sparseAddressSpaceSize =
  0x1fffbf0000` (128 GiB), `maxBufferSize = maxMemoryAllocationSize =
  0xfffffffc` (4 GiB).

## Preparation

- FPKG read directly through `libpkgstream`; no full extraction.
- Streamed `eboot.bin` (SELF, 195,555,354 bytes), `sce_module/libc.prx` and
  `sce_module/libSceNpCppWebApi.prx`; unwrapped both SELF modules.
- Relinked once to `app.elf` (210,208,344 bytes).
- Materialized only small startup metadata into `run/app0`: `param.json`,
  `playgo-chunk.dat`, `playgo-hash-table.dat`, `playgo-ficm.dat`,
  `playgo-scenario.json`, `pfs-version.dat`, `keystone`, trophy/UDS metadata.
- Launcher preset applied from detection: Medium, 1594x896 + FSR,
  `async_pipelines=1`, `polaris_workaround=true`, `memory_budget_mb=0`
  (no fixed VRAM cap).

## Stages reached

1. Host/guest CPU setup and 16 guest threads.
2. X11 + RADV device selection; sparse-binding queue found.
3. Multi-segment guest mirror: 40 GiB in 20 sparse buffers of 2 GiB
   (`KYTY_GUEST_MIRROR=0`), probe 267 ms.
4. First refusal while admitting a guest range.

## Blocker

```text
[kyty-mirror] refused guest range 0xb617000000+0x41e9000000:
no run of adjacent free or movable slots of the 40 GiB mirror can hold
its 16873 windows; occupancy 344/2560 slots used
```

- Requested range: 283,081,965,568 bytes = 263.6 GiB = 16,873 x 16 MiB windows.
- Segmented mirror ceiling: 20 segments x 2 GiB = 40 GiB (2,560 windows).
- Device sparse address space ceiling: 128 GiB, also below the requirement.
- A single-buffer mirror is impossible: RADV reports a 4 GiB `maxBufferSize`.

The refusal is followed by `SIGSEGV` at `libSceAgcDriver.prx+0x836b8f`
(address `0xd23e0`), i.e. a downstream crash of the unadmitted range, not an
independent fault.

## Hardware safety

- No new MCE, machine check or uncorrected error in the kernel log.
- No AMDGPU ring timeout or GPU reset.
- No stray process; GPU edge temperature about 50 C after the run.
- Watchdog aborted nothing; the process ended with exit 139 after 69 s.

## Conclusion

On this Polaris RX 580, the current mirror design cannot admit GTA VI's
263.6 GiB contiguous guest range. This is independent of VRAM and of the
optimized build. Progress needs a mirror design that covers more than the
device's 128 GiB sparse address space (or avoids requiring contiguous coverage
of ranges the GPU never touches), not a different compiler configuration.

## Direct-shell confirmation (same day)

The same optimized release and the same prepared title were also run directly
from the already-open Fedora 45 shell (no chroot, no Mesa overlay, the shell's
Mesa 26.2.8, only the Ubuntu libc++ runtime supplied). It reached the same
stage and stopped at the same mirror design limit, with a larger range:

```text
[kyty-mirror] KYTY_GUEST_MIRROR=0: multi-segment guest mirror
segmented sparse mirror of 40 GiB in 20 sparse buffers of 2 GiB
refused guest range 0xb000000000+0x4800000000:
no run of adjacent free or movable slots of the 40 GiB mirror can hold its 18432 windows
[libc] fatal SIGSEGV (code 2) at address 0x00000d23e0
```

- Requested range: 288 GiB, 18,432 x 16 MiB windows.
- Same 40 GiB segmented ceiling; same downstream `SIGSEGV` in
  `libSceAgcDriver.prx+0x836b8f`.
- No new MCE, no AMDGPU reset, GPU about 50 C.

Conclusion: the blocker is independent of the Ubuntu 24.04 build environment and
of the Mesa distribution. It is the mirror's contiguous-admission requirement
against a range larger than the device's sparse address space.

## Direct-shell rerun — past the mirror, later null-pointer crash

A second direct-shell run (same prepared tree and settings) behaved
differently and got further:

- Mirror admission succeeded for `0xb000000000+0x617000000` (24.4 GiB) after
  reclaiming and moving unpinned windows.
- Shader/pipeline work ran: 6 modules, 3 pipelines, `_PipelineCache` written,
  `_FrameProfile` active. About 118 s total.
- Then `SIGSEGV code 1` at address `0`, `rip app.elf+0x848055a`, with
  `libkernel.prx+0xcf72a` (`scePthreadCondTimedwait`) on the stack. Not the
  mirror refusal from the first run.
- No MCE, no AMDGPU reset, GPU about 52 C.

The differing first range (288 GiB refused earlier vs 24.4 GiB admitted here)
shows the refusal depends on guest allocation order. This crash is a separate,
later issue in guest/libkernel execution.
