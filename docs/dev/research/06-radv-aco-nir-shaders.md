# Track 06 — RADV / ACO / NIR shader execution

- Research model: `opencode-go/hy4-flash`
- Date: 2026-12-07
- Status: complete
- Read-only research; no driver patches.

## Verified Mesa baseline

- Canonical: `https://gitlab.freedesktop.org/mesa/mesa`.
- Research HEAD: `88822f81398dab99eae7e45c64f16fb99bbc354b` (2026-12-07).
- Mesa 26.2.8 tag: `36cc09f44f7b267b27c399e039265c21bc98e691`.
- `github.com/mesa3d/mesa` does **not** exist; only GitLab is authoritative.

## GFX8 / Polaris facts

| Property | Value |
|---|---|
| Vulkan API | 1.4 for GFX8+ |
| Wave size | always 64; no wave32 |
| Subgroup size | 64, min=max |
| Sparse binding | enabled on Polaris; historically fragile |
| DCC | supported on GFX8; mipmap zero-init bug fixed in 26.2.8 |
| Descriptor buffer/heap | enabled |
| GPL | available with ACO |
| Memory budget/priority | enabled |
| Pipeline binary | enabled |
| Native RT/BVH | GFX10.3+ only |
| Mesh/task | GFX10.3+ only |
| `shaderFloat16` | off by default on GFX8 |
| Non-uniform descriptor indexing native | false on all RADV; lowered by NIR |

## Polaris regressions and fixes

Sparse:

- `567e1b56ef9` — sparse VM mappings disabled pre-Polaris; Polaris “works well enough”.
- `1c8881fc605` — sparse queue/features disabled when VM sparse unsupported.
- `4a76ed16d94`, `292460670a8` — sparse pre-Polaris experimental; CP DMA not sparse on GFX6–9.
- `25eb836eec6` — CP DMA broken with NULL PRT pages on GFX8–9 from Polaris10; use compute path.
- `41fa9653865`, `a0d39a29da3` — emulate sparse residency for SMEM/SSBO/UBO.
- `cb8da4bb419`, `d4d6d8e4775` — sparse alignment 64K; coherent sparse fix.
- `42e3b38810e` — sparse default on GFX7+ main/26.3 only, not 26.2.8.

DCC:

- `2f2c7be18f0` — fix initializing DCC with mipmaps on GFX8 (in 26.2.8).

Compiler/queue:

- `38c4461c78a` — ACO GFX8 16-bit ffma used GFX9 opcodes; fixed in 26.2.8.
- `72a8e816c46` — fp16 on GFX8 only for vkd3d.
- `8b246991a51`, `d75cc60373b`, `7fdf9769061` — MTYPE=UC gang wait/semaphore fixes for GFX8 compute queues (26.3/main, not 26.2.8).
- `ad87645279b`, `04245227e44` — Polaris SDMA hangs on FENCE/POLL_REGMEM (26.3/main).
- `PKT3_LOAD_SH_REG_INDEX` compute-queue hang before GFX10.3; driver disables grid-size-from-user-SGPR on Polaris.

Recommendation: no system driver patches; upgrade to Mesa 26.3 for the Polaris SDMA/gang fixes.

## Wave32/Wave64 and EXEC

On GFX8, wave size is 64 and RADV implements subgroup ops natively:

- structured control flow, no EXEC register in SPIR-V;
- ACO reconstructs EXEC per loop and saves/restores masks;
- `v_readfirstlane` → `OpGroupNonUniformBroadcastFirst`; must be first **active** lane;
- `ds_bpermute` → subgroup shuffle; GFX8 uses native full-wave bpermute;
- ballot must be strict (AND with EXEC), not relaxed;
- prefix sums/scans use subgroup group operations, not LDS/atomics;
- `s_barrier` → `OpControlBarrier` in uniform control flow; all invocations must reach it;
- 8/16-bit guest ops should stay 32-bit unless fp16 is exposed;
- avoid raw-address loads that bypass RADV’s NULL-PRT SMEM mitigation.

