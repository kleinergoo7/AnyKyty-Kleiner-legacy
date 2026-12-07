# Track 11 — GPL-2 AnyPS5 ecosystem and migration

- Research model: `opencode-go/hy4-flash`
- Date: 2026-12-07
- Status: complete
- Read-only research; no source changes.

## Verified repositories

| Repo | Branch / HEAD | License | Activity | Relationship |
|---|---|---|---|---|
| `JamesCicada/GTAVI-Recomp` | `main` @ `647789e92b04618bae39719bf191161ac40539b3` (2026-11-27) | GPL-2.0-only | 114 commits | Research/docs/tooling; AnyPS5 is a submodule |
| `boykopovar/AnyPS5` | `main` @ `f408b1edc05ab45ced288a7adb63f4929488da9e` (2026-12-07) | GPL-2.0-only | 56,639 commits | Upstream parent of simnJS/AnyKyty |
| `simnJS/AnyPS5` | `AnyKyty` @ `bde2a6a7c05e540626fed32c7fa8f40792f03196` (2026-12-06) | GPL-2.0-only | 54,247 commits | Derivative/successor with Kyty graphics core |
| Private `AnyKyty-Public` | `pristine` @ `c3527df7f68f932dbaebc3a65b60cabe80fd3ba2` | GPL-2.0-only | — | Merge base with upstreams `05c81467` (2026-09-25) |

Lineage:

