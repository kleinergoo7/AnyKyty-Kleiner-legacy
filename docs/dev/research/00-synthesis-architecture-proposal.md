# Final architectural proposal — AnyKyty modernization for GTA VI / GFX8

- Date: 2026-12-07
- Basis: finalized tracks 01–11 under this directory
- Status: finalized planning proposal. No source changes.
- Scope: preserve pristine behavior; fix correctness first; evaluate architecture and Rust in parallel; defer non-essential rewrites.

## 1. Final decision

**Correctness first, architecture second, Rust last.**

1. **Milestone 1 is C++ only.** Fix the APR completion path, shader correctness, synchronization and the regression harness before any structural change.
2. **Arbitrary loop caps are diagnostic only.** They are not a fix. Correct handling requires uniform guards, empty-walk bounds, pointer/range validation and correct subgroup semantics.
3. **Adopt upstream correctness fixes selectively**, not a wholesale rebase: AnyKyty `AnyKyty` as the graphics reference, boykopovar as a library-fix donor, GTAVI-Recomp as docs/tests only.
4. **Add minimal capture/replay and differential testing before major architecture work.** They are the safety net for every later change.
5. **Validate every Polaris-specific claim independently.** Do not assume lichii’s DCC result, upstream RDNA results, or any reported speedup transfers to AnyKyty on the RX 580.
6. **No Rust in the correctness milestone.** Evaluate Rust in parallel against stable C++ interfaces; adopt only where a measurable benefit exists and no resource manager is duplicated.
7. **Preserve the pristine layers:** direct FPKG streaming, launcher, upstream ImGui overlay, optimized Ubuntu 24.04 chroot/Clang/LLD build, cross-vendor fallback and desktop stability.

## 2. Preserve list

- `pristine` branch history and verified build artifacts.
- Direct FPKG streaming and `gta6/tools/prepare_game.py`; no extraction of the 198 GB package.
- Launcher/profile handling (`gta6/tools/run_session.py`, `launch_game.py`).
- Upstream KytyPS5 ImGui overlay and its host glue.
- Ubuntu 24.04 chroot build via `noble-run.sh`, Clang/LLD/libc++/ThinLTO.
- Direct FPKG/guest-memory model and existing safeguards.
- Cross-vendor behavior: no hard dependency on RADV-only paths outside capability gates.
- Desktop stability: budgets and reserves must keep the compositor responsive.
- Existing tests and harnesses; extend, do not replace.

## 3. Milestones

### M0 — Baseline and regression harness (days)

- Freeze the current async-off stable profile as the reference.
- Record baseline: VRAM/GTT/host RSS, frame time, in-game FPS, watchdog/ring reset counts, shader/store stamps.
- Run the existing GTA VI harness and shim tests unchanged.
- Acceptance: reproducible baseline, no new failures.

### M1 — Correctness: APR, shader semantics, synchronization (C++ only)

Deliverables:

1. **APR completion fix** `58f6b76f04` from boykopovar + `GuestAprRead.cpp`.
   - Verified absent in our `Apr.cpp`; the title can spin on an unwritten completion flag.
   - Test the APR case, then a full GTA VI session before assuming the pixel loop is the only watchdog cause.
2. **Uniform loop guards and correct termination.**
   - No per-lane cap that changes guest termination.
   - For loops containing or feeding workgroup barriers: broadcast a single max across the workgroup or guard at dispatch granularity.
   - Keep empty-walk bounds (`4096` / `65536`).
   - Add explicit guest pointer/range validation and cycle detection where a list walk can run away.
3. **Upstream shader correctness fixes** (generic, not title-specific):
   - `3f79cab853b`, `416ba94eeac`, `10880bb0e7c`.
   - Live-lane wave-loop fixes from `fix/v117-hang`: `f56cba45175`, `2989b0b5e76`, `4288cc4c2bd`, `0f5050a0884`.
   - Wave64/EXEC/LDS: `775db515`, `decda4c5`, `55879efa`, `7a8ab241`, `25481fc2`, `55fe6ebf`, `c83f32f8`, `2e497b03`.
   - Descriptor correctness: `82039de925` (already recorded), `1ae9f70b0e`, `52ba8ee3f8`.
4. **Synchronization/replay correctness:** adopt the relevant host-import, descriptor-rebind and mirror-use fixes only after the core correctness tests pass.
5. **Regression tests:** `GuestAprRead`, `GuestAjm`, `AtomicDivergentBarrier`, `LoopGuardBarriers`, `ComputeExecution`, `WqmExecActiveLanes`, `BufferCachePages`, `MirrorWindows`, `DescriptorTables`, `WaveSplit*`.

