# Track 07 — RADV / amdgpu / TTM / VMA memory

- Research model: `opencode-go/hy4-flash`
- Date: 2026-12-07
- Status: complete
- Read-only research; no driver patches.

## Verified refs

| Repo | Ref | SHA | Date |
|---|---|---|---|
| Mesa main | `main` | `88822f81398dab99eae7e45c64f16fb99bbc354b` | 2026-12-07 |
| Mesa 26.2.8 | `staging/26.2` | `94d50afc1368ab743f9df2ae386e148d4fb50d16` | 2026-11-25 |
| Linux | `master` | `292ac9b693fa0ccb541abb54c60a8507507ce364` | 2026-12-06 (7.4-rc6) |
| VMA | `v3.5.0` | `0f1a757da579831283413295cc7f3b47eb521c77` | 2026-10-26 |

Target: Fedora 45, Linux 7.3.7, Mesa/RADV 26.2.8, RX 580 POLARIS10, PCI `0000:26:00.0`.

## Empirical target snapshot

- Heap 0: 11.69 GiB, no flags → GTT.
- Heap 1: 8.00 GiB, `DEVICE_LOCAL` → VRAM; ReBAR active (8 GiB BAR).
- 7 memory types; device-local, 32-bit device-local, GTT WC/cached, host-visible device-local.
- `sparseAddressSpaceSize` ≈ 127.996 GiB (26.2.8 reports this; main changes it).
- `maxBufferSize = maxMemoryAllocationSize = 0xfffffffc` ≈ **4 GiB**.
- Sparse: binding, residency buffer/2D/3D, aliased = true; MSAA sparse false; standard 2D block shape true; 3D false; aligned mip size false; non-resident strict true.
- Extensions: `VK_EXT_memory_budget`, `VK_EXT_memory_priority`, `VK_EXT_external_memory_host` (alignment 4096), `VK_KHR_pipeline_binary`, `VK_EXT_graphics_pipeline_library`, `VK_EXT_descriptor_buffer`, `VK_AMD_memory_overallocation_behavior`.

Budget semantics measured with our process holding no `VkDeviceMemory`:

```text
VRAM: size 8.00 GiB  budget 7.83 GiB  usage 0   (deficit 367 MB = desktop/reserved)
GTT:  size 11.69 GiB budget 11.65 GiB usage 0   (deficit 41 MB)
```

This verifies: **`heapBudget` includes global/desktop usage; `heapUsage` is only this process.**

## VRAM/GTT semantics

- `radv_physical_device.c:427-583` builds heaps; `has_dedicated_vram` true; `all_vram_visible` true with 8 GiB BAR; with ReBAR there are only GTT + one DEVICE_LOCAL heap.
- Device-local uses `NO_CPU_ACCESS`; host-visible device-local uses `CPU_ACCESS`; GTT uses `GTT_WC` or `HOST_CACHED`.
- **Do not hardcode heap indices**; discover by heap/type flags.
- Kernel: GART default 256 MiB on Polaris (`gmc_v8_0.c`), `amdgpu.gart_size` override; ReBAR `amdgpu.rebar=-1` auto.
- CPU access to invisible VRAM triggers migration via `amdgpu_bo_fault_reserve_notify` (visible VRAM or GTT).
- TTM eviction: VRAM → invisible VRAM → GTT → SYSTEM; discardable BOs can be dropped; multihop moves; LRU priority buckets; kernel counters `NUM_BYTES_MOVED`, `NUM_EVICTIONS`, `NUM_VRAM_CPU_PAGE_FAULTS`, `VRAM_USAGE`, `VIS_VRAM_USAGE`, `GTT_USAGE`.
- **Vulkan cannot request “move this BO to GTT”.** Emulate migration by destroy + recreate + copy. `AMDGPU_GEM_CREATE_DISCARDABLE` and `VK_AMD_memory_overallocation_behavior` are the only adjacent knobs.

## VK_EXT_memory_budget

Formula (`radv_physical_device.c:3227-3417`):

```
heap_budget = heap_size - global_heap_usage + app_heap_usage
free_space  = heap_size - min(heap_size, max(internal_usage, system_usage))
heapBudget  = free_space + internal_usage
heapUsage   = internal_usage
```

- `internal_usage` is the per-process alloc tracker; imported/exported/userptr BOs counted; shared memory inaccurate.
- `system_usage` is global `AMDGPU_INFO_MEMORY`.
- Budget clamped to heap size; unused entries zeroed.
- It is a **guideline**, may change with outside activity; not a hard limit.
- `VK_AMD_memory_overallocation_behavior=DISALLOWED_AMD` is a process-local cap against heap size, not budget; it disables TTM’s natural GTT fallback and converts pressure into hard OOM.

## Sparse and aliasing on GFX8

