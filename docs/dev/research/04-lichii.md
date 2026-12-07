# Track 04 — lichii (Switch / Switch 2)

- Research model: `opencode-go/hy4-flash`
- Date: 2026-12-07
- Status: complete
- Read-only research; no source or driver changes.

## Verified repository

| Fact | Value |
|---|---|
| Repo | `zortos293/Lichii` |
| Branch | `nx2` |
| HEAD | `7e2908e8ad9be79b0af61bb35a3a49d96dd12394` (2026-12-07) |
| License | GPL-3.0-or-later combined work; per-file SPDX mix (GPL-3, GPL-2-or-later, 0BSD, MIT, MPL) |
| Activity | ~1,860 commits in Nov 2026; 186 in Dec so far |

## Identity correction

Lichii is an experimental **Nintendo Switch / Switch 2** emulator (Eden/yuzu lineage), not PS5/AGC. No AGC, EXEC, BVH or PS5 code. Its value is host-side Vulkan architecture and Polaris-specific findings.

## High-value Polaris findings

- **DCC:** on RADV before GFX10 with wave64-only, host colour compression is never used in GENERAL and every transition fully decompresses. Lichii disables colour compression via `VK_EXT_image_compression_control` (keeping depth compression) and reports **9.5 → 21 FPS** on RX 580 in OoT. Commit `d58753224d78fb4038989475974ccad2538b0ade`.
- **Silent VRAM→GTT spill:** after each allocation, `vmaGetAllocationMemoryProperties` detects a device-local request placed in host memory; spilled bytes feed the retention controller. Observed 288–424 MiB silently spilled; 50–57 → 20–26 FPS with “out of memory 0 MiB”. Commit `333a483641229c7016dbbf78aef74d1e9bd0f114`.
- **Retention controller:** follow the lowest recent driver budget, raise slowly, 150-frame minimum eviction age while room exists, raw age under pressure, burst reserve, host commit reserve. `texture_cache/eviction_age.h`, `host_memory_limit.h`.
- **Polaris pipeline worker cap:** legacy GCN capped to two driver pipeline workers. Commit `118a52ab518031389997d33fe1c901b20f240329`.
- **Polaris detection before fp16 disable** (`fce9c5fd25c66558eb8ed4e9e5ca9129589a5e7d`).

## Other mechanisms

- Memory classes: DeviceLocal / Upload / Download / Stream; VMA `WITHIN_BUDGET`, `AUTO_PREFER_DEVICE`, `MIN_MEMORY`; retry without budget bit on OOM.
- Large-image admission: texel/byte caps, reject or sparse fallback, mip-tail compaction.
- Sparse unbound images on AMD: one shared zeroed 64 KiB aliased block (`130c255e`).
- Image pool: 5 s max age, 1 GiB cap, incremental destruction.
- Aliasing: alias/overlap tracking, write-back before drop, alias-aware framebuffer validation.
- Wave32 guest on wider hosts: extract 32-lane chunks, broadcast reconstruction; the inverse mapping is needed for GFX8.
- Divergence: ballot/shuffle/scan semantics; demote only divergent barriers; shared loads after warp-synchronous stores.
- LDS/atomics: 32/64-bit shared and storage atomics, CAS, bounds pass, storage write extent.
- Descriptor indexing: descriptor buffers/heaps, capacity checks, `NonUniform` checks in `radv_offline`.
- Loop termination: bounded uniform prologue (256 steps), trap guards, loop-carried iterator fixes.
- Mesh fallback: compute-generated meshlets before the consuming pass; no BVH/RT implementation.
- Pipeline cache: versioned guest-environment records; GPL subset linking; `VK_KHR_pipeline_binary` per-device blobs; async emission verified word-for-word against reference SPIR-V.
- GPU trace: `.lxtrace` records guest inputs, memory blobs, submits, presents; headless replay with PNG + XXH3 hashes.
- Offline RADV/ACO compile: fake-device drm-shim for gfx1030+, not GFX8.
- Hang diagnostics: device fault/address binding, `RADV_DEBUG=hang` with shader naming, polling with timeout, watchdog.

## Licensing

GPL-3.0-or-later combined work. No source may be copied, adapted or linked into GPL-2.0-only AnyKyty. Even GPL-2.0-or-later files are part of a GPLv3 whole here. Use behavior/design facts only.

## Risks

- License incompatibility.
- Guest ISA mismatch (NVN2/Kepler/Ampere vs AGC/RDNA).
- No GFX8 coverage in `radv_offline`; RX 580 claims must be reproduced on hardware.
- High velocity, AI-assisted history; single-machine performance claims.
- Captures/traces contain game data; keep private.
- Wave semantics are inverted: GFX8 is wave64-native.

## AnyKyty ideas

1. Budget-aware VMA with silent-spill detection fed into retention.
2. Retention controller with lowest-recent budget, age hysteresis, burst reserve.
3. Large-resource admission caps; sparse aliased zero block on AMD.
4. Polaris colour-compression disable A/B (verify on RX 580).
5. Shader determinism checklist: NaN min/max, declared outputs, misaligned 64/128-bit accesses, demote placement, bounded loops, `NonUniform` descriptors.
6. Wave masking in the correct direction for GFX8.
7. Barrier/LDS/atomics correctness.
8. Pipeline cache versions keyed on guest environments; GPL subsets; pipeline binaries.
9. GPU trace/replay, offline compile, shader-sweep differential.
10. Hang diagnostics and watchdogs.

## Source references

- `docs/nx2/{amd,gpu-trace,shader-precompile,async-native-pipelines}.md`
- `tools/nx2/radv_offline/`
- `src/video_core/vulkan_common/vulkan_memory_allocator.{h,cpp}`
- `src/video_core/texture_cache/{eviction_age,host_memory_limit,image_pool}.h`
- `src/video_core/renderer_vulkan/{fast_graphics_pipeline.h,vk_pipeline_binaries.*,mesh_fallback.h}`
- `src/shader_recompiler/{profile.h,frontend/ampere/trap_guards.h,backend/spirv/emit_spirv_warp.cpp}`
- `src/video_core/gpu_trace/`, `src/tests/video_core/`

**Bottom line:** strongest source of host-side Vulkan/Polaris policy findings; no code reuse.
