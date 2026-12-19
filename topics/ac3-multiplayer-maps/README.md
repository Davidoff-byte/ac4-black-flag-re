# AC3 multiplayer maps inside AC4: v26 `multi/` archives decoded, map-editor v26 read, own-map slot

2026-12-19. Target build: `AC4BFSP.exe` 1.08 (`bc11ad79…5150`, 45,056,040 B), `AC4BFMP.exe`
(`1aa1e505…c70a`, 30,269,344 B). Static analysis read-only; live runs in hardlink sandboxes
(`D:\AC3MU-sandbox`, retained), retail 15/15 hashes identical. Tags: **[V]** verified binary/data
or re-run verifier; **[live]** sandboxed game; **[U]** inferred/unverified.

Working project: `D:\Default Project\projects\ac3-map-unlock`. Evidence reports are in
[`evidence/`](evidence/).

## 1. The five AC3MP maps live in AC4's `multi/` folder (forge v26) [V]

| Archive | Size (B) | Entries | Records | Decompressed body (B) |
|---|---|---|---|---|
| `multi/DataPC_AC3MP_Charlestown_dlc.forge` | 512,917,504 | 1,077 | 13,862 | 670,709,274 |
| `multi/DataPC_AC3MP_FortMathieu_dlc.forge` | 431,849,472 | 1,080 | 10,174 | 594,313,683 |
| `multi/DataPC_AC3MP_MSettlement.forge` | 489,947,136 | 1,070 | 14,320 | 677,231,491 |
| `multi/DataPC_AC3MP_Martinique.forge` | 280,100,864 | 1,073 | 15,814 | 438,731,824 |
| `multi/DataPC_AC3MP_Plantation_dlc.forge` | 290,488,320 | 1,086 | 12,080 | 402,588,443 |

- 22 `multi/` archives are forge **v26** (SP top-level forges are v27). `evidence/T-011.md`:
  full payload sweep — 27,107 real entries parsed OK, 0 errors, 265,378 records,
  14,552,879,231 decompressed body bytes; v26 layout = FILEDATA header `0x1BC`, 9-byte body
  header, 32-bit ids, 6-byte refs, 10-byte table records (`{u32 id,u32 size,u16 meta}` + trailing
  blob), 16-byte `<QII>` index, 0xBC info (trailing u32 @+0xB8), entry region `size+0x1B8`.
- Each AC3MP map holds 1 World, 1 FakeEntities block, ~1,056–1,070 GridCellDataBlocks; Charlestown,
  FortMathieu and Plantation also carry 1 ContentPackage + 4 shared MissionRoots; MSettlement and
  Martinique have 0 MissionRoots and 0 ContentPackage (corrected in `U-002`). AC4's own v26 MP maps
  (`ACGA_*` + `ACGAMP_Tutorial_Map`) are in the same folder.

## 2. Placement decode — 14,998 Entities with affine matrices [V]

`evidence/U-001.md`: all 5 archives decoded end-to-end, totals reconcile exactly with T-011:
5,378 entries / 66,250 records / 2,783,574,715 body bytes; **377 live GridCell cells**
(68/71/79/82/77); 5,317 grid blocks (377 named `Cell####` + 4,940 residual flagged
`in_world_grid=false`); 23,719 grid refs (423 unresolved hex); **14,998 Entity records** each with
an affine GlobalMatrix plus 618 EntityGroup/ProbeLightArea; World 85 grid cells per map;
FakeEntities 4+4 lists/map; ContentPackage on 3 maps. Per-map Entity totals: Charlestown 3,722;
FortMathieu 2,486; MSettlement 3,209; Martinique 2,818; Plantation 2,763. Gaps: World tail
2,819–3,038 B not field-decoded; some transform/axis semantics unverified.

## 3. Mission / spawn logic [V]

