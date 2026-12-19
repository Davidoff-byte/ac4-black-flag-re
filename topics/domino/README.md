# Domino visual scripting: format, complete catalog, and a proven in-game patch path

2026-12-19. Target build: `AC4BFSP.exe` 1.08 (45,056,040 B, sha256 `bc11ad79…5150`), `AC4BFMP.exe`
(30,269,344 B, sha256 `1aa1e505…c70a`). Static analysis was read-only; live results come from
hardlink sandboxes on D:, retail install untouched (15/15 hashes identical). Tags: **[V]** verified
in the binary/data or by a re-run verifier; **[live]** observed in a running sandboxed game;
**[U]** inferred/unverified.

Working project (tools, raw extracted artefacts, work logs): `D:\Default Project\projects\ac4-extraction`.
This folder is the public copy; evidence reports are in [`evidence/`](evidence/) and small data
tables in [`tables/`](tables/).

## 1. What Domino is

- AC4's visual-script / mission-world logic layer. Every script is a `DominoScriptDefinition`
  record, class `0xe802b9da` [V]. Records hold an object tree of operators, ports, arguments,
  variables, conditions, constant data and references to world resources/scripts.
- The prior-art dump `D:\AC4-DOMINO\out\scripts` has **3,920 records = 3,145 unique resource
  ids** [V]. Our lossless codec now decodes **3,920 / 3,920** and re-encodes every one
  byte-identically, 0 failures [V] (`evidence/T-018.md`, `evidence/T-007.md`, `evidence/T-012.md`).
- **Catalog completeness:** a fresh sweep of all 62 forges in the install (40 v27 + 22 v26
  `multi/`; 124,537 entries, 2,135,448 records, 0 errors) found 10,040 `DominoScriptDefinition`
  instances = **4,626 (archive, rid) pairs / 3,145 unique rids across 27 archives** [V]
  (`evidence/T-020.md`). Reconciliation vs the prior-art catalog: 3,920 matched, 0 catalog-only,
  706 forge-only pairs — all in the two `_DataPC_Havana_*` backup archives, byte-identical bodies,
  same 353 rids -> **no new rid exists anywhere in the 62 archives**. 35 archives are zero-hit,
  including **all 22 `multi/` v26 archives** (the AC3MP maps contain 0 Domino scripts). The only
  other Domino-related class is `DominoTargetTracker` (`0xb0544be6`, 265 records).

## 2. Record format facts [V]

- **Dynamic-property header:** ends with a **u16 type word + u32** (not `u8 type + 5 bytes`);
  `type = tw & 0x3F`, `elem = (tw >> 7) & 0x3F`. `0x9d` is `0x1d` SmallArray with the element
  bit 7 set. Proven from IDA `sub_52CC10` (reads `*(_WORD*)(a2+14) & 0x3F`), `sub_4DF780`
  (`type=(word>>16)&0x3F`, `elem=(word>>23)&0x3F`), and the 31-entry type-name table at exe VA
  `0x27f2818`.
- **Serialization order:** a class's order list can continue after the class-info pointer with
  zero gaps; `order()` needs a forward-skip-zero fallback (`NavalBoardingParams` ci `0x28FECD8`:
  61 ptrs + 3 zero words + 2 ptrs = 63).
- **Event class-infos with non-crc ids:** `WitnessEvent` class id `0x40e3eabd` (class-info
  `0x029d7790`, 112 file occurrences) and `FightDamageEvent` `0x13f3be59` (class-info
  `0x02a23c20`, 6 files) are real SP class-infos whose `+0x14` id is **not** `crc32(name)`. A
  structural class-info scan found 73 extra entries (6,416 total; 6 Event-family classes plus the
  `FightDamageResponse` chain). The same ids exist in `AC4BFMP.exe` (`WitnessEvent@0x17d9968`,
  `FightDamageEvent@0x17d9f68`).
- **`0x3341a2a4` is not a class:** 0 hits in SP/MP/`Hashes.hl`; it was a misparse of the
  `AnimTrackLinearFloat` curve float pair (`0x41a2a46a`, `0x41a53e33`) in
  `PRO_Vane_Bossfight_Subscript`.
- **`AnimTrackLinearFloat` (`0xcfd66aad`) custom stream:** `u32 num_keys; (num_keys-1) u16 frames
  @ 1/120 s; num_keys f32 values`. IDA: ctor `0x6cc3a0` -> vtable `0x1e634b8`; sampler `sub_6D3480`;
  setter/getter `0x6D1C40`/`0x6D1CE0`. Both observed sizes round-trip (44 B n=7; 20 B n=3).
- **Class catalog:** 425 classes (334 Domino-family + referenced): 147 `DominoOperatorData`,
  122 `DominoOperator`, 11 `DominoScriptObject`, 8 `DominoCondition`, 2 `DominoComponent`,
  2 `DominoDataInterface`, 133 referenced classes; **1,812 descriptors** with raw bytes/records
  are in [`tables/operator_catalog.tsv`](tables/operator_catalog.tsv). All semantic notes are
  currently **inferred-unverified** [U].

