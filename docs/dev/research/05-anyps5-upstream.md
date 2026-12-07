# Track 05 — current AnyKyty upstream

- Research model: `opencode-go/hy4-flash`
- Date: 2026-12-07
- Status: complete
- Read-only research; no source or driver changes.

## Verified upstream

| Fact | Value |
|---|---|
| Repo | `simnJS/AnyPS5` |
| Branch | `AnyKyty` |
| HEAD | `bde2a6a7c05e540626fed32c7fa8f40792f03196` (2026-12-06) |
| License | GPL-2.0-only |
| Reachable commits | 54,247 |
| Since 2026-12-02 | 592 commits |
| Third-party notices | KytyPS5 GPL-2.0 + InoriRus MIT; `alignment.h` CC0; `fault_buffer_process.comp` shadPS4 GPL-2.0-or-later |

## Architecture

```
game → libSceAgc / libSceAgcDriver Submit
     → KytyShim (PM4 queues, guest memory, faults, presentation)
     → core/kyty (PM4 handlers → Resolve → Execute → Record → Vulkan)
     → libSceVideoOut
```

The Kyty core is the only GPU driver; the historical AnyPS5 `Execution/`/`Graphics/` driver and `core/shader` recompiler were removed.

Key paths:

- `core/kyty/graphics/guest_gpu/`
- `core/kyty/graphics/host_gpu/` (`memoryTracker`, `pageManager`, `vma`, `localMemoryBudget`, `renderer/`)
- `core/kyty/graphics/shader/recompiler/` (frontend/ir/backend)
- `core/kyty/graphics/host_gpu/renderer/pipeline/`
- `core/libs/prx/libSceAgcDriver/KytyShim/`
- `core/libs/prx/libSceAgc/` and `libSceAgcDriver/Submit/`

## The new shader model (#499)

There is no generic “shader refit”; refit means ray-tracing BLAS refit. The old shader/refit model was replaced by the **#499 shader model**, merged 2026-12-01/02:

- one module per guest program, keyed only by program + real static state (wave mode, float mode, export formats);
- no frozen descriptor specialization: V# read at run time; formats/strides/bounds from descriptors;
- images through one fixed bindless heap with typed arms;
- memory access as mirror base + address for admitted windows;
- no compile in game: every program precooked offline;
- three cache layers: stable guest recipes, disposable SPIR-V, content-addressed driver binaries (`VK_KHR_pipeline_binary`);
- phases P0–P4.

## Why #314/#439 were closed

Not patched in place.

- **#314**: three-loop BVH leaf walk; lanes walked past a 10,781-entry bound and read `(0,0)`; 1.2–2.6 million passes per 100 ms; 16k guard produced no report and a ring timeout; later stall at an indirect draw.
- **#439**: RX 6800 ring timeouts at first-scene preparation; crash stack named `GuestHostView::ImportRun → vkAllocateMemory`.
- Both closed as obsolete after the new shader model, memory path and precook.

## Loop handling

```
EmptyWalkIterations       = 4096
EmptyWalkNativeIterations = 65536
ComputeLoopIterations     = 1 << 20
```

- Empty BVH walks are bounded when `KYTY_RT_EMULATION=0`.
- `GuardComputeLoops` refuses loops containing a barrier shared by several waves; unstructured dispatcher programs stay unguarded.
- Full semantics in `docs/dev/THIRD_PARTY_KYTY.md:653`.
- A lower global 16k cap is not a fix; it truncates legitimate walks.

## Memory

- `MemoryTracker`/`RegionManager`/`PageManager`: CPU/GPU dirty bits, invalidation, download ranges, write faults, hot-page write watch (userfaultfd/`PAGEMAP_SCAN`/`GetWriteWatch`).
- `GuestMirror`: `LargestSize=864 GiB`, `Headroom=96 GiB`, `ChunkBytes=8 MiB`, `AdmitBytes=32 MiB`, `PageBits=14`, `MaxBindsPerCall=256`; on-demand binds, `PickCold` LRU, spill/bind stats.
- `GuestHostView`: zero-copy host imports, DMA-BUF on Linux, budget/refusal (`KYTY_HOST_IMPORT_BUDGET_MB`), audit.
- VMA: primary + spill allocators; `VK_EXT_memory_budget`, heap limits, 3072 MiB desktop / 1024 MiB headless reserve, `KYTY_MEMORY_BUDGET_MB`; `VK_EXT_memory_priority`.
- Admission: reserve = total/5 clamped 4–12 GiB (`KYTY_ADMISSION_RESERVE_MB`), checkpoint margin; waits for reserve.
- Telemetry: mirror/texture/heap_texture/color/depth/buffer/stream/staging/upload/download/indirect/tiling/blas/tlas/other; `[kyty-mem]` lines; residency replay tool.