- boykopovar’s `main` is the upstream parent of simnJS/AnyKyty; merge base `eba6750e465365ab3b093e755f68585b63f50407` (2026-11-26).
- simnJS/AnyKyty replaced the old AnyPS5 shader recompiler and AGC `Execution/Graphics` driver with the Kyty core.
- Our private fork merged AnyKyty at `11d76206` (PR #811) and `496efd59` (PR #808), then continued with custom GTA VI work.
- Divergence at current heads: boykopovar/main vs simnJS AnyKyty ≈ 5,809 / 3,423 commits. Full merges are noisy; cherry-pick by topic.

## Architecture comparison

### GTAVI-Recomp

- Research/docs/progress/tooling project; no graphics code.
- AnyPS5 is a pinned submodule at `15826135019b8c7de27f42661a850a1dd9750932` (2026-11-22).
- Explicit legal policy: no game assets, extracted data, keys or PS5 system files.
- Useful: `docs/testing-anyps5.md`, `docs/research/limitations-and-risks.md`, related-projects policy.
- **Use for docs/tests/legal posture only.**

### boykopovar/AnyPS5

Old recompiler/driver line:

```
relinker → 413 PRX libs
AGC DCB/ACB → libSceAgcDriver Submit/Execution/Graphics → Vulkan
shader: RdnaDecoder → ControlFlow → Translation → Optimization → SpirvBackend
```

- `core/shader/recompiler/` with `ShaderDiskCache`.
- `PipelineJournal.cpp` journals pipelines and replays them at device creation.
- 3,179 C++ test files; `tools/hw-oracle/`.
- PPSA38500-specific fixes (verified: exactly three commits introduce PPSA38500 references):
  - `58f6b76f04caf18fadc33311523b06dba8869ba8` — compact APR write-address completion; the title spun forever polling an unwritten completion flag. Paths: `core/libs/prx/libkernel/Apr/src/Apr.cpp`, `core/libs/tests/GuestAprRead.cpp`.
  - `256b5f3322a0ab7b6290bee83ca8e9773d36ebbc` — PS5 Opus run decodes whole input; GTA VI music speed. `libSceAjm.native/src/Ajm.cpp`, `core/libs/tests/GuestAjm.cpp`.
  - `217ba2b28e94929cf115677388e844ccfd6ee671` — rect lists through geometry programs; `libSceAgcDriver/Graphics/src/State.cpp` (not applicable to Kyty core).
- **Use as library-fix donor**, not graphics base.

### simnJS/AnyPS5

Kyty-based graphics base:

```
relinker → PRX libs → KytyShim → core/kyty command processor
→ Resolve → Execute → Record → Vulkan
→ shader recompiler → SPIR-V
```

- Only GPU driver; PS4/GNM unsupported.
- New model: precook, content-addressed pipeline binaries, stage libraries, manifests, zero-compile audit, frame profiler, A/B switches, hardware oracle.
- 231 shim tests; exact build/test commands in `docs/dev/START_HERE.md`; hardware oracle in `docs/dev/HW_ORACLE.md`.
- RADV/GFX8-relevant switches: `KYTY_TABLE_DESCRIPTOR_WRITES` on for RADV (`82039de925`), `KYTY_PIPELINE_LIBRARIES=0` on RADV (`08d7f10cc8`), `KYTY_WAVE_SPLIT_CHECK` (`6f15827dac`).
- **Use as the graphics modernization base.**

## Measured divergence private → simnJS

| Path | Diff |
|---|---|
| `shader/recompiler` | 17 files, +131 / −1467 |
| `renderer/cache` | 15 files, +1280 / −2187 |
| `pipeline` | 23 files, +877 / −1562 |
| `KytyShim` | 47 files, +2057 / −1354 |
| `libSceVideoOut` | 5 files, +19 / −45 |
| `core/relinker` | 14 files, +296 / −26 |
| CMake/toolchain | large private Clang/LLD/libc++/ThinLTO work |
| `tools/precache` | +270 / −498 |
| `launcher/`, `pkgstream/`, `gta6/` | private-only |

## Prioritized adoption list

### P0 — watchdog / shared library

1. `58f6b76f04` APR completion fix + `GuestAprRead.cpp`. Verified absent in our `Apr.cpp`; likely the intermittent ~30 s guest stall at `app.elf+0x8480190`.
2. `256b5f3322` AJM Opus whole-input fix; private has an equivalent adaptation at `Ajm.cpp:1406`; verify with `GuestAjm`.

### P0 — loop/hang

3. `3f79cab853b` — guard every compute loop.
4. `416ba94eeac` — uniformization loops progress when a wave splits.
5. `10880bb0e7c` — guard compute loops whose barriers only follow merge.
6. Side branch `fix/v117-hang`: `f56cba45175` (live-lane quad votes), `2989b0b5e76` (pixel helper lanes), `4288cc4c2bd`, `0f5050a0884`. Not in AnyKyty HEAD; cherry-pick onto a vendor branch or reimplement.

### P1 — wave64/EXEC/LDS/barriers

- `775db515` wave64 first lane via subgroup reduction.
- `decda4c5` lane-invariant BDA loads across lane pairs.
- `55879efa` dispatch-bound EXEC masks.
- `7a8ab241`, `25481fc2` WQM/helper masks.
- `55fe6ebf` same-address LDS stores keep last lane.
- `c83f32f8`, `2e497b03` predicated wave-uniform LDS stores.
- 8-bit atomics `86157879`, `9b0115cb`, `c97002a6`, `3cc64f78`.
- `6f15827dac` `KYTY_WAVE_SPLIT_CHECK` differential A/B.

### P1 — descriptors / RT / mesh

- `82039de925` RADV descriptor-table writes.
- `52ba8ee3f8` retain draw-template descriptors on partial rebind.
- `1ae9f70b0e` mirror use on cached read views.
- `55a7903ed6` AMDVLK ray-query AS layout.
- `3e8d68a66b` mesh output clamps; `6986971be7` layered mesh draws.
- Private has mesh-as-compute fallbacks (`1799fb37`, `89aa5663`, `3293e915`); adapt, don’t replace.

### P1 — VRAM / mirror / residency

- `53d4b0cee2` unbacked AMM PRT pages.
- `440a4d333b`, `c0953bbc55`, `2bae56c503` Linux DMA-BUF imports.
- `f8e4a759b7`, `00db33c4b1`, `a99f0566f0`, `33b1ac3ff9` sparse/multi-buffer/two-window mirror.
- `9899d4c04c` host-import heap budget (`KYTY_HOST_IMPORT_BUDGET_MB`) — verified missing in private.
- `06cf017bf11` 8 MiB mirror chunks, best-fit packing — verified missing in private; adapt to our segmented mirror.
- `2eae5f8d6a`, `0b811e9693`, `15d4980919`/`f8672d91e6`, `859d1e4b28` device-memory exhaustion, large-mirror targets, WDDM-spill budgeting, pipeline release under pressure.

### P1 — pipeline cache / binaries / async

- `133f62aa12` store each driver pipeline binary once — verified missing in private.
- `33fbeb6bc1` NVIDIA restore; `0b0b4bcfab` driver cache hits as restored; `b563b628ee` create precooked pipelines at first use.
- `08d7f10cc8` no GPL fast-link on RADV.
- `4236b5c6`, `2d29151a`, `ede792ab`, `bce61624`, `c040734d`, `e7123db0`, `41863877` async pipeline/compile fixes.
- `61e011ce`, `ff616804`, `fb7190df`, `44fdcb91` ahead mirror table, cached rebind, guest-host fast paths.

## Migration strategy

1. **Remotes:** `upstream-simn` (`bde2a6a7`), `upstream-boyko` (`f408b1ed`), `donor-gtavi` (`647789e9`). Never full-merge into `pristine`.
2. **Vendor branches:** `vendor/anykyty-20261206`, `donor/boykopovar-20261207`. Cherry-pick with `-x` and `Cherry-picked-from:` notes.
3. **Sequence:** P0 APR → loop/hang → low-conflict shim/pipeline → precook/audit → mirror/VRAM last.
4. **Flags/seams:**
   - Keep title-specific material in `gta6/`, `launcher/`, `pkgstream/`, docs.
   - Convert the private pixel guard into a generic `LoopGuard` option; register in `Settings.cpp` and docs (`check_kyty_settings.py`).
   - Mirror changes behind existing flags; VideoOut behind `ANYPS5_*`; overlay via `performanceOverlayHost`; pipeline safety via `KYTY_PIPELINE_LIBRARIES=0`, `KYTY_SHADER_CACHE=0`, `KYTY_PIPELINE_BINARIES=0` for conservative runs.
   - Do not transplant boykopovar `libSceAgcDriver/Graphics` or `core/shader`; port library-level fixes only.
5. **Conflict hotspots:** `guestMirror.cpp`/`bufferCache.cpp`, `ShaderRecompiler`/`LoopGuard`/`spirvEmitterFlow`, `KytyShim/tests/CMakeLists.txt`, `DisplayWindow.cpp`, CMake toolchain, `tools/precache/`, overlay.

## Licensing

- All three donors are GPL-2.0-only; copying/modifying is permitted with notices; the combined work remains GPL-2.0-only.
- Preserve `{fmt}`, xxHash, magic_enum, xbyak, zydis, FidelityFX, Kyty MIT, CC0, shadPS4 notices.
- Apache-2.0 WITH LLVM-exception files are compatible under the exception; keep notices.
- No GPL-3 shipped code. Do not copy game-derived assets, converted executables, keys or system files.

## Risks

- Full merge infeasible: 3,423 upstream-only commits and ~55k histories.
- Mirror divergence: private segmented 40 GiB mirror vs upstream redesign.
- Shader stamp: any change under `core/kyty/graphics/shader/**` invalidates precook.
- GFX8/RADV gap: upstream measurements are mostly RDNA2+/NVIDIA.
- Watchdog root cause may be APR, not the pixel loop; fix and test first.
- Side branches are stale (~470 commits behind HEAD).

## Regression tests

- GTA VI baseline via `gta6/tools/run_session.py`, async off/on, 16k guard, conservative cache.
- APR `GuestAprRead.cpp`; AJM `GuestAjm.cpp`.
- Shim tests: `AtomicDivergentBarrier`, `LoopGuardBarriers`, `ComputeExecution`, `WqmExecActiveLanes`, `MeshOutputBounds`, `RtContextPick`, `ComputePipelineBinaries`, `BufferCachePages`, `MirrorWindows`, `DescriptorTables`, `GuestHostHeapBudget`, `WaveSplit*`.
- `tools/hw-oracle` + `compare_results.py` (recompiler side only on Polaris).
- Precook audit `KYTY_PIPELINE_COMPILE_AUDIT=1` + `kyty_precook_audit.py --require-zero`; `startup_gate.py`.
- `check_kyty_settings.py`, `check_conventions.py`, validation layer.

## Realistic performance opportunities

1. Precook + pipeline binaries: largest win; removes in-game compiles.
2. Pipeline binary dedup: fewer repeated large compute compiles.
3. RADV-specific paths already present; do not re-enable fast-link.
4. Mirror/host-import budget and chunk packing: less device churn.
5. Async/program-lock fixes: fewer Execute/Resolve stalls.
6. Wave-split A/B: key GFX8 lever.
7. Keep FPKG streaming; no upstream equivalent.

## Verified conclusion and final addendum

Exactly three commits introduce PPSA38500 references in boykopovar/AnyPS5:

```text
58f6b76f04  APR write-address completion          ✅ verified
256b5f3322  AJM Opus whole-input decode            ✅ verified
217ba2b28e  rect lists through geometry programs   ✅ verified, not applicable to Kyty core
```

Coverage status:

- ✅ Verified by direct file/clone inspection and full-SHA `git show`.
- ⚠️ Subject/short SHA only; patch not individually inspected.
- Remaining unsearched: PPSA38500 mentions outside `docs/dev/debt` in boykopovar (other docs, source comments, deleted/archived files, commit messages on side branches, PR discussions), and any additional findings in the 56k-commit history. `grep` of simnJS `docs/`+`core/` found no PPSA38500/GTA VI strings; its history was not pickaxed.
- The three SHAs above are the only ones surfaced before the full-history search was stopped.

Verified missing in the private tree:

- the APR compact write-address branch (`(first & 0xfff) == 0x205`) in `Apr.cpp`;
- host-import heap budget `9899d4c04c` (only `KYTY_HOST_IMPORT_AUDIT` is present);
- 8 MiB mirror chunks / best-fit packing `06cf017bf11` (private uses a segmented mirror);
- `KYTYCB2` pipeline-binary store/dedup `133f62aa12`.

Verified present/adapted in the private tree:

- AJM whole-input equivalent at `Ajm.cpp:1406` (`job.kind != Decode || Resampling`);
- `KYTY_WAVE_SPLIT_CHECK` files;
- RADV descriptor-table writes and GPL-off behavior documented;
- private mirror admission (`8f82f51363`, `c8a2ebb376`) and pixel-loop guard flags.

The APR fix is the highest-value P0 candidate and should be tested before assuming the pixel loop is the only watchdog cause.