Acceptance:

- No guest watchdog at the known offsets; no ring reset in a 15-minute run.
- No guest `SIGSEGV` from truncated compute.
- `KYTY_WAVE_SPLIT_CHECK` reports no unexpected differences.
- Existing tests pass; no new validation-layer errors.

**No Rust in M1.**

### M2 — Minimal capture/replay and differential testing (C++)

Deliverables:

1. Extend the existing `aps5-frame-*` format minimally:
   - `SparseBind`, `DescriptorState`, `PipelineKey`, `ResourceState`, `Wait/Release`.
   - Self-describing manifest: commit, stamps, device profile, settings, expected hashes.
2. Strict replay: `--strict --no-synthesize`, fixed clocks/env, reset verification, pixel-diff references.
3. External gates: GFXReconstruct at the Vulkan layer (MIT), RenderDoc for first-bad-pixel. Keep them process-level.
4. Differential harness:
   - Existing `tools/hw-oracle` recompiler side on Polaris; hardware side only where gfx1013 hardware exists.
   - SPIRV-VM (MIT) for straight-line ALU; no full RDNA interpreter yet.
   - Add a small independent GCN/RDNA ALU/EXEC/LDS interpreter incrementally; seed-driven, skip-counted.
5. Golden frames: PNG + XXH3 within the same build/driver/clock class; thresholds for TAA/particles.

Acceptance:

- A captured frame replays deterministically on the same device.
- A backend change that alters sparse binding, descriptor state or layouts fails the replay comparison.
- Differential harness catches a deliberately mutated expectation and passes a hand-written twin.

### M3 — Polaris validation and hardware workarounds (independent)

Validate each, with A/B and acceptance; do not assume reported gains.

1. **DCC**
   - A/B: baseline vs `RADV_DEBUG=nodcc` vs `VK_EXT_image_compression_control` disabled for colour.
   - Test mipmapped zero-allocated images, aliased/migrated resources, SDMA copies.
   - Acceptance: no corruption; measure in-game FPS; do not promise lichii’s 9.5→21.
2. **Sparse/PRT**
   - ≤4 GiB per sparse buffer, 64K alignment, coalesced binds.
   - GFX8 global PRT behavior: test with another Vulkan app running; verify unmapped SMEM reads are zero-filled via RADV’s LOW-VA workaround.
   - Stress bind/unbind, parallel jobs, dmesg VM faults; no stale reads.
3. **Wave32/Wave64**
   - GFX8 is wave64; test lane-pair vs split (`KYTY_WAVE_SPLIT_CHECK`).
   - Strict ballot, active-lane `readfirstlane`, scan/shuffle, LDS last-lane.
   - Acceptance: guest-visible results match; no divergence deadlock.
4. **Pipeline/GPL**
   - Keep GPL fast-link off on RADV; monolithic fallback.
   - Pipeline binaries keyed by device/driver/UUID; test reload, dynamic offsets, shader-object interactions.
   - Acceptance: no hang/device-lost; cache hit correctness.
5. **Hardware workarounds vs general architecture**
   - Hardware-specific: DCC policy, PRT/NULL-PRT, fp16 gating, 4 GiB limit, pipeline worker cap, SDMA avoidance.
   - General: uniform guards, empty-walk bounds, pointer validation, `NonUniform`, robust loads, descriptor model, cache keys.
   - Hardware workarounds stay behind capability flags and are not presented as generic upstream fixes.

### M4 — Precook and pipeline binaries

- Adopt AnyKyty precook (`tools/precache/`, `graphics-precache/`, `cache_store.py`, `kyty_precache`).
- Pipeline-binary dedup `133f62aa12`; first-use creation `b563b628ee`; NVIDIA restore only if relevant.
- Zero-compile audit: `KYTY_PIPELINE_COMPILE_AUDIT=1`, `kyty_precook_audit.py --require-zero`, `startup_gate.py`.
- Acceptance: no shader compile after guest entry; cold/warm start measured; no regression in correctness.

### M5 — Memory policy and tiering