- Enabled for Polaris (`family >= POLARIS10` in 26.2.8; main enables GFX7+ with exclusions).
- 3D block shape and aligned mip size false on GFX8.
- **Alignment 64K** (`RADV_SPARSE_BUFFER_ALIGNMENT`; commit `cb8da4bb419`). 32 MiB chunks are 64K-aligned.
- **`maxBufferSize` 4 GiB**: a single 40 GiB sparse buffer is illegal. Split into ≥10 sparse buffers (≤4 GiB each) or use a sparse image. Our mirror must remain segmented.
- Binding path coalesces adjacent same-BO ranges; non-coalesced runs are VA ioctls; bind storms are expensive.
- **GFX8 PRT global hazard:** enabling PRT sets device-global `VM_PRT_CNTL` and disables unmapped-access faults (“Disabling VM faults because of PRT request!”). Unmapped reads do not reliably fault for the whole GPU.
- **GFX8 NULL-PRT SMEM bug:** GFX6–8 SMEM loads on a NULL PRT page return garbage instead of zero. RADV uses a shared zero BO in the LOW VA half and forces UBO descriptors to LOW VA. `residencyNonResidentStrict=true` does not imply garbage-free SMEM reads unless the workaround applies.
- Aliasing supported; Vulkan requires explicit layout/content management.
- Main-only fixes (not 26.2.8): sparse VA size correction `66e32e946`, PRT control-bit init `16e4f03d4`.

## Pipeline caching

- `VK_KHR_pipeline_binary` enabled; blake3 keys; internal cache true, prefers internal false, compressed false.
- `VK_EXT_graphics_pipeline_library` enabled with ACO; fast-linking true.
- Cache blobs are device-specific: vendorID, deviceID, pipelineCacheUUID, driverVersion. Store per device/driver.
- 26.2.8 documented fast-linked GPL hang is GFX11 fragment interlock; **no GFX8 confirmation** for our suspected GPL hang. Treat fast-link as suspect on Polaris and keep a monolithic fallback (`RADV_DEBUG=nogpl` for diagnostics only).
- Relevant fixes: color attachment remapping with fast-GPL (25.1.9), GPL binary import leak (25.2.5), RT pipeline binary import (26.2.5).

## Descriptor indexing, priority, host memory

- `VK_EXT_descriptor_buffer` enabled; offset alignment 4; descriptor-buffer memory requirements force 32-bit-addressable types; GFX8 lacks `has_desc_resource_level`.
- `VK_EXT_memory_priority` maps priority to BO priority 28; kernel clamps to 32; TTM LRU hint only.
- `VK_EXT_external_memory_host` enabled iff `has_userptr`; alignment 4096; only cached GTT types; creates userptr BO; host must synchronize and keep the pointer alive; not for VRAM or sparse backing.
- Kernel userptr multi-VMA fix `d577b68a` is in 7.4-rc1, not 7.3.7.

## VMA 3.5.0 caveats

- `VMA_ALLOCATION_CREATE_WITHIN_BUDGET_BIT` budget check is implemented only for **dedicated** allocations; pooled allocations can create new blocks beyond budget.
- `VMA_ALLOCATION_CREATE_CAN_ALIAS_BIT` prevents dedicated allocation; aliasing requires manual size/alignment/type-bit computation.
- `vmaGetHeapBudgets` uses the extension when enabled; refresh throttled to 30 operations unless `vmaSetCurrentFrameIndex` forces it.
- Defrag only computes moves; the app must recreate/copy/update descriptors; **never moves across memory types**.
- Priorities are hints; `pHeapSizeLimit` is VMA-side only.
- Must be custom: tiering, cross-heap migration, texture LRU/pinning, host spill, sparse chunk state machine, budget headroom, DCC-risk policy, cache keying.

## Mesa/amdgpu regressions relevant to this target

26.2.8 contains:

- sparse SSBO/UBO residency emulation (`a0d39a29da3`), SMEM NULL-PRT fixup (`3237666fc41`), defer NULL-PRT BO (`36f31751872`).
- sparse coherent/64K alignment (`d4d6d8e4775`, `cb8da4bb419`).
- imported fd VRAM accounting (`97618eee3d4`).
- DCC mip init on GFX8 (`2f2c7be18f0`).
- ACO GFX8 16-bit ffma (`38c4461c78a`).
- DCC decompression compute/SRGB (`a14f83ac508`), radeonsi L2 writeback (`8cb5d8d4`).

Main/26.3 only (not 26.2.8):

- DCC decompression for memory→image indirect copies on GFX8–9 (`17d2ba9ba1c`).
- disable TC-compatible CMASK for multilayer MSAA on GFX8 (`296f54853c8`).
- Polaris SDMA FENCE/POLL_REGMEM workaround (`ad87645279b`, `04245227e44`).
- BO cache cap on dedicated VRAM (`c93d1fb74bf`).
- linear VRAM suballocator (`9ed4a9c4868`), cached GTT for IBs (`ac9b247de16`).
- sparse D16 load scalarization (`1f4952878d7`), keep DCC compressed in GENERAL on GFX8–9 (`ac3c53d75a6`).
- sparse VA/control-bit fixes (`66e32e946`, `16e4f03d4`).

