# Track 09 — Capture/replay, differential testing, AGC modularity

- Research model: `opencode-go/hy4-flash`
- Date: 2026-12-07
- Status: complete
- Read-only research; no source changes.

## Verified tooling and licenses

| Tool/Project | HEAD | License | Reuse |
|---|---|---|---|
| GFXReconstruct | `428bb0ce8b0dba9cdf5d406fb4585c46682f2302` | MIT | Process-level Vulkan capture |
| RenderDoc | `4eccbe87176c44bad9b7eabdb1df26ce5b91f8d7` | MIT | Interactive frame debug |
| apitrace | `da7c925b05b28a4d7c9dcb76431be2eb4574030d` | MIT | GL/D3D only; no Vulkan |
| RGP | `115ba4d07cad09fcb655e009d1af8bdc7e916023` | no HEAD license | Reference; RDNA2+ only |
| RMV | `eb6dd11685c076248cf299c279e366c9be37e36a` | MIT | Process tool |
| RGA | `6699023a1881263d5d24d1240677cbe4c0166eab` | MIT | Process tool |
| OCAT | `a7652f6ecb313342a7be05b6ba8d030452aa0600` | no root license | Reference |
| SwiftShader | `391ec386e00f0918de2aff8841419bda24cdbf71` | Apache-2.0 | Process-only |
| lavapipe (Mesa) | `88822f81398dab99eae7e45c64f16fb99bbc354b` | MIT | Process-only ICD |
| SPIRV-Tools | `58239f33b7dc29c1ed9c4d1eba6a4713bde04160` | Apache-2.0 | External; linkage review |
| SPIRV-Cross | `41c2648c7d1d45b9c97922af2f6ad75e26802c29` | Apache-2.0 | External |
| SPIRV-VM | `3758fd3a1bf2ea960b9ef3888d20f0d60f2dc98b` | MIT | Linkable with notice |
| SPIRV-Interpreter | `293491d6215c4221c916a79deb4bbcd41d853a82` | MPL-2.0 | External only |

## Local capture/replay is the baseline

Our `aps5-frame-*` format already records:

- `capture.json`, `calls.bin` (`aps5-frame-calls 3`; v2/v1 still readable), `memory.bin` (`aps5-frame-memory 1`).
- Call kinds: RegisterShader, ResolveShaderAbi, ResolveGraphicsAbi/Stages, RegisterVideoOutput, SetTessellationFactorRing, Submit, Flip, ReserveEopFlip, Suspend, Memory, FrameStart, End, DisplayBuffer, UnregisterVideoOutput.
- `Submit` records guest PM4 address and dword count; bytes come from memory ranges/deltas.
- Memory kinds Range/Snapshot/Delta/Reference; zstd, 64 KiB zero-block elision, 4 MiB chunks.
- Replay controls: `--strict`, `--no-synthesize`, `--repeat`, `--cold-pipelines`, `--shaders`, `--submits`, `--trace-serials`, `--dump`, `--frames`, `--verify-reset`.

Extend it; do not replace it with GFXReconstruct.

## Recommended capture additions

- `SparseBind`: image/buffer, virtual pages, page size, binding cookie, backing id, offset, queue family, unbind.
- `DescriptorState`: set/layout hash, binding, descriptor words/hash, update-after-bind generation, BDA validation.
- `PipelineKey`: shader hashes, translation stamp, SPIR-V hash, specialization, static state.
- `ResourceState`: layout, color/depth/FMASK/CMASK/DCC/HTILE ownership and generations.
- `Wait`/`Release`: guest address, compare/value, queue serial.
- Self-describing manifest: schema version, commit, recompiler/host stamps, device profile, all `KYTY_*` settings, expected reference hashes.

## Tool roles

- Primary: `agc_frame_replay --strict --no-synthesize` on RX 580/RADV, fixed clocks/env, repeat passes, reset verification.
- Backend regression: GFXReconstruct capture at the Vulkan layer, process-level.
- Interactive: RenderDoc first-bad-pixel/descriptor/shader debug.
- Performance: RADV `MESA_VK_TRACE` where supported; **not RGP on RX 580**.
- Minimization: `frame_capture_minimize.py`.

