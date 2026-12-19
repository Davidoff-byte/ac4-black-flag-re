# AC4 extraction suite: assets, models, mechanics, logic, systems, audio, SP & MP maps (2026-12-19)

2026-12-19. Target build: `AC4BFSP.exe` 1.08 (`bc11ad79…5150`, 45,056,040 B), `AC4BFMP.exe`
(`1aa1e505…c70a`, 30,269,344 B). All static analysis read-only; extracted outputs stay on D: under
the working project `D:\Default Project\projects\ac4-extraction` (large binaries under git-ignored
`extracted/` / `work/`; only reports are public here). Tags: **[V]** verified binary/data/re-run
check; **[U]** unverified/inferred.

This folder collects the cross-domain extraction reports. Domino logic and AC3 multiplayer maps
have their own topic folders: [`../domino/`](../domino/README.md) and
[`../ac3-multiplayer-maps/`](../ac3-multiplayer-maps/README.md).

## Milestone M1 (definition in `M1-D1..D5.md`, `M1-MANIFEST.json`)

M1 PASS, 5/5 domains, 0 FAIL; independently verified by T-009 (`T-009.md`) with
`tools/m1/independent_checks.py` (94/94) and a live IDA FU-1 check on the canonical
`D:\AC4-RE\ida\AC4BFSP.exe.i64` (session `50b5ad69`, `idb_close(save=false)`, metadata sha256
`bc11ad79…5150` = target exe). A later independent U-005 verification in the AC3-map project
re-confirmed the extraction artifacts (`evidence` reports here retain the original results).

## D1 Assets [V] — `evidence/T-003.md`, `T-004.md`, `T-011.md`, `T-014.md`

