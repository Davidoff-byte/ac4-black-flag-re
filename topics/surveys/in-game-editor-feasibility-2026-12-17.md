# Can the map creator be a real in-game menu option? (2026-12-17)

VERDICT: FEASIBLE-IN-PRINCIPLE (static, AC4BFSP.exe + DataPC_patch.forge). Not yet proven live.

## Facts (each read, not assumed)
1. Menus are Scaleform movies. DataPC_patch.forge holds menuMaster, menuPausePastRoot, menuPausePastOptions,
   menuMainRoot, Animus_V3_UIKit, hudMaster ... (56 entries). Each is one record of class 0xAF43CA83 whose body at
   offset 17 is an uncompressed SWF with the signature "UEF" in place of "FWS" (version 8; then RECT, 24 fps,
   1 frame, FileAttributes tag 69 with flags 0x10 = no AS3 bit, so ActionScript 2). METHOD: forgelib read of
   menuMaster and menuPausePastRoot, header bytes decoded by hand.
2. The game runs Scaleform's AS2 getURL path: sub_AFF2B0 checks "Print:", "PrintAsBitmap:", "FSCommand:" and hands
   FSCommand to sub_AED1C0 (the movie's command handler). So a button added to a menu movie can call
   fscommand("ac4map_...") and native code can catch it by hooking sub_AED1C0. METHOD: IDA decompile, xrefs of the
   "FSCommand:" string (2 users: 0xAFF2B0, 0xB37AE0). Not yet read: sub_AED1C0 and the game's handler it reaches.
3. The game's own UI kit (Animus_V3_UIKit, 490 KB) is a movie too, so new panels can reuse its exact components.
4. Spawning objects live in a running game is proven on the object-spawn track (D:\AC4-SPAWN, 8/8 PASS).
5. We already ship native plug-ins (.asi) that load with the game (outfits, blunderbuss).

## What a real in-game editor needs
- A tool to edit the menu movies: JPEXS FFDec (open source, needs Java; JDK 21 is installed). Not on this PC.
- Pause menu: one new entry "Map creator" (edit menuPausePastRoot), its command caught by an .asi.
- Editor panels drawn with the game's UI kit; a free camera; place/move/delete with live spawning; save through
  the same Rust code the app uses (built as a DLL inside the .asi).

## UNPROVEN, test first (gate)
G1. A renamed FWS movie loads back as UEF unchanged (byte round trip) and the game shows it.
G2. A new pause-menu entry appears and its fscommand reaches our hook.