## 3. Inventory, bindings and readable graphs [V]

- `evidence/T-020.md` + [`tables/bindings_summary.json`](tables/bindings_summary.json),
  [`tables/completeness_summary.json`](tables/completeness_summary.json),
  [`tables/archive_coverage.tsv`](tables/archive_coverage.tsv),
  [`tables/operator_usage.tsv`](tables/operator_usage.tsv).
- Binding map covers 3,920/3,920 scripts (3,354 unique bodies): **64,777 operators (109 classes)**,
  55,577 variables, 27,994 var-defs, 380,871 ports, 984 classes used (775 with exe class-info),
  **43,578 external-ref edges / 73,144 occurrences to 22,744 targets**, 1,454 script→script
  caller/callee edges (top callee `SUB_Cinematic_Setup`, 267 callers). Host entries equal
  prior-art `dom_usage2.tsv` 3,920/3,920.
- Readable graphs/listings were materialised for all 3,354 unique bodies (3,354 `.graph.json` +
  3,354 `.listing.txt`, ~700 MB) with a 3,920-row `script_index.tsv` (24 columns) and a query
  helper (`evidence/T-021.md`). 14 selected scripts have curated decoded artefacts
  (`record.json` + `graph.json` + `listing.txt`); examples: `Domino_Stele_LightPuzzle`,
  `Domino_Stele_AccomplishmentProximity`, `GEN_Collectible_TreasureChest_01A_001`,
  `SQ04_M40_Domino_Big_Counter_Hostages`, `SQ04_M40_Domino_Fight_001`, `SQ04_M40_Prisoner_000_Domino`,
  `DLC_CN_M04_SC030_SlaveWalk_Manager_DOM`, `PRO_Vane_Bossfight_Subscript`, `SUB_GetDistance`,
  `SUB_SetVariableSafe`, `SUB_Delirium_IslandBlender`.
- Caveats: external ref ids are raw resource/engine ids (only script-rid targets resolved);
  209/984 classes used have no exe class-info; 73 extra class-infos rely on the structural
  signature (6 Event-family live-IDA validated, other 67 metadata read-only); the
  `AnimTrackLinearFloat` reader/writer function was not identified by name.

## 4. In-game injection: proven path [live]

The clean formal PASS is `evidence/T-024.md` (frozen oracle v3, E0–E6 all PASS, 2 sandbox runs).
The earlier `T-022` and `T-023` runs are kept as evidence of the same substance with
oracle/harness defects (E1 `chars≥2`, fps-dependent metre threshold, null witness exit code);
`T-019` documents a failed first attempt and its menu-crash lessons.

- **Packaging:** a v27 ModPackages forge at `<game>\Mods\<Name>\DataPC_<Name>.forge` overriding a
  file id. Sandbox overlay needs CommunityPatches ModPackages, `plugins\AC4Coop.asi` + `.ini`,
  **`plugins\known_builds.txt`** (without it the ASI is inert), the 104,960 B `dinput8.dll`, sea
  save, and `DebugTools.ini PrintFileLoaderMessages=True` for `[DebugTools] Loading file:` log
  lines. Never modify the retail install; use a hardlink clone on D:.
- **Proven carrier:** prior-art `DomProbe1f` (`D:\AC4-DOMINO\build\Mods\DomProbe1f`) — a component
  + assembled script with a **single Generator=1 owner parameter** (retail `var#c00`) and the
  trailing `AIActionOperator` disconnected. Two Generator=1 owner params and a connected trailing
  `AIActionOperator` crashed the menu player; that disconnect made mods menu-safe.
- **T-024 1-byte probe patch:** `SetEntityPositionOperator.PositionOperation 2 -> 0` at script
  offset 1662 (`0x02 -> 0x00`), baseline forge sha `4f2fe207…edad`, patched `43a839ff…cbe6`
  (2,785,280 B each, 4-byte diff incl. checksum). Live: baseline moved
  `path_0_30 = 7,468.27 m`, `path_30_60 = 2,910.14 m` (~74.3 fps); patched was stationary at
  `(0.73, -0.68, 0.00)`, path 0.00/0.00 m, origin box true, separation **6,259.06 m**.
- **Positive witnesses:** CP log `[DebugTools] Loading file: 0x00000002C0A3FCE0` and
  `0x0000003FAC4E0501` in both runs; live `DominoComponent` witness file with
  `witness_exit_code=0` each run (baseline scriptdef `0x2be0f540` exec `0x2d333970`; patched
  `0x2b64f52c` exec `0x3a6fe9f0`; inst_state 1, enabled `0101`, `p1f getpos`/`p1f move` hits).
  The ModPackages `Mods\... overrides ...` log line did not appear and is not a reliable
  witness.