Linux 7.3.7 includes:

- Polaris 10 SDMA3 NOP workaround (`752480ad629`).
- GFX8 IP-block soft reset recovery (`3ad38c26019`).
- PRT mappings off VM BO state lists (`04b48274e98`).
- GMC8 VM faults delegated to soft IRQ (`40cc2b423d9`).
- PRT uAPI flag fix (`a4459233939`), VM fault info barriers (`6df8e84aa6b`), GFX6–8 recovery masks (`1972763505d`), GTT recovery race fix (`24775b2e8bc`), APU GTT cap (`5e70f6804b4`), TTM dm-cgroup reclaim (`bd4f284df04`, `3d33e9c726d`).
- Not in 7.3.7: userptr multi-VMA fix (`d577b68a`, 7.4-rc1); GFX12 SDMA DCC workaround (`eaeac1498b2`, irrelevant).

## Emulator vs driver responsibility

Emulator owns policy:

1. Discover heap roles/types; never assume count/indices.
2. Poll budget per frame; headroom = budget − usage − margin; admission control.
3. Tiering/migration by recreate + copy + destroy; LRU, priority hints, pin hot resources.
4. Host spill cache/file-backed; explicit fences; optional external host memory for GTT staging.
5. Sparse layout: multiple ≤4 GiB buffers, 64K-aligned chunk binds, coalesce, residency bitmap, avoid unbound SMEM reads on GFX8.
6. DCC policy: disable compression on mirrored/aliased/migratable textures; avoid DCC on GFX8 resources that will be SDMA-copied or sparse-bound.
7. Pipeline cache per device/driver/UUID; gate GPL/fast-link on suspect hardware; monolithic fallback.
8. Validation counters.

Driver/kernel owns mechanism:

- VRAM/GTT/SYSTEM migration and eviction (TTM).
- Sparse VA map/replace/clear, PRT control, GFX8 global fault behavior.
- GPUVM fault detection, ring reset/recovery.
- DCC state/metadata/decompression.
- Host-pointer pinning/coherency.
- `heapBudget`/`heapUsage` values and overallocation semantics.

## Desktop / cross-vendor risks

1. GFX8 global PRT effects can affect other apps; keep sparse lifetime short, zero-fill unbound SMEM ranges, test with another Vulkan app.
2. Budget is soft and volatile; desktop usage moved it by hundreds of MiB in seconds.
3. `WITHIN_BUDGET` is not a real gate for pooled VMA allocations.
4. `DISALLOWED_AMD` can turn pressure into hard OOM and remove GTT fallback.
5. Binding overhead: 40 GiB / 32 MiB = 1280 chunks; full rebind is ~1280 VA ioctls; stage incrementally.
6. GFX8 SDMA hangs and recovery gaps; avoid SDMA-heavy copy patterns if hangs reproduce.
7. DCC + aliasing/migration can corrupt; 26.2.8 misses later GFX8 DCC fixes.
8. GPL/fast-link is suspect; no GFX8 confirmation.
9. Cross-vendor heap layouts, budget accounting, userptr, cache UUID, sparse alignment, maxBufferSize and priority meaning differ; feature-detect.
10. Descriptor buffers are ~4 GiB / 32-bit; a 40 GiB mirror cannot be one descriptor-buffer range.

## Validation metrics

- Per heap/frame: budget, usage, headroom, allocation count/bytes; compare `/sys/.../mem_info_{vram,gtt,vis_vram}_used`.
- Kernel: `NUM_EVICTIONS`, `NUM_BYTES_MOVED`, `NUM_VRAM_CPU_PAGE_FAULTS`, GPUVM faults.
- Sparse: binds/sec, ioctls/sec, coalescing, unbound read sites, VA high-water, bind latency.
- Tiering: recreations/sec, copy bandwidth, LRU hit, spill bytes, OOM count.
- Stability: dmesg `ring timeout|VM fault|GPU reset|Disabling VM faults because of PRT`, device-lost, frame p99, desktop FPS.
- Pipeline: hit/miss, `VK_PIPELINE_BINARY_MISSING_KHR`, fast-link on/off.
- Zero-copy: alignment failures, coherency both directions, fence correctness.

## Bottom line

The environment is favorable: ReBAR, 8 GiB device-local, ~128 GiB sparse VA, all needed extensions. The hazards are:

- GFX8 global PRT fault behavior and NULL-PRT SMEM garbage;
- 4 GiB per-buffer limit (mirror must stay segmented);
- soft/dynamic budgets;
- Mesa 26.2.8 lagging GFX8 DCC/SDMA fixes;
- VMA `WITHIN_BUDGET` not gating pooled allocations.

No driver patching is needed or justified; all mitigations can live in AnyKyty.
