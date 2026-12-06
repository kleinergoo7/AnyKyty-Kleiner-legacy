# Known issues

These are observed runtime gaps in the GTA VI test path. None of them is hidden
or worked around by faking an API result or a guest flag.

## 1. Gameplay does not progress past the legal/title screen

- What works: the VideoOut window attaches, the title/legal screen renders at
  about 30 FPS, and the run completes without a host or guest abort.
- What is missing: gameplay/world/character rendering.
- Evidence: `evidence/2026-12-06/` and the session reports in `docs/`.

This is the main open item. It is separate from the pristine build, which only
requires a clean build and a correctly rendered title/loading screen.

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