`evidence/U-002.md`: the 20 `MissionRoot` (`0xE6545731`) entries are **not** 5 maps × 4 —
Charlestown 4, FortMathieu 4, Plantation 4, **MSettlement 0, Martinique 0**, plus 4 in
`multi/DataPC.forge` and 4 in `multi/DataPC_ACGA_KINGSTON_dlc.forge`. All decoded (1,529 records,
1,806,499 body bytes): MissionRoot 20/20 full, MissionGroup 100/100, Mission 555 partial,
MPMessage 450 / MPTip 229 / MPObjective 171 / FX 4 partial; 2,778 UIStrings → 242 distinct
OasisLineIDs (0/242 resolved in the extracted English subtitles).

They are shared AC4 MP boilerplate copied into every archive: `AC3MP_Mission_Root` (empty),
`ACGA_MP` (14 groups / 66 missions incl. `Wolfpack_Martinique`, `Wolfpack_Pirate_Lair`,
`Wolfpack_Pirate_HQ`, `Wolfpack_Missionary`, `Wolfpack_Prison`, `Wolfpack_Fisher_Village`,
`Wolfpack_Expeditionnary_Camp`, `Wolfpack_Havana`, `Wolfpack_Plantation`, `Wolfpack_FortMathieu`,
`Wolfpack_Kingston`, `Wolfpack_Charlestown`), `ACFE_Multi_Test` (1 group → 5 missions), `AC2FE`
(5 tutorial groups, 40 missions, 30 MPMessages, 46 MPTips, 1 FX). Mission bodies contain 0 refs to
World/GridCell/FakeEntities/ContentPackage/DominoScriptDefinition class CRCs → **runtime
population is placement-driven**; MissionRoot adds only MP game-mode/tutorial/UI logic.

## 4. Resource closure, map editor and v26 read patch [V]

- `evidence/U-003.md`: candidate closure across the 5 maps (lower-bound scan; 64 KiB body filter +
  class exclusions): 29,923 distinct ids / 188,894 occurrences → internal 29,316 / 180,196;
  multi-shared 598 / 8,615; v27 9 / 83; unresolved 0. External deps per map: `multi/DataPC.forge`
  73–78 ids, `multi/DataPC_CoreFX.forge` 39–45, top-level v27 `DataPC.forge` 1–3,
  `Plantation` archive 1–2, `ACGA_Havana` 1 in 3 maps; no missing archives. 15 raw-byte witnesses.
- Map editor audit: `ac4map` was v27-only (`FORGE_VERSION=27`) and rejected v26 maps with
  `unsupported forge version 26`; the user's later gate removal still failed until the layout
  patch. `evidence/U-006.md`: **ac4map v26 READ support** implemented (uncommitted in the local
  repo): v26 header fields at +0x18/+0x1C/+0x20, 16-byte `<QII>` index, 0xBC info (trailing u32
  @+0xB8), entry span +0x1B8; new `v26.rs` payload reader (FILEDATA + 2 containers, 9-byte body
  header, 32-bit ids, normalised to `bf_assets::Resource`); `entity::parse_transform` v26 direct
  matrix at offset 0; `verify.rs` v26 walk; writer/build-mod/sibling-check guards.
  - Oracle 30/30 PASS: `verify` P0.1–P0.5 rc 0 on all 5 maps (0 checksum mismatches across
    22,597/20,246/22,781/15,515/14,415 blocks); `entries` 1,077/1,080/1,070/1,073/1,086; `entities
    --all --stats` totals 3,722/2,486/3,209/2,818/2,763; `export` positions match U-001 (max diff
    0.0005); `view` placed 3,572/2,354/3,021/2,565/2,590; v26 writes refused cleanly rc 2
    ("v26 read-only: writing not supported"). v27 controls unchanged; 46 unit tests pass.
- `evidence/U-007.md` (v26→v27 converter feasibility): matrix of all 78 v26 classes in the 5 maps;
  container-only prototype on Martinique passes container oracles (`verify` P0.1–P0.5, `entries`
  1,073) but **payload layer FAILS** (1,072/1,072 entries `layout error … truncated resource`;
  0 Entity) — records must be re-serialized (66,250 records / 2.78 GB): v26 10-byte table records,
  9-byte prologue, 32-bit ids, 6-byte refs vs v27 14-byte table, 13-byte prologue, 64-bit ids,
  10-byte refs; v26 payloads match AC4MP class-info with 4-byte enums (mp4 probe 61/78 vs SP 12/78;
  50/67 SP-shared classes have different AC4SP schemas, 10 MP-only, 1 in neither). Verdict:
  CONDITIONAL GO for a 5–8 day core vertical slice; NO-GO for full all-class converter upfront
  (rough 27.0 days).