## Loop guard diagnosis

- A per-lane loop cap changes guest semantics; iteration 16,001 truncates output. Raising the cap hides it only until a longer list appears.
- A 10 s hang is consistent with barrier convergence, not cap magnitude. If lanes exit at different iterations and a workgroup barrier is inside/after the loop, only some lanes arrive → deadlock until the kernel watchdog.
- A correct guard must be uniform across the subgroup/workgroup (broadcast a single max) or moved to dispatch granularity.
- Out-of-bounds reads are zero-filled only with `robustBufferAccess`/`nullDescriptor`; without robustness, garbage can make a list walk never terminate.
- `amdgpu.lockup_timeout` is a diagnostic knob, not a fix.

## Descriptors, RT, mesh

- Descriptor indexing works but non-uniform native is false; decorate lane-varying indices `NonUniform`.
- Descriptor buffers use compact emulated layouts; query via `vkGetDescriptorEXT`, never guest layouts.
- `VK_EXT_descriptor_heap` is enabled by default in 26.2.8; `RADV_DEBUG=noheap` disables.
- Native RT/BVH and mesh/task are unavailable on GFX8; `RADV_EXPERIMENTAL=emulate_rt` is not game-grade.
- GPL works with ACO; a 26.2.8 fix covers independent sets + dynamic buffer offsets.

## Extension semantics

- `VK_EXT_memory_budget`: always enabled; budget = heap_size − global_usage + app_usage; advisory, includes driver allocations.
- `VK_EXT_memory_priority`: maps priority to RADV BO priority; placement/eviction hint only.
- `VK_KHR_pipeline_binary`: enabled; opaque driver/version-specific blobs.
- `VK_EXT_graphics_pipeline_library`: available; test dynamic offsets after linking.
- Sparse: 64K alignment, compute copy/fill, NULL-PRT SMEM workaround.

## Emulator bug vs driver limitation

Emulator must fix:

- per-lane guard changing termination;
- non-uniform exit feeding a barrier;
- missing `NonUniform`;
- wrong `readfirstlane`/ballot/EXEC semantics;
- non-robust guest loads;
- fp16 assumptions on GFX8;
- requiring RT/mesh on GFX8.

Driver/hardware limitations:

- no wave32 on GFX8;
- sparse pre-Polaris disabled; Polaris fragile;
- Polaris SDMA/gang bugs fixed only in 26.3;
- `PKT3_LOAD_SH_REG_INDEX` compute hang;
- fp16 gating;
- no native RT/mesh;
- DCC mipmap bug fixed in 26.2.8;
- kernel watchdog.

## Regression tests

1. Uniform vs per-lane guard with a barrier; expect uniform completes, per-lane deadlocks.
2. List-walk cycle at 1/16,383/16,384/self-loop nodes; expect invalid-pointer report, not truncation.
3. Robust OOB reads and null descriptors; expect zeros.
4. Ballot/readfirstlane with lanes 0–2 masked; expect strict active-lane result.
5. Subgroup scan/shuffle on GFX8 including inactive lanes.
6. Sparse bind/unbind 64K pages; CP DMA vs compute copy; parallel jobs; dmesg VM faults.
7. DCC mipmapped zero-allocated image; compare `RADV_DEBUG=nodcc`.
8. fp16 emission with/without vkd3d app name.
9. Descriptor indexing with per-lane indices; `NonUniform` on/off; descriptor buffer vs heap.
10. GPL split + dynamic offsets; pipeline binary reload.
11. `RADV_DEBUG=hang`, `fullsync`, `nocompute`; temporarily raise lockup timeout for diagnosis only.

**Bottom line:** our 16k cap was the wrong layer; correctness requires uniform guards, explicit pointer/range validation, robust loads, and standard subgroup semantics. No driver patches.
