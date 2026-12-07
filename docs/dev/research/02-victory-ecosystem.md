# Track 02 — VIctory / VIctory-Hydra ecosystem

- Research model: `opencode-go/hy4-flash`
- Date: 2026-12-07
- Status: complete
- Read-only research; no source or driver changes.

## Verified repositories

| Repository | Status | HEAD | License |
|---|---|---|---|
| `Marvisak/VIctory` | HTTP 451 + DMCA takedown 2026-12-01 | unverifiable | not verifiable |
| `rorodev6/victory` | 200 | `860436944b03bd5baf784386a58170f3b965dc5a` | GPL-3.0-or-later |
| `ToLIManl/VIctory-Hydra` | 200 | `60d36c72792e60643b6905947444af4ea98c0c58` | GPL-3.0-or-later |

The DMCA notice covers the entire ~2.7k-repository fork network, including PS5 and Xbox builds. `rorodev6` and Hydra share no commit ancestry; Hydra is a re-imported aggregation.

## Identity

An Xbox Series X|S GTA VI compatibility layer: native title + Xbox GDK HLE, D3D12.X → D3D12, GFX10 machine code → DXIL SM 6.6, Windows first; Linux only via Proton. No PS5/AGC frontend, no Vulkan backend, no frame graph.

## Mechanisms worth studying

- One-instruction-per-machine-instruction SSA IR with explicit EXEC, SCC and M0.
- EXEC-mask lowering to per-lane booleans over reduced ordered BDDs; wave-wide barrier regions.
- Wave64 → Wave32 folding for 32-lane hosts (the inverse direction is needed for guest Wave32 on GFX8).
- LDS disjoint-range and lane-private address proofs; atomics.
- Descriptor/root-parameter tracing and waterfall loops; `v_readfirstlane`.
- 64 KiB shadow pages, dirty journal, quarantine before reuse.
- 64 MiB block pools, pressure-aware spares, age-based eviction.
- Reserved-resource mip residency and transient aliasing.
- BLAKE3 content-addressed shader cache keyed on translator sources + switches.
- Async pipeline workers with a per-frame budget.
- Capture/replay with GPU timestamps, pixel diffs, divergence experiments.
- BVH instruction emulation plus a Rust CPU reference.
- Mesh output linking; mesh fallback workaround.
- DirectStorage/XMem replacement while preserving title-visible counters.

## Not usable

- GPL-3.0-or-later code.
- DMCA’d fork network, game-derived shader dumps/tables/offsets.
- Fixed-offset RAGE binary patches.
- D3D12/WDDM-specific heap and residency APIs.
- Hydra’s `bcpack-tables.bin`, explicitly outside its license.

## Relevant commits

- `e9765a7` — fix device loss introduced by wave64 update.
- `51f1627` — ordered `v_cmp_lg` on AMD hosts.
- `934e67f`, `d348b9a` — AMD-only instruction emulation.
- `37eb26c`, `0730009` — pipeline caches and warm cache.
- `0781f61`, `6f07e7b`, `d8ef24b` — staging/placed textures, parallel reads, 64-thread hashing.
- `3c81420`, `a4e7f1d`, `6638098`, `6285e19` — descriptor indexing, dynamic slots, per-lane descriptors.
- `60d36c7` (Hydra) — sparse CPU mirrors, VRAM discard, zero-copy overflow, stream pool.
- `897a1fe` — Wave64→Wave32 folding integration.
- `cf698fa` — `split_lds` disjoint-write barrier elision.
- `a3f529b` — Wave32 LDS, DXIL opt, BVH-bin skip.
- `162eab3` — enhanced barriers, VRS Tier 2, host list reuse.

## Licensing

GPL-3.0-or-later. No code may be copied, ported line-by-line or merged into GPL-2.0-only AnyKyty. Public architecture docs may inform clean-room implementation. The DMCA’d network is a legal risk; do not mirror or ingest game-derived data.

## Risks

- Legal: DMCA covers the family, including PS5 builds.
- Platform mismatch: no AGC, no Vulkan, no frame graph.
- Evidence quality: single-rig claims; Hydra history squashed; no GFX8 validation.
- Title-specific offsets and build identities.
- Performance dominated by copies/readback on the reported rigs.

## AnyKyty ideas

1. RDNA2/GFX10 decoder + SSA IR for PS5 containers, written from scratch.
2. For GFX8, implement Wave32→Wave64 lowering (pair guest waves; 64-bit masks; wave-wide barriers).
3. Descriptor tracing to Vulkan bindings with bindless fallback.
4. 64 KiB shadow memory with dirty journal, age/quarantine eviction, VMA tiers.
5. Sparse mip residency and transient aliasing with explicit barriers.
6. BLAKE3 shader cache key; async compile with deadlines; persistent `VkPipelineCache`.
7. Capture/replay with GPU timestamps, pixel diff, divergence experiments.
8. CPU/SwiftShader reference for emulated special instructions (BVH first).
9. Mesh/task fallback as compute-generated meshlets; RT fallback as compute BVH traversal.
10. Study honest engine budget reporting; do not adopt binary offsets.

## Source references

- `crates/victory-shader/src/{gfx10,native,ir,structure,resource,fold,bvh}.rs`
- `crates/victory-shader/src/emit/{mod,lds,mesh_link,diff_tests,folded_tests}.rs`
- `crates/victory-gpu/src/{host,list,queue,watch,memory,pool,inplace,tiles,alias_rt,shader_cache,residency}.rs`
- `crates/victory-gpu/src/pipeline/{make,library,host}.rs`
- `crates/victory-gpu/src/replay/`
- `docs/{architecture,replay,wave64-folded,fork-ray-tracing,windows-memory,shader-memory-validation,asset-policy}.md`

**Bottom line:** high-value divergence/EXEC/LDS architecture literature; no code reuse; DMCA risk.
