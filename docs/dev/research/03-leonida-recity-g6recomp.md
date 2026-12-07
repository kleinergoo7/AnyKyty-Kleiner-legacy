# Track 03 — Leonida / ProjectReCity / G6Recomp

- Research model: `opencode-go/hy4-flash`
- Date: 2026-12-07
- Status: complete
- Read-only research; no source or driver changes.

## Verified availability

| URL | State | Notes |
|---|---|---|
| `ProjectLeonida/Leonida` | 404 | no redirect |
| `ProjectLeonidaL/leonida` | 404 | no evidence of official account |
| `ItsNotRexed/Leonida` | 404 + DMCA 2026-11-24 | takedown swept 3,007 repos |
| `ProjectLeonida/mandy` | 451 + DMCA 2026-12-03 | official successor; blocked |
| `ProjectLeonida/Mandy-MacOS` | 200, GPL-3.0 | separate macOS port |
| `pixl27/ProjectReCity` | 200, GPL-3.0-or-later | rebrand of Leonida; pre-boot |
| `Kajcsi/G6Recomp` | 404 | no official successor |
| `zsy-miao/G6Recomp` | 200, GPL-3.0 | unverified reupload; not used |

No official archive or successor can be used safely. Do not use unverified mirrors or leaked content.

## ProjectReCity

- Native Windows recompilation/loader for the **Xbox Series** GTA VI build v1.0.2.1, Vulkan renderer.
- Status: **pre-boot**; no pipelines, draws or present path.
- Stack: Python tooling, C++20 runtime, .NET 8 asset exporter, LLVM 21 AMDGPU disassembler, SPIRV-Tools, Vulkan SDK.
- Pipeline: verify user copy by SHA-256 manifest, carve/unpack/disassemble 26,503 shaders, translate RDNA2 → SPIR-V, export assets, prebuild a Vulkan pipeline cache.
- Shader contract: one invocation = one lane; wave = subgroup; wave64 needs 64-wide subgroup or explicit emulation; EXEC is a per-invocation active flag; 144-byte push constants.
- D3D12_XS → Vulkan layer: compact command IR replayed into fresh `VkCommandBuffer`s; barriers, clears, copies, resolves, queries, reserved-resource tiling metadata, descriptor heaps.
- Not implemented: root signatures, PSOs, draws, swapchain/present.

## Public GPL-2 projects found

| Project | License | Relevance |
|---|---|---|
| `JamesCicada/GTAVI-Recomp` | GPL-2.0-only | PS5 build → AnyPS5, AGC → Vulkan/SPIR-V; explicit no-game-content policy |
| `boykopovar/AnyPS5` | GPL-2.0-only | relinker, 413 system libraries, RDNA→SPIR-V, PPSA38500 observations |
| `p-portela/SCARAB` | GPL-3.0 | measured Xbox ABI facts; reference only |
| `rpatty-dev/PercyStar` | custom non-commercial | no reuse |
| `breadbbbb/rpf9-explorer` | no license | no reuse |

These GPL-2 projects are the license-compatible modernization leads.

## Transferable mechanisms

- Single BDA arena for buffers/descriptor heaps/code; separate image-key range; ReBAR-aware upload placement.
- AnyPS5: guest arena, `VK_EXT_external_memory_host` imports, 64 MiB windows, budget-driven LRU, host placement on OOM.
- Sparse/PRT residency: partially resident depth planes checked per bind; PRT aperture; unmapped-base entries refused; pending-store generations.
- Shader: lane-per-invocation, EXEC active flag, wave64 emulation, LDS/VALU/cross-lane fuzzers, irreducible-CFG dispatch loop.
- AnyPS5: `RdnaDecoder → ControlFlow → Translation → Optimization → SPIR-V`; wave64-on-32-lane handling; LDS→coherent storage beyond device limit; atomic barrier workaround; split-call loop cap; BVH node-format tests.
- AOT/async: prebuilt pipeline cache, shader disk cache, pipeline journal replayed on a thread pool, LRU bounded, GPL fast-link libraries.
- AGC modularity: `libSceAgc` register/default-state frontend vs `libSceAgcDriver` AGC stream → Vulkan backend; shader IR independently testable.
- Capture/replay: command-list IR replay, pipeline recipes, shader-request captures, APR/AMM command buffers.
- Differential testing: CPU RDNA interpreter vs SPIR-V mini-interpreter; hardware oracle.

## Licensing

ProjectReCity is GPL-3.0-or-later, derived from Leonida, and documents game-derived data. **Facts only; no code or data.** GTAVI-Recomp and boykopovar/AnyPS5 are GPL-2.0-only and compatible with our tree. Facts/formats/measured behavior may be reimplemented clean-room; code/comments/tables may not.

## Risks

- Legal/provenance is highest: ProjectReCity is a rebrand of a DMCA’d tree with game-derived manifests/data.
- Technical mismatch: Xbox/RDNA2/gfx1013 vs PS5/AGC/gfx803; mesh/RT paths have no GFX8 equivalent.
- Evidence quality: mostly self-reported; AnyPS5 hardware oracle does not cover gfx803.
- Scale: 58 GiB pools, 1.67M entities, 3.8 GiB pipeline caches — far beyond 8 GB VRAM.
- Unmeasured: compact AMM PRT record, partially resident textures, BVH builder DXIL path, loop semantics.

## AnyKyty ideas

1. Use GTAVI-Recomp / boykopovar/AnyPS5 as the GPL-2 modernization references.
2. Keep AGC frontend / shader IR / Vulkan backend independently testable.
3. Adopt pipeline journal/recipe caching; use frame replay for differential A/B.
4. Treat RAGE streaming claims as hypotheses; measure on the actual title.
5. Do not import ReCity’s code, manifests, extracted data or shader corpus.

## Source references

- `recity/docs/{design,shader_validation,testing,pipeline_check,d3d12_vulkan}.md`
- `anyps5/docs/dev/{ARCHITECTURE,HW_ORACLE}.md`, `debt/shader.md`, `debt/libSceAgcDriver.md`
- `gtavi-recomp/README.md`, `docs/research/{related-projects,limitations-and-risks}.md`
- DMCA: `github/dmca` `2026-11-24-take-two.md`, `2026-12-03-take-two-4.md`

**Bottom line:** dead/DMCA/pre-boot sources; the GPL-2 leads are the actionable result.