## CPU-reference differential testing

No faithful RDNA CPU interpreter is available off the shelf.

- SPIRV-VM (MIT) can cover straight-line ALU; linkable with notice.
- SwiftShader/lavapipe execute translated SPIR-V with host subgroup semantics; process-only.
- SPIRV-Interpreter (MPL-2.0) external only.
- A correct oracle must model SGPR/VGPR/VCC/SCC, 64-bit EXEC, wave32/64, LDS, atomics, barriers and BVH independently.

Recommended matrix:

- ALU: CPU vs `tools/hw-oracle`/Vulkan runner; bit-exact finite, NaN by class.
- EXEC/divergence: CPU mask model vs divergent SPIR-V; per-lane bits.
- LDS: workgroup byte array vs Vulkan workgroup; final bytes and append/consume order.
- Atomics/barriers: final multiset/invariants; exact when ordered.
- BVH: synthetic walk interpreter vs `KYTY_RT_CHECK`/oracle/results.
- Loops: bounded interpreter + back-edge counters vs GPU output hash.
- Golden frames: PNG + XXH3 within same build/driver/clocks.

Seed handling: one named seed drives registers/masks/memory; first mismatch reports case, seed, lane, register/offset, expected/actual bits, guest PC. Count skips.

## AGC frontend / backend modularity

Current layering is already good:

```
libSceAgc → libSceAgcDriver/Execution → core/kyty guest_gpu
→ shader frontend (decode/CFG/translate) → IR → SPIR-V backend
→ Vulkan renderer → libSceVideoOut
```

Recommended incremental refactor:

1. Keep `libSceAgc` packet builders byte-observable; golden TSV tests.
2. Generalize `Spirv::Profile` to `TargetProfile` (wave size, subgroup, capabilities, float modes, LDS, RT mode, descriptor model).
3. Introduce a `ShaderBackend` with `Prepare`/`Translate`/`Compile`, returning IR + opaque artifact; SPIR-V first, DXIL later.
4. Wrap renderer in `Device`/`Queue`/`Image`/`Buffer`/`Pipeline`/`DescriptorSet`/`CommandEncoder`/`Fence`/`Sampler`; Vk backend forwards to current types.
5. Preserve seams: AGC packet goldens, PM4 decode dump/fuzzer, SPIR-V goldens, `.req` shader replay, frame replay, GFXR/RenderDoc.
6. Use `KYTY_*` runtime flags for A/B; `ANYPS5_*` CMake options for compile-time backends.
7. Add capture-friendly allocation flags (e.g., deterministic sparse/alias mode).

Do not copy GPL-3 D3D12 backends; they are reference only.

## Effort

| Workstream | Estimate |
|---|---|
| Capture format extensions | 2–4 weeks |
| Replay hardening | 2–3 weeks |
| CPU RDNA interpreter core | 6–10 weeks |
| SPIRV-VM integration + seeded harness | 3–5 weeks |
| LDS/atomics/BVH/loop oracle | 4–8 weeks |
| Shader backend interface | 3–5 weeks |
| Renderer abstraction | 8–16 weeks |
| D3D12 backend (only if required) | 12–24 weeks |
| CI golden infrastructure | 2–4 weeks |

Minimum viable: 2–3 months. Full second backend: 6–12 months.

## Licensing flags

- GPL-3/MPL/Apache tools: keep external or obtain legal review.
- The local tree already links SPIRV-Tools (Apache-2.0) into `kyty_gpu`; confirm compatibility with GPL-2.0-only.
- Captures contain game data; keep private; CI uses synthetic fixtures only.

**Bottom line:** extend our capture format, use GFXR/RenderDoc as external gates, build an independent RDNA oracle, and refactor the shader backend before any renderer backend.
