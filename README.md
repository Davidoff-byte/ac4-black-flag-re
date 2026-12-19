# Assassin's Creed IV Black Flag: reverse-engineering knowledge base

What we learned taking apart **Assassin's Creed IV Black Flag** (PC, Steam, `AC4BFSP.exe` 1.08,
45,056,040 bytes, image base `0x400000`) and its AnvilNext ("Scimitar") engine, written down for the
modders who come next.

It came out of building a co-op mod, a map creator that makes new islands, a Freedom Cry weapon
port, healing, a rope-dart swing, outfit, combat and graphics mods. This repository holds **the
knowledge only**: no mod code, no game files.

## Start here

| If you want | Read |
|---|---|
| a guided tour, chapter by chapter | [`guide/`](guide/README.md): setup, method, engine model, forge format, plugins, combat, weapons/DLC, animation, spawning, maps, outfits, graphics, co-op, testing, releasing, plus an [address book](guide/address-book.md) |
| how to avoid false conclusions | [`method/RULES-RE.md`](method/RULES-RE.md) and [`method/LESSONS.md`](method/LESSONS.md) |
| one engine subsystem at a glance | [`engine/subsystems/`](engine/subsystems/README.md): 22 short maps (actions/anim, UI, missions, AI, naval, render, world, crowd, physics, network …) |
| the deep subsystem study | [`engine/subsystem-re/`](engine/subsystem-re/README.md): synthesis, engine facts, claims table, per-subsystem journals |
| spawning, entity lifecycle, movement stack, ships, MP replication | [`engine/sdk-re/`](engine/sdk-re/) |
| the forge archive, world and map formats | [`formats/forge-and-maps/FORMATS.md`](formats/forge-and-maps/FORMATS.md) and the map evidence beside it |
| a specific question (ship health, faction hostility, objectives, perception, HUD markers …) | [`evidence/`](evidence/): 200+ dated findings, each with method and verdict |
| healing, rope dart, weapons, combat, graphics, blunderbuss, Community Patches | [`topics/`](topics/) |
| Domino visual scripting: format, complete catalog, readable graphs, **proven in-game patch path** | [`topics/domino/README.md`](topics/domino/README.md) |
| AC3 multiplayer maps inside AC4 (`multi/` v26), decoded placement, map-editor v26 read, own-map slot | [`topics/ac3-multiplayer-maps/README.md`](topics/ac3-multiplayer-maps/README.md) |
| Extraction suite: assets, models, mechanics, systems, audio (SP + MP), milestones M1 | [`topics/extraction-suite/README.md`](topics/extraction-suite/README.md) |
| everything, listed | [`INDEX.md`](INDEX.md) |

## Data tables

| File | What |
|---|---|
| [`evidence/class-info-map.tsv`](evidence/class-info-map.tsv) | **5,627 reflected classes**: vtable, class-info address, class id, name, object size |
| [`evidence/sig_map_v3.json`](evidence/sig_map_v3.json) | byte signatures for key functions |
| [`engine/subsystem-re/CLAIMS.tsv`](engine/subsystem-re/CLAIMS.tsv) | every claim of the subsystem study, with status |
| [`engine/subsystem-re/LENGTHS.tsv`](engine/subsystem-re/LENGTHS.tsv) | object sizes |
| [`topics/combat/class-dump.txt`](topics/combat/class-dump.txt) | 45 combat classes with every reflected property (FightSettings has 334) |
| [`topics/graphics/shaders.json`](topics/graphics/shaders.json) | the 942 shaders embedded in the exe: address, type, constant buffers (metadata only) |
| [`topics/domino/tables/operator_catalog.tsv`](topics/domino/tables/operator_catalog.tsv) | 425 Domino scripting classes with 1,812 descriptors (raw bytes, records, observed usage) |
| [`topics/domino/tables/scripts_catalog.tsv`](topics/domino/tables/scripts_catalog.tsv) | 3,920 Domino `DominoScriptDefinition` records (3,145 unique resource ids), decode/round-trip status |
| [`topics/domino/tables/completeness_summary.json`](topics/domino/tables/completeness_summary.json) | 62-forge Domino completeness sweep and reconciliation |

## How to read a claim

Notes tag facts by how they were established: **[V]** / `VERIFIED-BINARY` read in the binary or
game data, **[live]** / `VERIFIED-LIVE` seen in a running game, **[U]** / `UNVERIFIED` a lead.
Negative claims carry **METHOD / COVERED / NAMES**; without them they are unproven. Notes are dated
and some were later corrected: when two notes disagree, the newer one, and the machine-generated
table over prose, usually wins. Addresses are for the single-player exe unless a note says MP.

Many notes mention local paths (`D:\AC4-...`), test copies and session names from the project they
came from. They are kept as written so the evidence stays intact.

## What is deliberately not here

- **Game files** of any kind: forges, executables, textures, sounds, UI movies.
- **Decompiled game code.** Long decompiler listings inside notes were replaced by a line naming
  the functions (93 listings); open those addresses in your own disassembler. Short snippets that a
  note's argument quotes are kept.
- IDA/Ghidra databases, the bulk decompiler tree, shader disassembly, raw memory dumps and logs.
- Symbol dumps from console builds (the PS3 and Xbox 360 material notes refer to). Names cited from
  them in prose are kept.
- Mod source code. Co-op lives at [Davidoff-byte/AC4Coop](https://github.com/Davidoff-byte/AC4Coop).

`tools/knowledge_export.py` is the script that built this repository from the working notes; it
lists the filters.

## Credits

Kamzik123 (AC4BF Community Patches, AnvilToolkit), rdev-rna (BF-RW forge reader), the AC4Tweaker
authors and the AnvilNext modding community, whose format knowledge these notes build on.

Assassin's Creed is a trademark of Ubisoft. This is an unofficial fan project, not affiliated with or
endorsed by Ubisoft. Use it to mod a copy of the game you own, offline.

## Licence

The notes and tables are licensed **CC BY 4.0** ([LICENSE](LICENSE)): reuse them freely, credit
this repository.
