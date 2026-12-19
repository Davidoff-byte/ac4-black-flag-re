# AC4 Black Flag unused-animation survey (step 1, static only)

2026-12-13. AC4BFSP.exe Steam 1.08. Tags: [V] verified (IDA on private IDB copy D:\AC4-RE\ida-anims\, or a full data scan), [T] from existing notes, [U] unverified. Game installs read only; game not launched. Tools and outputs: D:\AC4-RE\anims\ (out2\resources.tsv, actions.tsv, blocks.tsv, candidates.tsv, out_mp\mp_entries.tsv).

## 1. Where the animation data lives
- SP forges (25, v27) [V]: 132,336 unique Animation clips (class 0x0FA3067F) across 1.25M resources. Every clip carries its name in its header (e.g. xx_h_run_hipm_footl).
  - 98,690 are cinematic stream chunks; 33,646 are gameplay, crowd, prop or whole-cinematic clips.
  - Biggest: CaribbeanSea 32.7k, Havana 18.2k, Nassau 16.3k, DataPC 16.3k, Hideout 11.6k, Kingston 11.5k, extra_chr 7.1k.
- Graph [V]: ActionKit -> ActionBlock -> Action {Alias u32 +0x08} -> ActionItem {Animations[]}. Overrides via AnimSet, CharacterActionSet, ActionKitPatch. Props use AnimComponent directly. Player kit: Human_ActionKit (Game Fix).
- Counts [V]: 1,120 SP ActionBlocks (1,079 decode; 41 hit parser gaps), 14,709 Actions, 14,664 aliases, 19,180 clip refs. Human_ActionKit holds ~156 blocks / ~7,000 aliases (lower bound).
- MP forges (multi\, 22, v26 = AC3-style) [V]: entries listed, bodies not parsed yet. 336 ActionBlocks, 21 KillAnimTree, 18 GraphRuleBook, ~67 character EntityBuilders.
- Tooling: BF-RW bf_assets decodes all retail clips [T]; action_block parser [V]; bf_game renders Edward in Bevy [V]; AnvilToolkit does GLB export/import and forge repack [T]; ACExplorer here is ACU-only [V].

## 2. How animations are chosen at runtime [V]
- Moves request aliases (Fight*ActionMap -> ActionAlias = Action.Alias).
- ActionComponent (classinfo 0x2786A08): +0x0C ActionKit, +0x18 CharacterActionSet, debug bools at +0x38 (ShowQuickAnimInfo etc.).
- Play by alias: 0x6625D0 PlayAlias(this, alias, flags, blend, 0xFFFF, 3) -> 0x65DCB0: CharacterActionSet remap 0x501060, ActionKit::FindAction 0x489970 (fallback 0x48EEC0), play 0x658CA0.
- ActivityPlayAnimation::Start 0x161C990 (mission scripts) plays any Action on the player (0x70E810) or an NPC via 0x5200C0 + 0x6625D0. This is the hook seam.
- Also: AnimateActionOperatorData, ActivityNavalPlayAnimation, CustomActionClip/Pack, DynamicActionBlockLoaderOperatorData.

## 3. Candidate unused animations
No orphan data [V]: every clip and every ActionBlock is referenced. "Unused" = reachable but never requested; proving it needs a runtime alias log. Leads (all [U]):
- AC3 horse + mounted combat: AC3_ActionBlock_Horse 124 aliases, HumanHorseBlock 10, horse pistol 62, horse bow 189. High confidence never played.
- Bow: HumanGround_RangedWeapons_Bow 360, Bow_beam 73, ACGA_QuickShot_Bow 35 (AC4-era, possibly a cut AC4 bow). Medium.
- Tomahawk / Connor kills: HumanGround_Assassination2 187 (double-musket, run and air tomahawk kills), Connor musket pickups. Medium.
- AC3 animals: deer (incl. Deer_Assassination), wolf, hare kits. Low.
- Aveline machete fighting: ~930 clips (basic, combo, counter, stunkill). DLC, rarely seen. Low.
- Ghost mode: skipping-rope set (walk, double jump, cross, swing) plus Ghost_mode01/02. Unexplained. Medium.
- Test clips: right_hand_test_1..3, hand_test_3, AC3_horse_wait_debug. High.
- E3 build: ~76 ACGA_NCarolina_E3_*, whale breach idle, Jackdaw E3. Probably live. Low.
- Haytham / Adewale NPC/cinematic sets usable as player moves (Nexus mods already swap some).
- MP-only: per-persona taunts and menu idles, humiliations, finish-on-ground kills, KillAnimTrees, legacy AC2MP/ACFE assassinations, AC3MP co-op endings. SP never loads them; need v26->v27 conversion. High.
- Web: no public datamine of AC4 cut animations found.

## 4. Ways to preview or trigger
- (a) Offline viewer: small Bevy app on BF-RW, pick any clip by name and render on Edward. 1-2 days. Safest, browses all 132k clips. Alt: AnvilToolkit -> Blender per clip.
- (b) In-game hook (cleanest): hard-linked copy D:\AC4-ANIMS\game + AC4Anims.asi. Logger detours 0x65DCB0 recording (entity, alias); hotkey calls 0x6625D0 on player or targeted NPC, cycling candidates. ~1 day + one live run. Unknowns: flag meanings, weapon/state gating, thread safety.
- (c) Swap: runtime rewrite of an Action's clips or a CharacterActionSet pair, or AnvilToolkit data repack. Route for feeding the combat mod (extra finishers).

## 5. Recommended next step
Build (b): logger + play-by-alias hotkeys in one ASI. One ~20 min play session (land, combat, ship, boarding) gives the aliases actually used; diff against the ~7,000 human aliases = first evidence-based "never played" list. Hotkeys cycle bow, tomahawk, horse pistol, ghost skiprope, Connor kills. In parallel: MP v26 parser and offline viewer.
