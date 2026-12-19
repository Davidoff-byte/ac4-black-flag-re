# AC4 Black Flag combat survey (AC4BFSP.exe Steam 1.08, static only)
Tags: [V] verified in IDA or from the exe's reflection tables, [T] from existing notes, [U] unverified. AC4BFMP.exe not checked.

## 0. Combat is data-driven
- FightSettings (classinfo 0x2937268, 0x808 bytes, 334 properties). Runtime pointer FS = *(*(0x4DE6D48)+0x834) [V]: 8 code readers match the reflection offsets. Values come from forge data.
- FightDataItem (62 properties per NPC): FighterType, DecisionTree, FightRank, FightCourage, CanDodge, CanPerformGrab, InitialMorale... [V layout]. 45 classes dumped to bf-combat/data/class-dump.txt.

## 1. Damage / health
- CSrvHealth: life s16 at +0x5C, max at +0x5E [V]. NPC SetLife 0x19FB4C0 (negative = dead). Player SetLife 0x115ACC0. Player regen fields +0x68/+0x6C/+0x70.
- DamageEvent: AttackType +0x08, DamageLife +0x0C, AttackWeapon +0x10, flags +0x1C (IsRanged = 0x20) [V].
- Compute 0x173E7C0: damage from the event or lookup 0x199A160. NPC: life minus damage, or -1 plus killed flag. Player: 0x1482400/0x1482210 [V].
- Damage data: DamageData, WeaponStats, FS+0x3FC DamageMultiplierByTargetArchtype, HealthSettings/ArmorSettings, VolleyDamage [V layout]. 0x18B9EA0 is a message dispatcher, not a damage table [V] (corrects an older co-op note).

## 2. Melee
- FightManager: attack/decision delays +0x14..+0x30, kill-streak object +0x304. Next-attack delay 0x15D1080, next-decision delay 0x15D1150 [V].
- Simultaneous attacker limits: FS +0x498/+0x49C/+0x4A0 [V]. FightManagerDifficultyData MaxFightersEasiest/Hardest [V layout; instance not found]. FightPacingSetting holds per-move decision offsets.
- Counter windows: FS 0x5E4, 0x5F8 (read in 0x1815850), 0x644 (hold threshold in 0x1ADBFF0), 0x648, 0x64C. Combo lengths 0x7B7..0x7C9. EnableNPCCombos 0x7E1.
- KillStreak::IsActive 0x1529890. Double counter 0x18057F0 (FS 0x7D3/0x7D6/0x7D7) [V].
- Parry window not located: counter accept site still unproven (not ruled out).

## 3. AI
FightStrategyManager has decision-tree patterns per archetype: Agile, Paranoid, Brute, Swiss, Militian, Leader, AC3Militia, AC3RedCoat, Haytham, ElTiburon. FightStrategy has IsSimultaneousAttackStrategy. On PC CSrvAttackPacing has no properties [V].

## 4. Animation
~90 Fight*ActionMap classes map weapon, hit direction, foot, variation, style, WeaponDesc to an ActionAlias. FS HackFightStyle 0x7EA. Death: CSrvNPCDeath. Co-op zombie idle comes from raw life writes [T]; the compute kill path is the clean seam.

## 5. Weapons
WeaponComponent (WeaponStats +0x58, RangedWeaponProperties +0x50: DamageLifeClose/FarFocus, ammo). FS ranged pacing and hit percentages. All values in forge data.

## 6. Naval
ShipDamageEvent (hull/mast/crew overrides, DamageModifier), NavalDamageZone, ship archetypes, FortDamageModifiers [V layout].

## 7. Slow-mo
Counter 0x1859830 -> 0x184D460 (FS+0x638); final kill 0x1805CC0 (FS+0x4C0). Both go through 0x1260540 with accessor 0x17FCCB0. Kill cam: FS 0x7AB / 0x7CA [V static].

## 8. Build 1 (AC4Combat.asi, D:\AC4-COMBAT\game)
- Lethal: scale in compute 0x26EE204 / 0x199A160, 3x both ways, 2x extra ranged. No regen via player setter 0x269BC38 [regen path U].
- Aggression: attack delay x0.4, decision delay x0.5 (0x15D1080/0x15D1150); max attackers ini; NPC combos toggle.
- No chain kills: KillStreak::IsActive -> false (7-byte patch 0x1529890); double counters off in data.
- No slow-mo: 0x1260540 returns nothing; kill cam off via FS.
- Parry window: NOT built.

## 9. Plan
(1) setup done (2) ini knobs done, needs live check (3) parry gate: find counter accept (4) AI: FightStrategy, DifficultyData, per-archetype FightDataItem (5) ActionMap/FightAction move edits (6) decision trees, custom strategies, new damage model.