- Unify the policy: one target for VMA heap limits, mirror, textures and descriptor heaps; `Automatic`/`Fixed`; reserve = max(1024 MiB, measured desktop + driver overhead), capped, with hysteresis.
- Detect silent VRAM→GTT placement via `vmaGetAllocationMemoryProperties`; feed retention.
- Enforce or deliberately disable the mirror resident cap; no refusal that breaks a sparse read.
- Pressure controller: soft/medium/hard, anti-thrash; graceful degradation.
- Acceptance: no OOM/refusal abort; stable 30-minute run; desktop responsive.

### M6 — Optional Rust evaluation only

No production Rust until M1–M5 are stable and interfaces are frozen. Prototypes may consume C++ interfaces through a single batched C ABI.

## 4. APR fix (M1 detail)

- Cherry-pick `58f6b76f04` to a vendor branch, then apply to `pristine` with `-x` and a `Cherry-picked-from:` note.
- The commit adds compact write-address completion in `libkernel/Apr.cpp`; the title polls a completion flag that was never written.
- Test: `GuestAprRead.cpp` native compact-write case, then a GTA VI session past `/savedata0/Player`.
- If the watchdog persists, continue with the shader/synchronization work; do not assume the APR fix explains all stalls.
- Licensing: GPL-2.0-only donor; preserve notices.

## 5. Shader correctness rules (M1 detail)

- **Loop guards:** diagnostic caps only. Correct fix = uniform guard for barrier-bearing loops, empty-walk bounds, pointer/range validation, cycle detection.
- **Subgroup semantics:** standard SPIR-V subgroup ops; strict ballot; first **active** lane; no hand-rolled LDS for shuffle/scan.
- **EXEC/divergence:** structured control flow; no per-lane serialization that changes guest results.
- **LDS/atomics/barriers:** workgroup scope, uniform barriers; last-lane semantics; 64-bit atomics where guest requires.
- **Descriptors:** `NonUniform` on lane-varying indices; clamp/null-descriptor fallback; do not copy guest descriptor layouts.
- **Memory:** robust or explicit zero-fill for OOB; never rely on garbage to terminate a list.
- **fp16:** keep 32-bit unless deliberately exposed; GFX8 default off.
- **Wave split:** validate both lane-pair and split paths on GTA VI compute.

## 6. Capture/replay and differential testing (M2 detail)

- Primary: extend `aps5-frame-*`; do not replace with GFXReconstruct.
- Record guest inputs, PM4 submits, memory ranges/deltas, shader/ABI registrations, plus sparse/descriptor/pipeline/resource/wait records.
- Strict replay, fixed clocks, reset verification, pixel diff; hash only within the same build/driver/clock class.
- External tools: GFXReconstruct (MIT, process), RenderDoc (MIT, interactive), RMV/RGA (MIT, process); no RGP on RX 580.
- CPU reference: start with ALU/EXEC/LDS; SPIRV-VM (MIT) for straight-line ALU; grow an independent GCN/RDNA interpreter; do not vendor MPL/Apache code into the GPL-2 binary.
- Golden assets stay private; CI uses synthetic fixtures.

## 7. Polaris-specific validation (M3 detail)

| Item | Independent test | Acceptance |
|---|---|---|
| DCC | baseline vs `RADV_DEBUG=nodcc` vs compression-control disabled; mip/alias/SDMA cases | no corruption; measured FPS; no assumed transfer |
| Sparse/PRT | ≤4 GiB buffers, 64K binds, unbound SMEM reads, parallel jobs, other Vulkan app | zero-filled reads; no VM fault/hang; no cross-app corruption |
| Wave/EXEC | lane-pair vs split, strict ballot, active-lane broadcast, LDS last-lane, scan/shuffle | guest-visible results match; no deadlock |
| Pipeline/GPL | fast-link off/on, monolithic fallback, binary reload, dynamic offsets | no hang/device-lost; cache key correctness |
| fp16 | emit f16 with/without vkd3d profile | feature-gated; no GFX9 assumptions |
| SDMA | compute vs SDMA copies under load | no Polaris FENCE/POLL_REGMEM hang |

Do not ship a Polaris workaround without a documented failure it fixes and an A/B result on this card.

## 8. Hardware-specific vs general architecture

**Hardware-specific (keep behind capability flags):**

- Polaris DCC/colour-compression policy.
- PRT global behavior and NULL-PRT SMEM zero-fill.
- 4 GiB per-buffer sparse segmentation.
- fp16 gating.
- Polaris pipeline worker cap and SDMA avoidance.
- GPL fast-link gating.
- `samplerFilterMinmax` gate.

**General architecture (upstreamable as generic):**