- **Forge catalog:** 62 forges (25 top-level + 2 `_` backups + 35 subdir) = 124,537 catalog
  entries (40 v27 + 22 v26 `multi/`); 108 type hashes, 105 resolved (12 builtin + 93 `Hashes.hl`),
  3 unresolved hex; sizes/offsets per entry; `verify_catalog.py` 29 checks PASS + crosscheck
  124,537 entries. (v26 details are in the AC3-map topic's T-011 report.)
- **Asset samples:** 28 raw samples across 15 classes (localization, ui_flash, texture, audio,
  data_table, mesh, animation, skeleton, entity, material, collision, mission, world, grid_cell,
  terrain) source==extracted SHA-256; 37 decoded artifacts valid; class coverage accounts for all
  108 types (19 extracted, 89 skipped with reasons).
- **Skipped types + audio (T-014):** all 89 skipped types accounted (19 extracted, 60 raw-only,
  3 blocked-with-reason, 7 out-of-scope; 17/17 required major types covered; 64 samples byte
  verified). Wwise audio: `sounddata\PC_DX11` = **10 `.pck` / 3,054,932,535 B**, inventory
  **115,080 entries = 1,743 `.bnk` (147,510,629 B) + 113,337 `.wem` (2,787,364,319 B)**, 0 invalid
  (AKPK header + mixed 20/24-byte entry-table sections + payloads). Conversion to WAV/OGG is
  unavailable locally (ffmpeg rejects codec tag 0xFFFF Wwise Vorbis; vgmstream absent) — raw
  `.wem`/`.bnk` exported and 8 byte-exact samples verified.

## D2 Models [V] — `evidence/T-005.md`, `T-015.md`

- **75 assets / 146 files** total (T-005 38/68 + T-015 37/78), 12+ types: mesh, texture (DDS+PNG),
  skeleton, material, texture_set, lod_selector, animation, anim_set, entity, entity_builder,
  entity_group_builder, composed_model — plus 5 newly decoded types: `streamable_animation_block`
  (17 embedded clips), `cloth`, `mesh_shape`, `material_template` (279 DXBC blobs indexed),
  `texture_map_spec`. Composed: Edward 14/16 parts 52,248 tris / 215 bones; Jackdaw 171/218 parts
  327,835 tris; `CHR_U_BlackBeard` 10 parts 53,306 tris / 236 bones. Lower-LOD ladders: Head
  LOD0–4 2,675→150 verts / 4,234→172 faces; Sailor A 3,776→384 v / 3,571→220 f; Hands 6,502→1,762 v.
- Verifiers: `verify_models.py` 74 checks PASS (negative 4/4), `verify_models_ext.py` 88 checks
  PASS (negative 5/5); deterministic manifest re-run. Blocked without new decoders: TextureFile,
  FacialCustomActionUnit, TerrainChunkMesh, ClutterMeshData; v26 root Cloth/TextureSet/LODSelector
  (BF-RW `Forge::open` rejects v26). Texture format scan over 25 v27 forges found pf0,1,2,3,4,5,7,8,11,14
  only (no BC6H/BC7 entries).

## D3 Mechanics [V] — `evidence/T-006.md`, `T-010.md`, `T-016.md`

- **29 tables / 1,663 records, 0 decoder errors** under `extracted/mechanics/` JSON + 29 CSVs +
  schema/hash-resolution: naval combat/ammo/ships/sails/cameras (10 tables, 235 rows: RoundShot
  L1–L5 damage 40/50/65/90/115, 71 `NavalAmmoSettingsRef`, `NavalGameplaySettings_ACGA`,
  `ShipPhysicSettings` 113 fields mass 1,200,000, `SailSettings` 62 km/h, 4 banks/50 cannon
  positions, 15 build-table rows), `ship_health_data` 28 (Jackdaw hull L1–L5
  6000/12000/20000/32000/50000), `inventory_item_settings` 1,334, `fight_settings` 1 record/311
  fields (OneOnOneGunDamage 15 etc.), `damage_level_threshold_template` 2, `mortar_shot_preset` 4,
  `impact_data` 7, 7 ship-AI tables (`ship_ai_settings` 12, detection 13, close-range 5,
  merchant/tank/chaser/rank), harpoon/shark/perception/group_manipulation/naval_convoy/underwater.
- Verification: 41 + 91 checks PASS with per-table raw-byte witnesses; `spotcheck.py` 29 raw-byte
  checks + 3 doc lines PASS; T-016 negative tamper detected. Class/nested-class hashes resolved
  15/15 + 41/41 via `Hashes.hl`; record ids left `unresolved-hex`. Gaps: FightDataItem/
  WeaponStats/DamageData not located; 4 blocked classes (NavalBoardingSettings, HealthSettings,
  EconomicSystemSettings, PlayerProgressionManager); units/enums unverified.

## D5 Systems [V] — `evidence/T-017.md` (MP), `T-008.md`, `T-013.md`

- **SP** (`extracted/systems/`): 27 subsystems, 206 key classes, 22 key functions, 26 key
  services, 28 engine frame tasks; `classes.csv` **8,939 rows** (5,627 class-info-map + 1,166
  vtable-only + 2,146 record-only; 8,137 resolved / 802 unresolved-hex; every resolved row
  `crc32(name)==id`); `services.csv` **324 rows** (13 service-type, 17 class-id-oracle, 69
  singleton, 225 property; 302 resolved / 22 hex); `verify_systems.py` 43/43 PASS; fresh canonical
  IDB export `ida_export/` (names 34,443 / functions 1,073 / comments 111,043 / types 427) and
  live IDA checks 0 mismatches (`T-013.md`, FU-2). Two documented CRC32 name collisions flagged.
- **MP (`AC4BFMP.exe`)** (`T-017.md`): `mp_classes.csv` **4,853 rows** (4,211 vtable + 642
  record-only over 3,898 crc-validated class-info records), `mp_services.csv` **13,244 rows**
  (52 service-class, 86 manager-class, 11,119 property ids of which 11,106 resolved via `Hashes.hl`,
  13 unresolved-hex; 1,987 property-element-class ids), fresh MP export names 32,451 / functions
  645 / comments 86,810 / types 415; MP vs SP 2,041 shared class ids (0 name mismatches), 1,857
  MP-only, 4,302 SP-only; highlights `Multiplayer*` 69, session events, network classes, spawn
  46, replication/sync 20, `Replicator::Replicator` `0x00B426BA`. `mp_verify.py` 31 checks PASS
  (+ tamper 32/32); live IDA session `mp017` confirmed IDB input sha `1AA1E505…C70A`; SP unaffected.
- Caveats: MP subsystem column heuristic; manager rows name-pattern only; no MP singleton scan;
  642 MP class-info records lack linked vtable; live checks verified input hash, witnesses and
  addresses, not every prior-art address (see T-013).

## Environment / tooling notes [V] — `evidence/T-001.md`, `T-002.md`

- Installed game: `D:\SteamLibrary\steamapps\common\Assassin's Creed IV Black Flag` (Steam appid
  242050, buildid 11650134), plus a secondary `D:\Games\Assassins's Creed 4 - Black Flag` repack
  (different `AC4BFSP.exe` sha `54ca73af…`). Canonical IDBs: `D:\AC4-RE\ida\AC4BFSP.exe.i64`
  (sha `dcb6df3a…9464`, input hash `bc11ad79…5150`) and `AC4BFMP.exe.i64` (`e64a01fb…1f1b`).
- Toolchain verdicts: BF-RW `forge_probe.py` works for v27 (DataPC 265 entries, TitleScreen 2);
  AnvilToolkit 1.3.6 supports AC4; ACExplorer upstream is ACU-only (failed 20/27 AC4 forges);
  BF-RW `bf_assets` decoders are the model reference; `D:\AC4-RE\ac4tweaker\hashes\Hashes.hl`
  = 820,037 crc32→name records; prior-art outputs on D: (`D:\AC4-RE`, `D:\AC4-*`, `D:\AC4-DOMINO`,
  `BF-RW`) were reused rather than re-extracted. `D:\ac4ida` was cleaned up externally later in
  the day (T-018 witness W3 migrated to durable `reports/M1-D4.md:73`).

## Evidence map in this folder

`M1-D1..D5.md`, `M1-MANIFEST.json`, `T-001.md`, `T-002.md`, `T-003.md`, `T-004.md`, `T-005.md`,
`T-006.md`, `T-008.md`, `T-009.md`, `T-010.md`, `T-013.md`, `T-014.md`, `T-015.md`, `T-016.md`,
`T-017.md`. Domino reports are under [`../domino/evidence/`](../domino/evidence/); v26/AC3MP map
reports under [`../ac3-multiplayer-maps/evidence/`](../ac3-multiplayer-maps/evidence/).
