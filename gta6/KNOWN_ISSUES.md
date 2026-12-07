# Known issues

These are observed runtime gaps in the GTA VI test path. None of them is hidden
or worked around by faking an API result or a guest flag.

## 1. Progression past the loading preparation

- What works: the VideoOut window attaches, the title/legal screen renders, and
  with `KYTY_ASYNC_PIPELINES=0` the night-city world and a character render at
  about 0.4 FPS. The performance overlay reports the RX 580, 16 threads and the
  4.5 GiB device budget.
- With asynchronous pipelines the title advances much faster (14–18 FPS) but
  reaches the pixel-loop, device-memory and dirty-state limits in section 7.
- Evidence: `evidence/2026-12-07/mirror-admission-fix.png` and the session
  reports in `docs/`.

## 2. Guest stall watchdog

The guest code at `app.elf+0x8480190` is a ~30 s progress watchdog:

- it calls `sceKernelReadTsc`, `sceKernelUsleep(1000000)` and re-reads the TSC;
- it compares against a heartbeat at `0xe4e75d0` and event flags at
  `0xe4e75c8` / `0xe4e75c9`;
- after 30 iterations without progress it traps at `app.elf+0x848055a`
  (`mov dword [0], 0; int 0x41`).

Important correction: `0xe4e75d8` is the module **teardown** flag, set only by
the fini path at `0x489606c`. It is not a startup readiness bit. The watchdog
does not wait for a subsystem to set it; it aborts because the engine stopped
making progress.

Observed trigger: after `sceKernelOpen("/savedata0/Player")`, a run went silent
and the watchdog fired. In a later run with the same empty `Player` file, the
title reached the legal screen and no abort occurred, so the stall is
intermittent and not caused by the mount/search path alone.

Do not patch out the trap or set the flags manually. Use the probe in
`docs/WATCHDOG.md` to identify the blocked subsystem.

## 3. Empty `Player` file is not a valid save

The save mount/search layer only checks that `_sd/SAVEDATAPlayer/` is a
directory. Opening `/savedata0/Player` succeeds even when the file is empty, but
the game then has no valid save data. The real save-memory path is
`_sd_mem/u268435456/slot0.bin`, which the game creates itself.

Never present a synthesized header or magic as a valid save. Use a real dump or
let the game create its own data.

## 4. Oversized GPU reservation is deferred

GTA VI reserves a 288 GiB guest GPU range. RADV Polaris reports a 4 GiB
`maxBufferSize`, so the single-buffer mirror cannot cover it. The runtime uses a
40 GiB segmented mirror and defers ranges larger than the mirror to the
device-address fault path, which admits only the windows the GPU touches. The
huge reservation is not pre-admitted as a whole.

This is intentional and fixed; see the mirror note in `docs/`.

## 5. Dialog/async modules can return success without a UI event

Several native dialog modules (save, message, sign-in, web browser, commerce)
auto-finish and expose completion only through polling. They do not post a
separate callback/event. No evidence currently ties one of these to the stall,
but they are documented gaps rather than fake successes.

`ANYPS5_MSG_DIALOG_HOST` is implemented only in the non-native message-dialog
module; the title loads the `.native` module, so that switch is not proof of
whether a dialog was opened.

## 6. Shader-store restore used to fault in the driver

A store written by a session that ended in a GPU device loss could make the next
start fault inside RADV at address `0x10` while it recreated cached graphics
pipelines or rehydrated released ones. The fault was inside
`vkCreateGraphicsPipelines`, so the runtime could not catch and reject it.

Two changes contain it:

- cached graphics-pipeline handles are **not** restored at startup by default
  (`KYTY_RESTORE_GRAPHICS_PIPELINES=0`); the shader modules are restored and the
  handles are built when the guest asks for them;
- a store is marked while the session runs and the mark is removed only after a
  clean save. A store left by a crashed or device-lost session is discarded at
  the next start.

`KYTY_PIPELINE_BINARIES=0` is also available when a driver faults while
rehydrating `VK_KHR_pipeline_binary` data.

The store is still not trusted across arbitrary builds: `KYTY_SHADER_CACHE=0`
remains the fully conservative setting and was the configuration used to reach
the loading screen reliably in the RX 580 runs.

## 7. AMDGPU device loss during heavy shader work (root cause found)

The mirror admits before binding and refuses growth above the device budget
minus a 1 GiB submission reserve. With the 4.5 GiB target, device-local memory
stays at 4.58/4.60 GiB during the early load and the former
`radv/amdgpu: Not enough memory for command submission` path is gone.

The later `ring gfx timeout` / `ErrorDeviceLost` was a **pixel-shader loop**,
not the mirror and not the async pipeline threads:

- Builds without a graphics-stage loop guard enter a guest pixel shader whose
  list walk never finds its terminator. On RADV a read past the list returns
  zero, so the loop continues until AMDGPU resets the ring.
- The compute loop guard does not cover pixel shaders by default. Enable the
  graphics guard with `KYTY_DEBUG_LOOP_ITERATIONS=16384` (or
  `KYTY_GUARD_PIXEL_LOOPS=1` for the 100,000-iteration default).
- Verified: a 15-minute run with `KYTY_DEBUG_LOOP_ITERATIONS=16384` completed
  with no ring reset and reported guard hits for
  `0x35062359573ec117` (11,562 lanes) and `0x02defa99cc8f3d1e` (890 lanes).
  `KYTY_GUARD_PIXEL_LOOPS=1` reached PS 477 / CS 777 with no reset.

Mirror admission now spills instead of refusing:

- A range that would take device-local memory past its target is still admitted;
  the chunk allocator puts a whole 32 MiB chunk in system memory and the range
  is served from there. `KYTY_GUEST_MIRROR_MAX_MIB` remains a soft eviction
  hint: hot blocks can exceed it, and `0` disables the cap.
- Verified async-off: 300 s, device-local 5100/4608 MiB, system heap 5.66 GB,
  seven host-spill admissions, no refusal, no sparse-read abort, no ring reset.
- With asynchronous pipelines the fast profile now reaches PS 540 / CS 850. Its
  next failure is a guest `SIGSEGV` at `app.elf+0x356634` / `+0x357555` (frame
  chain `0x8b29xxx`) around PS 450–460, at address `0` or
  `0xffffffff641f8000`. This is guest code after the memory issue, not a GPU
  ring timeout or an admission failure.
- The `CPU dirty state conflicts with GPU dirty state` assertion did not
  reproduce in the instrumented run; it remains a possible host hand-off race.
- The shader warm-up has more than one runaway **compute** loop. With compute
  loops left at the 1M default, the ring times out at the indirect dispatch of
  `fb3ca6c727da6121` (4 loops) and at other indirect dispatches; a targeted
  262k cap on that hash moved the reset earlier to PS 188 / CS 558.
- Capping every compute loop at 16k avoids the resets but truncates the compute
  output; the title then `SIGSEGV`s in guest code at `app.elf+0x356634` /
  `+0x357555` around PS 450–460. A global cap cannot both preserve the data and
  stay inside the 10 s watchdog.

This is the old shader/refit model limitation that upstream replaced on
2026-12-02. Further progress needs the new model (a large port) or a per-shader
data/shader fix, not a global loop cap. The host safety path is intact: no MCE,
GPU around 50–56 °C.
