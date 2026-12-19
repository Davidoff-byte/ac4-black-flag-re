# AC4 Community Patches review for the co-op mod (2026-12-13)

Source: https://github.com/Kamzik123/AC4BFCommunityPatches, commit 083a777 (2026-12-13). Read only, nothing in the co-op repo changed.
Co-op side checked: `~/AC4Coop-wt/dead-guards/v2` (all 65 `hooks::` install sites) plus the coordinator's list (0x016FAACD, 0x013EE7A0, 0x013F8850, 0x005FAC00, 0x01C0DD10/50/90).

## License and attribution
- No LICENSE file in the repo, so by default all rights stay with the author. The only grant is Kamzik's permission to krys. Ask Kamzik for a written line (or a LICENSE in the repo) that covers redistribution inside AC4Coop, since the co-op ASI ships publicly.
- Readme: "AI assisted, based on Kamzik123's handmade AC4Tweaker code"; PhysX, RayTracing and Domino are mostly AI-written.
- Attribution to keep: add to the co-op CREDITS.md "Kamzik123: AC4 Community Patches / AC4Tweaker (SDK types, function addresses, hook research), used with permission", and a header comment in any file that copies code or addresses from it. Submodules imgui (MIT) and zlib (zlib license) only matter if we copy them.
- Same exe build (AC4BFSP.exe, no ASLR, absolute IDA addresses). Its core refuses to load on other builds.

## Conflicts (act on these)
1. **0x016FAACD, the co-op tick: hard conflict.** The Cheats module jumps from the same 6 bytes (`8B 8E 08 01 00 00`, Human::Update, `Cheats.cpp:37/928`). Modules load by default when their DLL is present (`Modules.cpp:309`, default True). Whichever installs second sees the wrong bytes and refuses: either the co-op tick never runs, or Cheats fails. Fix options: tell players to set `Cheats = False` in CommunityPatches.ini; or detect the E9 at 0x16FAACD and chain (follow the jump, then resume); or move the co-op tick elsewhere.
2. **0x004065A0, window style: soft conflict.** WindowMode byte-patches `81 C6 00 00 CA 00` (`WindowMode.cpp:75`); co-op boot JmpDetours the same 6 bytes for windowed/borderless. One side refuses. It's harmless (both do the same job), but the co-op should skip its WindowStyle detour when `CommunityPatches\modules\WindowMode.dll` is present.
3. No overlap within 0x30 bytes of any other co-op site, including 0x013EE7A0, 0x013F8850, 0x01C0DD10/50/90, 0x005FAC00 (community only *calls* 0x5FAC00 via EntityBuilder.cpp). Nearest others: DebugTools/Performance patch window-creation code at 0x40661D/0x4067C0 (not overlapping); ModPackages swaps vtable slot 0x272D230, co-op swaps 0x272D500 (different slots).
4. Loader: community uses a `dinput8.dll` proxy, co-op uses `version.dll`. They can both load. Both set crash handling (CrashHandler uses SetUnhandledExceptionFilter; check co-op crash_ctx still gets called).
5. Behaviour risks: FrameRate removes the 60 FPS cap (anything in the co-op that counts frames instead of time would drift). Cheats GameSpeed (0xA047EA) changes the clock tick rate. Performance turns on multithreaded rendering. All should be disabled or tested in co-op sessions.

## Most valuable pieces, by open co-op work

### Character skins (highest value)
- `Cheats.cpp:245 SwapPlayerEntityBuilder(id)`: a full outfit swap through the game's own action. `LoadingThread::LoadFile(id)` the EntityBuilder → `ObjectBlockAllocator::CreateObject(CRC32("ActionSetPlayerEntityBuilder"), ...)` (0xA201A0 on ObjectManager 0x4DD9824) → fill EntityBuilderHandle/WorldHandle → `HandleBuilderActionSet` 0x011C2BE0. Must run on a game thread (they use Human::Update).
- `Cheats.cpp:104` has 35 outfit EntityBuilder IDs (Default 11821907168, Altair, Ezio, Connor, Templar Armor, ...). These are the keys to send on the wire for the partner's outfit.
- ModPackages: PlayerProgressionManager 0x4DEEDDC, outfit mapping array at +0x16C, outfit page 38314853229, plus an `OutfitDLCAddon` class for adding custom outfits. Use these to map an outfit ID to its builder.
- Co-op use: host sends the outfit builder ID. The guest rebuilds the puppet with that builder (same path as puppet rebuilds), or runs the action on its own player when the guest changes outfits.

