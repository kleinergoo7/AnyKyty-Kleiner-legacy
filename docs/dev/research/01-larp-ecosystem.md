# Track 01 — larp / larp-amd ecosystem

- Research model: `opencode-go/hy4-flash`
- Date: 2026-12-07
- Status: complete
- Read-only research; no source or driver changes.

## Verified repositories

| Repository | Default branch | HEAD | License |
|---|---|---|---|
| `larpcity/larp` | `main` | `ecbd66eb0b5a7c6684629f2d8950623823d8e61c` | GPL-3.0-or-later |
| `iceboerg00/larp-amd` | `main` | `52b27468d8b3126c0d89d449e978b2af69a61d94` | GPL-3.0-or-later |

Both are Rust 2024, very active. `larp-amd` is a packaged fork (4.5.1) of `gamingwithhomie/larp`, which has the same HEAD as `larpcity/larp`.

## Identity correction

larp is **not** a PS5/AGC project. It is an Xbox Series/Scarlett compatibility layer: the native Xbox title runs on Windows with D3D12.X interception; on Linux it runs through Proton + vkd3d-proton. There is no AGC frontend, no PS5 `PPSA*` support and no native Vulkan backend.

## Relevant architecture

- D3D12.X commands are intercepted by zeroing put/limit pointers, so every command becomes a host call.
- The title executable runs natively; console objects are replaced with host objects.
- Shaders are DXBC containers carrying GFX10/RDNA native code (`XDAT`, `XBCH`, `FSSM`); `larp-shader` decodes GFX10, builds SSA IR, structurizes it and emits DXIL SM 6.6.
- Resource lifetime: `Arc` plus deferred retirement after submissions; descriptor slots held while in flight; streamed chunks become generation-tagged final ranges.
- The title’s `xmem` pager is replaced by a buddy allocator while preserving title-visible counters and locks.
- Mip streaming is replaced with generation-tagged handles and a retained-texture cache.
- No frame graph, no general replay; `passes.rs`/`passrec.rs` only record pass boundaries.

## Transferable mechanisms (clean-room only)

- Per-frame card budget with margin and four pool classes (cache / placeable / title-demand / required).
- WDDM-style residency priorities mapped to Vulkan priorities and separate pools.
- Custom 128 MiB / 64 MiB heaps, fullest-first packing, retired empty heaps.
- Alias pool: overlap resources only when the title shares physical pages; driven by undefined-layout barriers.
- Sparse buffers with explicit chunk users and queue-ordered tile updates.
- Generation-tagged streamed mips and a retained-texture cache with a hard MiB cap.
- Title pager replacement preserving title-visible counters.
- Cache key from translator sources, settings, wave mode and rules; content-addressed atomic writes.
- Lazy host pipeline creation on first draw.
- GPU clamp of indirect draw/mesh/dispatch arguments.
- Per-lane BDD divergence analysis, wave-wide reductions, loop-limit reporting.
- CPU reference models and bit-exact synthetic shader tests.
- Capture methodology: PNG frames, op traces, target dumps, ring recorder.

## Not usable

- GPL-3.0-or-later code in our GPL-2.0-only tree.
- GFX10 ISA decoder/IR/DXIL emitter (wrong ISA, wrong backend).
- Per-hash shader rule tables containing title-derived machine code.
- D3D12 root-signature/heap constants and WDDM APIs.
- No GFX8/Polaris fixes; DCC is explicitly ignored.

## Top commits

- `ecbd66e` — warm pipeline manifest, seeded catalog, cached root signatures, worker boosts.
- `dc8fb7b` — wave32/wave64 translation time reductions.
- `6308c71` — tiered WDDM residency priorities.
- `111bb0d` — zero-copy catalog parsing and shared graphics state.
- `101e63b`, `5cb4487` — Wave64 stall-guard retry and strict-half retention.
- `037e2b7` — unfilled indirect draw/mesh records run empty.
- `555f453` — saturate sparse buffer range arithmetic.
- `42f4bfc` — `LARP_KEPT_MIPS_MB` retained-texture cap.
- `118a52ab` (in lichii, same idea) — legacy Polaris driver pipeline workers capped.

## Licensing

Both repositories are **GPL-3.0-or-later**. They cannot be copied, adapted, linked or merged into our GPL-2.0-only tree. Facts and behavior may inform an independent implementation; code, comments, structures and tables may not.

## Risks

- Wrong platform: Xbox/D3D12/GFX10 vs PS5/AGC/Vulkan/GFX8.
- GPL incompatibility.
- No GFX8/Polaris validation.
- Feature mismatch: DXR, SM6.6 descriptor heaps, D3D12 tiled tiers, WDDM residency.
- Title-specific offsets/hashes.
- High churn and AI-assisted history; many claims are single-machine.
- No frame graph or deterministic replay.

## AnyKyty ideas

1. Portfolio memory manager: budget snapshot, margin, four classes, LRU retained textures, hard cap.
2. Sparse residency with explicit chunk users; map at submission start, unmap after idle.
3. Generation handles for streamed textures and ordered upload/copy/exchange.
4. Aliasing reconstruction from AGC barriers.
5. Cache identity discipline: BLAKE3 of translator sources/switches/limits/wave mode, atomic writes.
6. Divergence tooling: BDD guards, symbolic reductions, loop limits.
7. Indirect safety compute pass.
8. CPU-reference differential tests and golden vectors.
9. Capture: present PNG, op traces, target dumps, ring recorder.
10. GFX8 RT fallback: software BVH traversal, no `VK_KHR_ray_tracing`.

## Source references

- `crates/larp-gpu/src/{cardmem,residency,heaps,texheap,poolheap,sparse,mips,pager,streamed,texevents,finals,indirect}.rs`
- `crates/larp-gpu/src/pipeline/{blobs,created,host,make,manifest}.rs`, `shader_cache.rs`
- `crates/larp-shader/src/{gfx10,ir,structure,resource,fold,bvh}.rs`, `emit/{mod,lower,wave,by_hash}.rs`
- `crates/larp-shader/src/emit/by_hash/{code,rules}.rs` — do not use.
- `Cargo.toml`, `LICENSE` (GPLv3).

**Bottom line:** architecture case study only. No code reuse into GPL-2.0-only AnyKyty.