## Shader correctness

- WaveSplit for wave64 programs on 32-subgroup devices, with workgroup-memory rendezvous; `KYTY_WAVE_SPLIT_CHECK` A/B.
- Barrier uniformity, SSA rewrite, EXEC-mask tests.
- Descriptor/resource tracking, SRA/SRT walking, BDA planning, table modes.
- BVH/ray query emitters; native RT with oracle/check/fallback switches.
- Mesh via `VK_EXT_mesh_shader`; layered mesh draw splitting.
- Post-12/02 fixes: WQM exec-mask fixes, AMDVLK AS layout, DCC stamping, descriptor rebind retention.

## Pipeline and precook

- `KYTY_ASYNC_PIPELINES=0|1|2`; mode 1 background pipeline with ≤20 ms wait; mode 2 broader.
- Manifest `# kyty pipeline manifest v1` (`M`,`P`,`T` records); code store `KYTYCODE`; shader store zstd+xxh3; `KytyPC2` Vulkan cache; `KYTYCB2` compute binaries; legacy `KYTYCB1`.
- Stamp is SHA-256 of files in `core/kyty/CMakeLists.txt`; any change under `core/kyty/graphics/shader/**` invalidates the precook.
- `kyty_precache`, `cache_store.py`, `graphics-precache/`, `kyty_precook_audit.py`, `startup_gate.py`.

## Tests

231 shim tests; `ctest -R '^(kyty_shim_.*|guest_gpu_fault|guest_host_write_filter|agc_kyty_shaders|guest_clock_pause(_scaled)?)$'` with Vulkan validation; fixtures include `AsyncPipelineWaits`, `ComputePipelineBinaries`, `DescriptorTables`, `ImageHeapReads`, `FixedLoopTail`, `AtomicDivergentBarrier`, `Bda*`, `Rt*`, `FrameCaptureRoundTrip`.

Frame replay: `FrameReplay.cpp`, `Replay.cpp`, `frame_replay_compare.py`, `frame_capture_minimize.py`, strict/no-synthesize/repeat.

Hardware oracle: `tools/hw-oracle` with `HW_ORACLE_RUNTIME=vulkan` and `compare_results.py`.

## GFX8 / Polaris caveat

Upstream targets PS5 as `gfx1013` (RDNA1) and validates RDNA2–4. No GFX8/Polaris enablement; only a test skip for Polaris10 lacking `samplerFilterMinmax` (`f740e964a9ee`). We must own GFX8 validation: WaveSplit, no mesh/RT hardware, sparse limits, DCC, pipeline binaries, fp16.

## Adoption order

0. Pin/vendor upstream; add `upstream` remote; vendor branch + patch series.
1. Build, checks, profiler, test seams.
2. AGC/Submit/KytyShim adapter; keep VideoOut/overlay isolated.
3. Shader recompiler + pipeline/precook behind a flag.
4. Memory: VMA budgets/spill/admission, sparse mirror, host imports, DCC.
5. RT/mesh fallbacks; delete the old model.

## Conflict hotspots

- `core/kyty/graphics/shader/**` invalidates the precook stamp.
- `KytyShim/include` is the AGC↔Kyty contract.
- `Settings.cpp` and docs must match (`check_kyty_settings.py`).
- Our Clang/LLD/LTO whole-tree build is a large surface; keep it outside `core/kyty/CMakeLists.txt`.
- Custom mirror admission, VideoOut and overlay belong in shim/adapters.

## Licensing

GPL-2.0-only. Compatible with our tree; preserve KytyPS5 GPL-2.0 + InoriRus MIT, CC0 and shadPS4 notices. No title-specific IDs or game data upstream.

**Bottom line:** the documented architectural fix for our exact hang; the main work is GFX8 enablement and migration.
