# Guest stall watchdog (`app.elf+0x8480190`)

Snapshot: 2026-12-06. Investigated by static disassembly of the prepared ELF
plus the host-side source; no guest state was modified.

## Identity

- Function span: `0x887c190`–`0x887c627` (`app.elf+0x8480190` … `+0x8480627`).
- Guest thread: the trampoline at `0x887c630` is logged as
  `RunThread entry=0x887c630 arg=0xe4e9750`, and it calls the target
  `[arg] = 0x887c190`.
- Creator: the module initializer at `0x4895d20` starts it with
  `lea rdi,[0x887c190]; edx=0xa000; ecx=0xf; call 0x3c86f30`.

## Loop

Every iteration:

1. calls `sceKernelReadTsc` (`0x93665c0`);
2. calls `sceKernelUsleep(1000000)` (`0x93670e0`);
3. re-reads the TSC and compares against
   - `0xe4e75d0` — last-progress timestamp,
   - `0xe4e75c8` / `0xe4e75c9` — event flags,
   - `0xe4e75d8` — teardown flag.

The 30-iteration counter is loaded at `0x887c2a2` (`r15d = 0x1e`) and
decremented at `0x887c4d4`. If nothing progresses for those iterations, the
abort path runs:

```asm
887c54c: mov rax, [0xe4e75e0]
887c553: test rax, rax
887c556: je 887c55a
887c558: call rax
887c55a: mov DWORD PTR ds:0, 0
887c565: int 0x41
```

## Teardown is not readiness

`0xe4e75d8` is set only by the module fini path:

- setter: `0x489606c` inside `0x4895fa0`
  (`mov byte [0xe4e75d8],1; mov byte [0xe4e75c8],0; mov dword [0xe4e75cc],0`);
- `0x4895fa0` is registered as the module fini alongside init `0x4895d20` and
  ready-check `0x4895f80` in the static registration at `0x4895c80`;
- it is called from the teardown loop at `0x4598bff`–`0x4598c13`.

No startup or asynchronous operation writes this byte. Treating it as a
"readiness flag" is incorrect.

## Real liveness inputs

- Heartbeat `0xe4e75d0` is written after `sceKernelReadTsc` at `0x25d15cc` and
  `0x1e1d7fd`.
- Event flags are set by callback `0x427c4f0`, registered at `0xe4e75a0`:
  - `fflags == 0x24` → `0xe4e75c8 = 1`;
  - `fflags == 0x25` → `0xe4e75c9 = 1`, `0xe4e75c8 = 0`.

Host event delivery lives in `libkernel/Equeue/Equeue.cpp` (`TriggerEvent`,
`sceKernelWaitEqueue`); VideoOut flips use `EVFILT_VIDEO_OUT` through
`libSceVideoOut/src/Event.cpp`.

## Observed failure

One run went silent after `sceKernelOpen("/savedata0/Player")` and the watchdog
fired about 100–126 s after start. A later run with the same empty `Player` file
rendered the legal screen and did not abort. The stall is therefore intermittent
and is a progress stall, not a one-shot readiness wait.

## Non-destructive probe

Run under gdb with hardware breakpoints; do not patch the trap or set flags:

```sh
gdb -q -batch \
  -ex 'set pagination off' -ex 'set confirm off' \
  -ex 'handle SIGSEGV nostop noprint pass' \
  -ex 'hbreak *0x489606c' \
  -ex 'commands 1' -ex 'silent' -ex 'printf "teardown flag set\n"' -ex 'bt' -ex 'continue' -ex 'end' \
  -ex 'hbreak *0x25d15d1' \
  -ex 'commands 2' -ex 'silent' -ex 'printf "heartbeat A\n"' -ex 'continue' -ex 'end' \
  -ex 'hbreak *0x1e1d802' \
  -ex 'commands 3' -ex 'silent' -ex 'printf "heartbeat B\n"' -ex 'continue' -ex 'end' \
  -ex 'hbreak *0x887c4f2' \
  -ex 'commands 4' -ex 'silent' -ex 'printf "watchdog timeout\n"' -ex 'thread apply all bt' -ex 'continue' -ex 'end' \
  -ex 'run' --args <run-root>/app.elf
```

If breakpoint 1 never fires before 4, the teardown-flag interpretation is
confirmed. The stack dump at 4 identifies the blocked host API without changing
guest behaviour.