## 5. Own-map slot (`AI_Integration` 0x608B0FF8) and live results [live]

- `evidence/U-008.md`: custom maps are injected with `ac4map build-mod <DataPC_Cozumel.forge>
  <edits.json with "own"> <name> <out root>` → `<out>/Mods/<name>/DataPC_<name>.forge` (v27),
  deployed to `<game>/Mods/<name>/` (ModPackages); the only free SP world slot is `AI_Integration`
  0x608B0FF8; base Cozumel only; registered entries: world, cells, fakes, 701 carried companions,
  FastTravelEntry/addon, settings 0x800 map-screen override (13 tables/21 world infos) +
  MapWorldInfo + 20 tiles, localization/DLCAddon, ContentPackage. Built shell artifact:
  738,689,024 B, sha256 `1ddf0ac27a09825bd02a82868af46a382efff6cc51094a3e06f3bd8a98f46231`,
  1,043 entries, 24,249 blocks; `ac4map verify` rc 0, 1,954 entities, start `0x2D20B3F001`
  (68,−28,13.5), title "OwnMap Probe"; `verify_ownmap.py` 44/44 PASS, `check_slot_forge.py` 12/12 PASS.
  Slot invariants for a converted AC3MP payload (Shape 1 own-map shell + converted payload re-keyed
  to shell ids; Shape 2 full slot-keyed forge) and non-viable routes are documented there.
- `evidence/U-004.md`: **static BLOCKED** before any launch — AC4SP reads only v27 SP forges; its
  exe lacks `multi\`/`_dlc` forge path strings and SP bootstrap `DataPC.forge` 0x800 has 0 hits for
  the 5 AC3MP world ids; the MP exe alone has `multi\` support (22/22 multi archives are v26).
- `evidence/U-009.md`: **Stage 0 live run** of the own-map shell in hardlink sandbox: travel
  `goref 2D20B3F001` → `[Travel] our world 00000000608B0FF8 (was 0000000373CA8CEE)`; pilot pos
  `(68.00, −28.00, 13.23)` = 0.27 m from start; Back → map screen in 8 s titled `OwnMap Probe`
  (screenshots); alive 235 s, no crashes, clean exit; run 2 resumed in own-map world. Frozen oracle
  strict verdict FAIL only on E2's `Mods\MapCreatorMap overrides file` log clause — source
  `ModPackages.cpp:695` emits that only when overriding an existing world file, never for an
  own-map shell with new ids; oracle v2 approved prospectively (U-D-006). Functional own-map slot
  pipeline is de-risked; a real AC3MP map is still not loaded in SP (Plan B paused by user, U-D-007).
- `evidence/U-005.md`: independent verification — **U-M1 = PARTIAL / BLOCKED (not PASS)**:
  C1 population PASS, C2 mission/spawn PASS, C3 closure + editor/load path PASS (stale U-003
  verifier caveat; current editor handling verified by U-006), C4 in-game proof of a real AC3MP
  map BLOCKED. Known discrepancies listed there (D1 U-004 write-guard log manifest mismatch, D2
  stale U-003 verifier after U-006, D3 corrected PROJECT.md map inventory, D4 U-002 vs U-007 enum
  width conflict, D5 sandbox overlay missing `known_builds.txt`, D6 stale closure sizes in U-003 prose).

## Resume path

If Plan B is resumed: U-007 recommends a 5–8 day core vertical slice (classes `GridCellDataBlock`,
`World`, `FakeEntities`, `Entity`, `EntityGroup`, `Material`, `TextureSet`, `LODSelector`,
`MeshShape`, `Skeleton`, `Animation`, `ContentPackage` + drop/replace) merged into the U-008
own-map shell (Shape 1) with a frozen 2-run E0–E6 oracle; alternate path is rebuilding a v27 map
from U-001 placements with SP-native assets. AC3MP maps contain 0 Domino scripts (T-020).
