# Track 10 — Licensing and availability audit

- Research model: `opencode-go/hy4-flash`
- Date: 2026-12-07
- Status: complete
- Read-only research; no source changes.

## Our tree

`/home/reng/arch-work/AnyKyty-Public` is **GPL-2.0-only**:

- `LICENSE` is GPLv2 text with no project-level “or later” election.
- `NOTICE`, `PROVENANCE.md`, `THIRD_PARTY_NOTICES.md`, `README.md` all say version 2.
- `core/kyty/common/archiveReader.*`, `core/kyty/common/pkg/kraken/*`, `libpkgstream` carry `SPDX-License-Identifier: GPL-2.0-only`.
- Some Kyty files are GPL-2.0-or-later; `alignment.h` is CC0-1.0; original InoriRus Kyty is MIT.
- Because GPL-2.0-only files are present, the combined work **cannot be relicensed to GPL-3**.

## Verified repository licenses

| Repository | License | HEAD/status |
|---|---|---|
| `larpcity/larp` | GPL-3.0-or-later | `ecbd66e` |
| `iceboerg00/larp-amd` | GPL-3.0-or-later | `52b2746` |
| `rorodev6/victory` | GPL-3.0-or-later | `8604369` |
| `ToLIManl/VIctory-Hydra` | GPL-3.0-or-later | `60d36c7` |
| `pixl27/ProjectReCity` | GPL-3.0-or-later | `80f8c3c` |
| `zortos293/Lichii` | mixed GPL-3.0-or-later + per-file SPDX | `7e2908e` |
| `simnJS/AnyPS5` | GPL-2.0-only | `bde2a6a` |
| `Marvisak/VIctory` | unverifiable (HTTP 451) | DMCA |
| `ProjectLeonida/Leonida` | unverifiable (404) | — |
| `ProjectLeonidaL/leonida` | unverifiable (404) | — |
| `Kajcsi/G6Recomp` | unverifiable (404) | — |

Additional verified GPL-2.0-only leads:

- `JamesCicada/GTAVI-Recomp` — GPL-2.0-only.
- `boykopovar/AnyPS5` — GPL-2.0-only.
- `gamingwithhomie/larp` — GPL-3.0-or-later, same HEAD as larpcity/larp.
- `zsy-miao/G6Recomp` — GPL-3.0-or-later, unverified reupload.
- `ubiquitarianism/leonida` — HTTP 451.
- `ivall/xcl` — HTTP 451.

## GPL compatibility rules

FSF FAQ:

> GPLv2-only and GPLv3 are not compatible; combining them violates GPLv2 §6. GPLv2-or-later is compatible with GPLv3 because GPLv3 is one of the permitted options.

Applied to our GPL-2.0-only tree:

| Operation | GPL-3 code |
|---|---|
| Copy source / ship modified tree | **Cannot** |
| Static/dynamic linking / in-process plugin | **Cannot** |
| Separate process / CLI/IPC tool | **Allowed**, with conditions |
| Learn facts/formats/ABI and independently implement | **Allowed** in principle, clean-room |
| Reuse a GPL-2.0-or-later file already in our tree | Allowed under GPLv2 |
| Reuse isolated MIT/CC0/BSD code | Allowed via the upstream permissive license and attribution |
| Upgrade our tree to GPL-3 | **Cannot** without all copyright holders’ permission |

Clean-room means no copied code, comments, identifier choices, constants/tables or transliterated versions. Facts, layouts, measured behavior and public specs are not protected expression.

## Reuse boundary

| Source | Allowed into our tree |
|---|---|
| `simnJS/AnyPS5` | Copy/link, GPL-2.0-only, preserve notices |
| `boykopovar/AnyPS5` | Copy/link, GPL-2.0-only |
| `GTAVI-Recomp` | Copy/link, GPL-2.0-only |
| larp / larp-amd | None; reference only |
| victory / Hydra | None; reference only |
| ReCity | None; reference only; no game-derived data |
| Lichii | None; reference only; per-file licenses, GPLv3 whole |
| Marvisak/VIctory | None; no verifiable license; DMCA |
| Leonida / G6Recomp | None; unavailable/unverified |
| Mesa / VMA | MIT components can be used; Mesa runtime is an external dependency |
| GFXReconstruct / RenderDoc | MIT tools; prefer process-level |
| SwiftShader / lavapipe | Process-only ICDs |
| SPIRV-Tools/Cross | Apache-2.0; external/legal review |
| SPIRV-VM | MIT; linkable with notice |
| SPIRV-Interpreter | MPL-2.0; external only |

## Additional risks

- AGPL: none of the audited repos are AGPL; `Affero` hits are GPLv3 §13 text.
- Non-commercial: PercyStar custom license; no reuse.
- No-license: `rpf9-explorer`, prosper; no reuse.
- GPL-2.0-only files inside GPL-3 forks (XCL ports) are a compatibility problem for those forks; do not treat them as GPL-3 grants.
- `bcpack-tables.bin` in Hydra is explicitly outside its license; no reuse.
- Game assets/code: no copy, no decrypted packages, no shader dumps, no textures, no tables, no keys. Licenses of emulators grant no rights to the game.
- DMCA overlay: the VIctory/Leonida fork networks were taken down; do not use mirrors or leaked data.
- SPIRV-Tools (Apache-2.0) is already linked into `kyty_gpu`; this needs legal review independent of the modernization.

**Bottom line:** code reuse is limited to the GPL-2 AnyPS5 family (simnJS, boykopovar, GTAVI-Recomp). Everything else is reference-only or process-level tooling.
