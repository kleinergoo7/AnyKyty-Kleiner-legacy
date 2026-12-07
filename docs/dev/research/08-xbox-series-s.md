# Track 08 — Xbox Series S as an architectural reference

- Research model: `opencode-go/hy4-flash`
- Date: 2026-12-07
- Status: complete
- Read-only public-source research; no code or assets.

## Verified public facts

- Xbox Series S: 10 GB GDDR6, 128-bit; **8 GB @ 224 GB/s + 2 GB @ 56 GB/s**; 4 TF, 20 CU RDNA2.
- Series X two-tier model: 10 GB GPU-optimal @ 560 GB/s + 6 GB standard @ 336 GB/s; only the GPU sees the bandwidth difference.
- Titles receive about 8 GB on Series S; OS/shell use the rest.
- Velocity Architecture: NVMe + hardware decompression + DirectStorage + Sampler Feedback Streaming (SFS).
- SFS: 64 KB tiles; a MinMip/residency map says what is resident, a feedback map says what is desired; the app evicts/loads and updates the map; LOD sampling is clamped.
- DirectStorage: prioritized/cancellable queues, fence notification, GPU decompression with 64 KiB tiles.
- Public graphics scalability examples: DRS/TSR/FSR, 30/40/60/120 targets, texture/shadow/GI/reflection cuts, RT feature removal, budget-gated features (Mega Geometry ≥12 GB).

## Transferable principles

- Explicit bandwidth tiers; classify by latency/bandwidth sensitivity, not by allocation failure.
- Pin critical GPU data to the fastest tier; put CPU/audio/executables/scripts in the slower tier.
- Feedback-driven texture residency: desired LOD per tile vs resident set; last-reference timestamps; hysteresis.
- Four-way resource classification: critical / scaled-optional / reused / streaming.
- Storage as a selective third tier; whitelist eligibility; accept bounded latency.
- Budget-gated graphics feature tiers, not just capability gates.
- Budget queries and reserve for the desktop/compositor/driver.
- Intra-frame aliasing/reuse for scratch and render targets.

## Not transferable

- Xbox LOD Tile Residency/Request Map hardware formats.
- BCPack and the hardware decompressor.
- Exact 8/2 GB split or 224/56 GB/s numbers.
- Xbox OS reservation behavior.
- Specific Series S resolutions/feature cuts from one title.
- DirectStorage/D3D12 residency APIs as-is.

## Mapping to Vulkan / AnyKyty

- Fast tier → device-local VRAM; slow tier → GTT/host-visible; third tier → storage-backed.
- SFS proxy: per-tile desired LOD from distance/visibility; clamp sampled LOD to resident; LRU/hysteresis.
- Residency: `VkSparseImageMemoryBind`/`VkSparseBufferMemoryBindInfo` on supported devices; maintain fences around rebinds.
- Budget: `VK_EXT_memory_budget`; priority: `VK_EXT_memory_priority`; pageable: `VK_EXT_pageable_device_local_memory` where available.
- Aliasing: suballocate from `VkDeviceMemory`, `VK_IMAGE_CREATE_ALIAS_BIT`, explicit barriers, `UNDEFINED` on reuse, respect `bufferImageGranularity`.
- No `Evict` equivalent; prefer destruction/recycling.

## Design implications

1. Make tiering explicit and policy-driven, not a binary VRAM/GTT fallback.
2. Adopt critical / scaled-optional / reused / streaming classes.
3. Implement an SFS-equivalent feedback proxy at the emulator layer.
4. Gate heavy translated features on measured headroom.
5. Count pinned imports and reclaim latency, not only allocation bytes; add a reclaim-delay budget.
6. Keep capacity, residency and budget as three independent limits.
7. Prefer destruction/pool recycling; do not rely on kernel overflow.

## Risks

- RX 580 8 GB/256 GB/s is roughly Series S capacity but far below PS5 16 GB/448 GB/s.
- Desktop compositor vs console exclusivity; `heapBudget` may not see DWM/browser usage the same way.
- Silent demotion via pageable memory degrades frame time without allocation failure.
- Sparse binding is not automatically ordered against other queues; unbound reads can return poison without `residencyNonResidentStrict`.
- Aliasing requires explicit dependencies and layout transitions.
- Evicting GPU-written images can undo game writes.
- Storage-backed tiers share bandwidth with PCIe/storage; not equivalent to Xbox’s NVMe path.
- Heuristic misclassification can evict data needed in a burst; whitelist eligibility.

## Validation ideas

1. Budget sweep with compositor load (3584/4096/4608/6144 MiB) on RX 580.
2. Policy A/B: strict LRU vs last-reference+hysteresis vs whitelist-only.
3. SFS-proxy validation: clamp vs unclamped vs fully resident.
4. Extension matrix across RADV/AMDVLK/NVIDIA/Intel.
5. GTT/VRAM migration stress with PCIe traffic and frame time.
6. Focus/display transitions and resolution/HDR changes.
7. Host-RAM endurance with pinned imports.
8. Fault injection: OOM, budget shrink, delayed reclaim.
9. Feature-gate calibration from measured headroom.
10. Sparse-capacity guard: fail early with a clear diagnostic.

**Bottom line:** policy blueprint, not implementable technology. It supports the three-tier, priority-class, feedback-residency design.
