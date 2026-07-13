# Firestarter Softlock Fix — "Meet with Reed" / Reed Never Arrives in the Garage (Phantom Liberty)

## Symptoms

- Quest: **Firestarter** (Phantom Liberty), Reed's route (you sided with Reed at the stadium).
- After fighting your way out of the stadium, the objective stays stuck on **"Meet with Reed"**.
- You reach the parking garage, open the metal shutters — nothing happens. Reed's car is
  parked nearby with Reed inside, but the "drive up" cutscene never triggers and there is
  no scripted way to get in. The objective never advances to "Get in the car".
- Reloading, restarting the game, replaying the whole mission from an earlier save,
  and disabling mods do **not** help. Observed on game version **2.31**.

## Root cause (technical)

Quest progression at this point is gated in TWO places by the same condition — a device
state check `DoorControllerPS.IsOpen` bound to the world node
`#q304_delivery_escape_reed_gate` (entity node `gate_1`, template
`base\gameplay\devices\doors\gates\gate_1.ent`, sector
`base\worlds\03_night_city\_compiled\default\ep1\exterior_-23_-34_0_0.streamingsector`):

1. **Journal chain** — `ep1\quest\main_quests\q304\phases\combat_phases\q304_08a_escape_reed_combat.questphase`,
   subphase #36, node 55: completes "Meet with Reed" and activates "Get in the car".
2. **Scene graph** — `ep1\quest\main_quests\q304\scenes\q304_09a_reed_escape.scene`,
   scnQuestNode 465: releases the actual arrival sequence (headlights → vehicle drive-up →
   dialogue → enter-vehicle choice).

The scene itself starts correctly: walking into the trigger area
`#q304_09a_reed_escape_reed_car_apparition` fires the scene entry, which activates the
spawn sets for Reed and his car (that is why they sit parked near the driveway) and then
parks the scene on node 465, waiting for the gate-open event.

The event never arrives. The "IsOpen" condition on this aliased entity-node device is
event-driven only — it is not re-evaluated from the persisted device state on save load,
and force-opening/closing the physical door (its live PS toggles correctly, verified via
CET) never reaches the quest listeners. The result is a hard, deterministic softlock: both
branches wait forever on a signal that cannot be delivered. Reproduced on a 100% clean
replay of the entire escape with mods disabled, so an in-game recovery does not exist.

## What this fix does

Two quest resources are patched. The broken device condition is replaced with a
FactsDB condition on a custom quest fact (default 0, so nothing fires prematurely):

- `q304_09a_reed_escape.scene` → scnQuestNode 465:
  `questObjectCondition (IsOpen on #q304_delivery_escape_reed_gate)` → `questFactsDBCondition: q304_reed_gate_fix > 0`
- `combat_phases\q304_08a_escape_reed_combat.questphase` → subphase #36, node 55: same replacement.

No other data is touched. Once the fact is set, the original scene plays out fully
vanilla: Reed drives up, the objective switches to "Get in the car", you get in, the
conversation and the ride play normally, and the quest continues.

## Installation

1. Requirements: **Cyber Engine Tweaks** (for a single console command).
2. Extract the archive into your game directory so the file ends up at:
   `Cyberpunk 2077\archive\pc\mod\q304_gate_fix.archive`
   (or install it as a regular mod through Vortex / MO2).

## Usage

1. Load your softlocked save (any save works — active quest conditions are rebuilt from
   the patched resources on load; replaying is NOT required).
2. Stand in the garage / near the driveway (where Reed's car waits).
3. Open the CET console and run:

```lua
Game.GetQuestsSystem():SetFactStr("q304_reed_gate_fix", 1)
```

4. The objective switches to "Get in the car" and Reed's car pulls up. Get in and enjoy
   the scene you were locked out of.

## Uninstallation

After the ride with Reed is over and the next quest has started, delete
`q304_gate_fix.archive`. The leftover fact in your save is a value in the quest facts
database and has no effect on anything else.
