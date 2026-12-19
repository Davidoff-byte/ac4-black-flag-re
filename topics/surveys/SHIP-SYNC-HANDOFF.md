# Ship sync handoff (for the integrator)

Branch `feat/ship-sync` on `fork`, commit **d046f5e** (off rewrite/v2 88e0c70). Worktree D:\AC4-SHIPS. Not merged, no PR, game never launched.

## Flags ([Coop], all default 0)
- `ShipLook=1` (2 = log only): host sends each AI ship's template/builder/selector keys (record kind 30); guest picks or rebuilds a hull with that template and livery. Applies only if both handles are loaded on the guest, else logs a miss.
- `ShipDamage=1` (2 = log only): host sends WatercraftDestruction stage per hull element (kind 31) on change + 1/s; guest writes stages only if element count and layout signature match.
- `ShipCripple=1`: guest posts the same cripple event once when the host's ship is crippled.
- `ShipReentry=1`, `ShipReentryParkSec=180`: ship leaving range keeps its NetId; guest parks the hull and unparks it on return (no duplicate spawn). Parks expire after 180 s; world reload clears them.

Checks: Release + DevTools 0 warnings; unit tests 128 / 209,628 checks / 0 failed; spine gate OK; secret scan clean.
Pre-existing gap on rewrite/v2 (not touched): unit 0x00A3FBA0 missing for v2/engine/puppet.cpp.

## Test plan (pre-registered, see docs/v2/design/ship-sync.md)
ASI: `bin\v2\DevTools\AC4Coop.asi`. Sail together near 3+ AI ships of different types, ~5 min per arm.
Judge: `py -3.14 tools/shipsync_judge.py <host log> <guest log>`
- A1 ShipLook=1 vs A0 ShipLook=2. PASS L1: >=90% of `[ShipLook] pair` lines on A1 show the same template on both sides, and A1 beats A0.
- B1 ShipDamage=1 vs B0 ShipDamage=2. Shoot one AI ship through several stages. PASS D1: each host "stages changed" has a guest "wrote" within 1 s; 0 "layout differs" on that ship.
- C1 ShipCripple=1. Cripple one ship. PASS: 1 guest post per host cripple, no repeats.
- D1 ShipReentry=1 vs D0 ShipReentry=0. Sail out of range, return within 3 min. PASS R1: "park" then "reentry ... kept" for the same hull, no new spawn for that NetId. R2: no guest-only ship within 1 km.
Also watch: crashes, flickering ships.

## Open (runtime only)
Whether host templates are loaded on the guest; selector rows vs clone +0x8/+0x14 arrays; element order per template; whether deck fire/smoke follow damage-stage FX (no separate fire sync); whether parked hulls get culled. Not built: AI broadside replay, bow splash.
