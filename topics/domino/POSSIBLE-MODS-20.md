# 20 possible mods grounded in the 2026-12-19 extraction results

Tags: **LIVE** = mechanism proven in-game; **PACK** = pack built/static-verified, live test
pending; **DATA** = extracted data ready, runtime path needs building/validation; **BIG** = larger
or paused effort. Dates: 2026-12-19.

## Domino logic mods (patchpack + proven injection)

1. **Configurable Mission Objectives** *(PACK)* — change objective/quota counters, e.g. hostage counter 5 → 1 (`HostageCounterMod`, `SQ04_M40_Domino_Big_Counter_Hostages`).
2. **Instant / Fast Stele Rewards** *(PACK)* — stele reward delay 2.5 s → 0.1 s (`SteleRewardFadeMod`, `MYS_MayanSteles_Rewards_Fade_Armor`).
3. **Treasure Chest Timer Mod** *(PACK)* — chest timer 30 s → 2 s (`ChestTimerMod`, `GEN_Collectible_TreasureChest_01A_001`; overrides 1 of 133 host copies).
4. **Domino Logic Randomizer** *(DATA/PACK)* — seeded random rewrites of thresholds, timers and counts across chosen scripts using `tools/patchpack` + 3,354 readable graphs.
5. **Witness / Fight Damage Event Tweaks** *(DATA)* — edit the 112 `WitnessEvent` and 6 `FightDamageEvent` handlers for stealth/combat tuning; semantics mostly inferred.
6. **Bossfight Subscript Tweaks** *(DATA)* — edit `PRO_Vane_Bossfight_Subscript` constants/flow (phases, damage, timers); static ready, needs live reach test.
7. **Teleport / Waypoint Rule Mods** *(LIVE mechanism)* — fixed-target teleport/hold proven at `(2400, 1600, 0)` (baseline 7,380 m movement -> pinned 0.000 m deviation) or waypoint tours built on the same carrier.
8. **“Animus Trials” Custom Challenge Scripts** *(BIG)* — author new Domino graphs using observed operators (109 classes used of 425 catalogued) for timed collectible races, puzzle gauntlets or arena rules; requires wiring a new script into a mission/world.

## Mechanics & data-table mods (extracted values ready)

9. **Jackdaw Ship Tuning (Hull / Physics / Sails)** *(DATA)* — hull L1–L5 6000/12000/20000/32000/50000, `ShipPhysicSettings` (113 fields, mass 1,200,000), sails 62 km/h & 3 s accel.
10. **Naval Ammo & Cannon Overhaul** *(DATA)* — 71 `NavalAmmoSettingsRef` records + gameplay defaults: RoundShot damage 40–115, reload 3 s, speed 210, gravity 14.
11. **Ship AI / Fleet Difficulty** *(DATA)* — 7 extracted ship-AI tables (`ship_ai_settings` 12, detection 13, close-range 5, merchant/tank/chaser/rank) for passive traders, hunter packs or aggressive armadas.
12. **Combat Feel & Fight Settings Mod** *(DATA)* — `fight_settings` 311 fields (OneOnOneGunDamage 15, NearQuadrantDistance 2.25, apple health time, thresholds).
13. **Inventory & Shop Economy Mod** *(DATA)* — `inventory_item_settings` 1,334 rows (e.g. price 50) and item records: free upgrades, rebalanced prices, altered weapon stats.

## Content, maps & assets

14. **Custom Own-Map Island (AI_Integration slot)** *(partly LIVE)* — own-map shell loaded live in sandbox (world `0x608B0FF8`, map screen “OwnMap Probe”, 0.27 m spawn accuracy); build a real custom island with the map editor on that slot (see [`../ac3-multiplayer-maps/`](../ac3-multiplayer-maps/)).
15. **AC3 Map Port — Charlestown / Fort Mathieu / MSettlement / Martinique / Plantation** *(BIG, paused)* — all 5 decoded with **14,998 placed Entities** + transforms (3,722 / 2,486 / 3,209 / 2,818 / 2,763) and closed resource deps; needs the paused Plan B converter core slice or own-map rebuild (~5–8 days est).
16. **Outfit / Character Swap Pack** *(DATA)* — exported composed models (Edward 52,248 tris / 215 bones; BlackBeard 53,306 tris / 236 bones; Jackdaw 327,835 tris), 215-bone skeletons, materials, cloth and animations.
17. **HD Model / Texture Reskin Pack** *(DATA)* — 75 exported model assets / 146 files (meshes, LOD ladders, 10+ DDS/PNG textures, 5 newly decoded types incl. material templates with 279 DXBC blobs).
18. **UI / HUD Theme Overhaul** *(DATA)* — extracted UI corpus: 16,722 PNG refs, 682 ActionScript `.as` files, SWF/UI flash (e.g. `menuMaster` 483 KB).

## Audio & big multiplayer stretch

19. **Custom Audio / Sound Pack** *(DATA)* — 10 Wwise `.pck` packs / **115,080 entries** (1,743 `.bnk` + 113,337 `.wem`) inventoried with 8 byte-exact samples; needs a Wwise encode/injection path (raw extraction only so far).
20. **“Black Flag Royale” / Multi-Crew Co-op Heist** *(BIG)* — AC4Coop netcode + extracted **4,853 MP classes** (Replicator, 46 spawn classes, 20 replication/sync classes), ship AI tables and own/AC3 maps for multi-ship battles or multi-crew Jackdaw raids.