- Uniform loop guards, empty-walk bounds, pointer/range validation.
- `NonUniform` descriptor decorations, null-descriptor fallback.
- Robust/zero-filled guest loads.
- Runtime descriptor model, fixed image heap.
- Precook, pipeline cache keying, manifest stamps.
- Capture record extensions, replay controls, differential harness.
- Memory policy admission, retention, pressure controller, tiering.

## 9. Rust evaluation

**Decision: defer production Rust; evaluate in parallel; no Rust in M1–M2.**

| Candidate | Rust benefit | C++/upstream alternative | Decision | Conditions |
|---|---|---|---|---|
| Memory-policy decisions (budget, reserve, retention) | Strong typing, easy property tests | Existing `LocalMemoryBudget`, `MirrorEviction`, texture thresholds; mature, integrated | **Preserve C++**; prototype Rust policy as a pure function behind C ABI only if measurable | Stable inputs/outputs; no duplicate allocator; batched FFI; no per-frame call storm |
| Resource ownership tracking | Ownership model could prevent leaks/races | `MemoryTracker`/`RegionManager`/`PageManager` are deeply integrated with Vulkan lifetimes, faults and dirty bits | **Preserve C++** | A rewrite would duplicate the manager and risk coherence; not justified |
| Compilation scheduling | Safe concurrency, work stealing | Existing pipeline cache, admission, async workers, queue limits; upstream mature | **Preserve/refactor C++** | Adopt upstream async fixes; no Rust scheduler |
| Cache management (pipeline/manifest/index) | Good CLI/offline tooling, parsing | Existing `kyty_precache`, `cache_store.py`, manifest/store formats | **Rust for offline tools only, if needed** | Separate process or narrow C ABI; same file format; no runtime duplicate |
| Capture/replay | Good serialization/analysis tooling | Existing `aps5-frame-*`, `FrameReplay`, `frame_replay_compare.py`; GFXReconstruct/RenderDoc | **Preserve C++; optional Rust analyzer** | Process-level, read-only format consumer; no runtime replacement |
| Shader compiler | Safety, pattern matching | Existing C++ recompiler integrated with SPIR-V/IR/ABI | **No Rust** | Rewrite cost/risk far exceeds benefit |
| Renderer backend | Safety | Vulkan C++ types, VMA, pipeline caches | **No Rust** | FFI would cross the hottest path and duplicate ownership |

Rules for any future Rust component:

1. Consume stable C++ interfaces through a **single batched C ABI**; no per-frame chatty FFI.
2. One owner per resource domain; Rust must not create a second allocator/tracker.
3. License audit: MIT/Apache-2.0 compatible with GPL-2.0-only; no GPL-3 crates.
4. Measure against the C++ implementation on the same workload; adopt only with a clear benefit (safety defect class removed, measurable throughput/latency, or tooling).
5. Keep the C++ path as fallback for cross-vendor builds.

## 10. Preserve / refactor / replace / rewrite decisions

| Subsystem | Decision | Licensing | Effort | Expected benefit | Validation |
|---|---|---|---|---|---|
| AGC packet builders (`libSceAgc`) | **Preserve** | GPL-2 | — | Byte-observable correctness | Golden TSVs |
| `libSceAgcDriver/Execution` | **Refactor** | GPL-2 | 2–4 w | Capture/replay seams, serials | Frame replay, APR/AJM tests |
| `KytyShim` | **Refactor/adapt** | GPL-2 | 3–6 w | Memory/faults/presentation separation | Shim tests, GTA VI |
| Command processor/PM4 | **Preserve** | GPL-2 | — | Existing decoding | PM4 fuzzer, dumps |
| Shader recompiler | **Adopt upstream + refactor** | GPL-2 | 4–8 w | Correct loop/wave/descriptor semantics | `WaveSplit`, `LoopGuardBarriers`, `ComputeExecution` |
| Pipeline cache/precook | **Adopt upstream + refactor** | GPL-2 | 4–8 w | Largest throughput win; no in-game compiles | Precook audit, binary reload |
| VMA/budget/admission | **Refactor** | GPL-2 + MIT VMA | 4–8 w | No OOM/refusal; adaptive reserve | Budget sweep, 30-min run |
| Guest mirror | **Refactor** (segmented) | GPL-2 | 4–8 w | Host spill, ≤4 GiB segments, cap | Sparse stress, residency replay |
| Texture cache | **Preserve/refactor** | GPL-2 | 2–4 w | Retention/spill policy | Cache GC tests, frame time |
| MemoryTracker/ownership | **Preserve** | GPL-2 | — | Correct dirty/fault handling | Tracker tests, replay |
| Capture/replay | **Preserve + extend** | GPL-2; MIT tools | 2–4 w | Deterministic A/B | Round-trip, pixel diff |
| Differential harness | **Preserve + extend** | GPL-2; MIT SPIRV-VM | 3–5 w | Catches semantic regressions | Canaries, hw-oracle |
| Renderer device abstraction | **Refactor later** | GPL-2 | 8–16 w | Backend modularity | Replay, cross-vendor |
| D3D12 backend | **Do not build now** | GPL-3 refs only | 12–24 w | Not needed for GTA VI | — |
| Build toolchain (Clang/LLD/LTO) | **Preserve** | GPL-2 | — | Optimized Ubuntu build | Reproducible build |
| Launcher/FPKG streaming | **Preserve** | GPL-2 | — | Direct streaming | Run harness |
| Overlay | **Preserve** | GPL-2 | — | Upstream ImGui | Screenshots |
| Rust runtime components | **Defer / no rewrite** | Audit if used | 2–4 w prototype | Uncertain | A/B vs C++ |
| Rust offline cache/capture tools | **Optional, deferred** | MIT/Apache only | 2–4 w | Tooling only | Format compatibility |