- **T-027 custom rule:** fixed-target teleport/hold to `(2400, 1600, 0)` m via
  `PositionOperation 2->0`, `DominoVariableDefinition` initial Vec4 `(0,0,0,0)->(2400,1600,0,0)`
  (BaseType 13, Access 3), and removal of the `GetPos.Sight`→variable link. Baseline
  `7,380.34 / 2,909.22 m`; custom pinned at `(2400.00, 1600.00, 0.00)` for all 22/22 samples
  (max deviation 0.000 m), separation 8,432.92 m (pos_30) / 7,302.21 m (pos_60). Formal
  E0–E6 all PASS, stability 120.23/120.30 s, graceful exit, retail 15/15 unchanged.
- **T-025 patch-pack builder** (`tools/patchpack` in the working project): `domino_patchpack.py`
  CLI/lib with `override` and `carrier` modes, patch ops `set_field`, `set_port_constant`
  (`constant_data`/`initial_value`/`dyn`), `set_path`; lossless decode→edit→encode with exact
  byte diffs, T-020 copy-group mapping/warnings, manifest + 47-check static verifier. It
  reproduces the T-024 forges **byte-identically**. Demo: `Domino_Stele_AccomplishmentProximity`
  `0xacecc3736`, Float `30.0 -> 45.0` at var-def `0xacecc3759` (1 of 16 copy groups overridden).
  Static caveat: override baselines use `Datafile.serialize()`, so stored container bytes can
  differ from retail while decoded records are identical; `check` needs the retail exe +
  `Hashes.hl` (+ T-020 inventory for override packs).
- **T-026 real-script packs** (built and static-verified, **live tests still pending**):
  `HostageCounterMod` (`SQ04_M40_Domino_Big_Counter_Hostages` var-def `0x8aef3b479` 5→1),
  `SteleRewardFadeMod` (`MYS_MayanSteles_Rewards_Fade_Armor` DelayInSeconds 2.5→0.1),
  `ChestTimerMod` (`GEN_Collectible_TreasureChest_01A_001` ActionEntityTimer Duration 30→2;
  overrides 1 of 133 host copies). Frozen E0–E5 oracles are in the project; runtime override of
  non-probe host DataBlocks is unverified.

## 5. Limits

- Logic only, existing operators only: no new native operators, no engine C++ access, no
  physics/render/animation-graph changes. The 425-class semantics are inferred-unverified for
  authoring; editing observed graphs is far safer than inventing new ones.
- Injection mechanism is proven on the DomProbe1f carrier; real mission/stele/collectible scripts
  are static-verified with pre-written oracles only. A script must actually execute in the loaded
  world, and the right archive copy must be overridden; malformed graphs can crash (always test in
  a sandbox).
- The Domino catalog covers all 62 v27/v26 install forges; `multi/` AC3MP archives have 0 Domino
  scripts, so there is no Domino-based script mod for those maps without adding new v27 content.

## Evidence map

| File | Subject |
|---|---|
| [`evidence/T-007.md`](evidence/T-007.md) | first Domino decode (3,920 catalog, 2,936 round-trip) |
| [`evidence/T-012.md`](evidence/T-012.md) | u16 type-word fix, 3,801/3,920 |
| [`evidence/T-018.md`](evidence/T-018.md) | full 3,920/3,920 codec; event class-infos; AnimTrackLinearFloat |
| [`evidence/T-020.md`](evidence/T-020.md) | 62-forge completeness sweep + binding/reference map |
| [`evidence/T-021.md`](evidence/T-021.md) | 3,354 readable graphs/listings, 425-class catalog, search index |
| [`evidence/T-019.md`](evidence/T-019.md) | first injection attempt (FAIL) and menu-crash lessons |
| [`evidence/T-022.md`](evidence/T-022.md), [`T-023.md`](evidence/T-023.md) | carrier proof + oracle/harness defect records |
| [`evidence/T-024.md`](evidence/T-024.md) | **formal PASS** E0–E6: 1-byte patch changes world behavior |
| [`evidence/T-025.md`](evidence/T-025.md) | reusable patch-pack builder, T-024 byte-identical reproduction |
| [`evidence/T-026.md`](evidence/T-026.md) | 3 real-script logic packs + frozen oracles (live pending) |
| [`evidence/T-027.md`](evidence/T-027.md) | **formal PASS** custom fixed-target teleport rule |
| [`POSSIBLE-MODS-20.md`](POSSIBLE-MODS-20.md) | 20 mod ideas grounded in the extracted data |

Data tables in [`tables/`](tables/): `domino_classes.tsv` (425 classes), `scripts_catalog.tsv`
(3,920 records), `operator_catalog.tsv` (425 classes / 1,812 descriptors), `completeness_summary.json`,
`archive_coverage.tsv`, `bindings_summary.json`, `operator_usage.tsv`, `semantics_summary.json`.
Larger tables (`script_index.tsv` 8 MB, `domino_inventory.tsv` 6.6 MB, `ref_edges.tsv` 6 MB) and
all tools stay in the working project.