### Partner's sword visual
- `InventoryContainer.h`: `InventorySlot { BoneHandle m_AttachBone; Reference m_ItemRef; Handle m_Item; }` + `m_Slots/m_Spaces/m_Used`. This is the engine's own record of which item hangs off which bone, so the clone code in gear.h no longer has to guess bones from Hierarchy.
- HumanData handles: `m_LeftHandObject`, `m_RightHandObject`, `m_SwordSheathObject`, `m_LeftHandWeaponState` (None/Sheathed/Grabbed/Unsheathed). The co-op Human.h already has these. Kamzik's SDK confirms they're right, and they give draw/sheath state without reading Hierarchy.
- BoneHandle API (all new to co-op): GetTransform 0x4A1C90 (already used), GetBoneID 0x49DB10, SetLocalPositionWithComponent 0x4A2CB0, SetLocalRotationWithComponent 0x4A2D50, SetGlobalPositionWithComponent 0x4A2B70, SetGlobalRotation 0x4BB2B0, GetFather 0x4AEBC0. SkeletonComponent: GetBoneByID 0x4234A0, GetBonePosition/Rotation, ResolveBoneHierarchy 0x43ACE0 (the pose refresh gear.h calls).
- Visual (`VisualComponent.h`): m_Object (mesh Reference), m_InstanceData, Flags with m_Hidden / m_IsProxy / m_CanBeShadowcaster. FirstPerson.cpp hides meshes by setting the IsProxy bit (1<<4). That's a safer hide/show than the entity flag bit 7 we use now.
- Entity: Duplicate 0x52A980, SetIsHidden 0x50EA80, SetGlobalMatrixInternal 0x528200 (matrix, updatePhysics), GetFatherEntity 0x639E00, GetHighestParentEntity 0x51D580.

### Use-after-free on weapon meshes / prop-cache crashes
- No ready-made crash fix for our crashes in the repo. What helps is the HandleManager API (0x4DD5FA0): CreateHandle 0xA0BDE0, CreateReference 0xA0BE50, FindContainer 0xA0BBF0, DestroyHandleContainer 0xA094D0, OnHardRefCountToZero 0xA0C160, and the exact Dec Soft/Hard refcount logic (`HandleManager.cpp`). Holding a hard ref on a clone's mesh handle (and dropping it via DecHardRefCount) should keep it from being freed under us, which the current raw-pointer caching doesn't do.
- LoadingThread::LoadFile / DeleteHandleObject / IsLoading 0xA26F70 / GetWaitTasks 0xA278F0: these let the code wait for a mesh to finish loading before attaching it.
- OfflineSaveFix (0x7AAC83): keeps an online object out of saves, which crashes offline. It's relevant to co-op saves (co-op hooks StorageWrite 0x5180E0, no overlap). Recommend players keep it on.

### NPC load range
- LoadingRange: hook at 0x5D5E5D scales each loading advisor's distance. Advisor +0x6C custom range, +0x70 minimum, +0xA4 bit 0 = long range. Also `RaiseObjectIdLimit` (graphic object id pool to 65534, 0x92EB7B/0x92EC23) and bigger draw lists (0x8A4C8B).
- Co-op use: this is world streaming around the local camera, not the spawn system. It helps a guest who is far from the host keep the host's area loaded, and the object-id raise avoids running out of ids with extra puppets/ships. The advisor struct is the starting point for a second advisor at the partner's position. Not a direct fix for crowd spawn range (that's still the spawn path: 0x5BCBE0 etc.).

### Dead guards
- Human.h enums match co-op's (HumanDeathState NotDead/Agonizing/KO/Dead/DeathHeight, AnimSyncState ShouldDie, context bundle m_Dead / m_RagdollGround). No new death code.
- New and useful: AIActor::EnterContext 0x52DFF0 / ExitCurrentContext 0x52C330 / GetCurrentContextID 0x52C2E0, and Human::GetContextByID 0x16F19E0. With these the code can force a replica into the Dead context instead of blocking the Ground chart's idle (the DeadHold approach). Worth a test.
- Domino module: runs the game's own Domino scripts (121 operators) through DominoManager (Update 0x6476E0, StartScript 0x7178A0, StopScript 0x711380). It's another way to trigger native kill/ragdoll paths. Heavier; later.

### Floating crew / ship damage sync
- Nothing ship-specific beyond enums (ShipSide, collision layers ShipHull 0x21 / ShipPart 0x22 / ShipPartNoCharacter 0x23) and DebugTask leftovers: SpawnShipDude 0x13BFA30, AddCrew 0x13C08A0, RemoveCrew 0x13C08D0, SpawnFightDude 0x13BFA00. The game's own AddCrew is worth tracing in IDA for how it parents crew to the deck.
- For floating crew: Entity::SetGlobalMatrixInternal(m, updatePhysics) and Hierarchy::SetGlobalMatrix. Crew probably float because they're placed in world space without a father. GetFatherEntity / Hierarchy father kind 1 (entity) is what to set to the hull.
- Ship damage: none. The ship-sync thread's WatercraftDestruction work stays as is.

### Debug tooling (big time saver for every thread)
- Inspector: live reflection of any entity/component (Reflection.cpp + Hashes.hl names), entity list by radius, skeleton/gizmo/navmesh/loading-grid draw. Running it next to the co-op ASI in a test session (with Cheats off) shows puppet hierarchy, weapon fathers and crew parents live.
- DebugTools: game debug prints, file-load logging, the leftover debug menu (F10).