## 11. Migration and cherry-pick strategy

- Remotes: `upstream-simn` `bde2a6a7`, `upstream-boyko` `f408b1ed`, `donor-gtavi` `647789e`.
- Vendor branches: `vendor/anykyty-20261206`, `donor/boykopovar-20261207`.
- Cherry-pick order: M1 APR → shader/sync → M2 capture/tests → M3 Polaris validation → M4 precook → M5 memory.
- Never full-merge; 3,423 upstream-only commits.
- Keep title-specific work in `gta6/`, `launcher/`, `pkgstream/`, docs.
- Conflict hotspots: `guestMirror.cpp`/`bufferCache.cpp`, `ShaderRecompiler`/`LoopGuard`/`spirvEmitterFlow`, `KytyShim/tests/CMakeLists.txt`, `DisplayWindow.cpp`, CMake toolchain, `tools/precache/`, overlay.

## 12. Risks

- APR may not explain all watchdog/`SIGSEGV` cases.
- GFX8 is unvalidated upstream; every wave/DCC/sparse/pipeline claim needs local A/B.
- The mirror is highly customized; upstream mirror patches can regress RX 580 behavior.
- Shader-store stamp churn invalidates precook.
- DCC/aliasing and PRT have device-global side effects.
- Budget volatility and VMA `WITHIN_BUDGET` limitations.
- Rust FFI can duplicate ownership and add latency; no core rewrite.
- Apache/MPL tooling must stay external; SPIRV-Tools linkage needs legal review.
- Performance expectations must stay realistic; RX 580 will not reach 60 FPS on this title.

## 13. Validation and acceptance

Metrics:

- VRAM/GTT/host RSS, board usage, mirror spilled chunks, imported bytes.
- Frame time p50/p95/p99, in-game FPS, compile stalls.
- Evictions/migrations/refills/refusals, pressure level.
- Ring timeouts, device-lost, OOM, guest aborts/SIGSEGV, dirty-state conflicts.
- Desktop compositor FPS/stability.

Acceptance:

- 30-minute GTA VI run with no ring reset, device-lost, OOM/refusal abort or truncated-compute crash.
- No shader compile after guest entry once precook is enabled.
- Replay determinism and differential harness canaries pass.
- Desktop remains responsive.
- No new validation-layer errors.
- Separate hardware workarounds documented and gated.

## 14. Performance expectations

- **Correctness fixes remove crashes; they do not guarantee FPS gains.**
- **Precook/pipeline binaries** are the largest expected throughput win.
- **Polaris colour-compression disable** is a candidate, not a promise; measure independently.
- **Silent-spill detection/retention** prevents collapse under pressure; measure.
- **Async fixes** reduce CPU stalls; measure with the profiler.
- **Do not assume** lichii’s 9.5→21 FPS or upstream RDNA results transfer to AnyKyty/RX 580.

## 15. Stop point

This proposal is finalized for planning. The next action is implementation of M1 in C++:

1. APR `58f6b76f04`.
2. Generic loop/wave correctness.
3. Synchronization and regression tests.

Rust work remains evaluation-only until M1–M5 are stable.
