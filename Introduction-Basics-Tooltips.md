# Tooltips

![Tooltip](https://github.com/user-attachments/assets/2f909c96-98fd-4fc7-9d9f-6316cf5b56e8)

Hovering any tray item shows a tooltip built from the item's real data — not its description text. Tooltips are themed to match the tray.

## What it shows

| Field | Notes |
| --- | --- |
| **Name** | Plus the activity name underneath, when the activity is named something other than the item. Generic activity names (Attack, Cast, Check, Damage, Enchant, Heal, Save, Summon, Use) are suppressed |
| **Type** | `Weapon - Melee`, `Spell - V, S, M, C` — spell components and weapon attack type are folded in |
| **Activation** | Action, bonus action, reaction, legendary, or the item's own cost |
| **Range** | Reach or range in the scene's units |
| **Targets** | How many targets the activity expects |
| **Save** | Ability and DC, where the activity calls for one |
| **Concentration** | Flagged when the spell requires it |
| **Dice** | The raw formula(s), one line per damage part |
| **Damage range** | `13 ~ 31 Damage` — the minimum and maximum total across every damage part |
| **Description** | The item's enriched description, so inline rolls and links inside it work |

The damage range is the headline feature: it sums the minimum and maximum of every damage part, including flat modifiers, so you can tell at a glance whether an attack is worth the slot.

## Level-aware tooltips

For scaled spells, the tooltip is rebuilt **per spell level**. Hovering a spell on the Level 3 tray shows its damage at level 3, not at its base level, and the name reads *Fireball (Level 3)*.

The same applies inside the **spell level tray**: each slot option carries its own tooltip, so you can compare 3rd- against 4th-level output before choosing.

Pact spells resolve to the actor's current pact slot level automatically.

## Containers

Hovering a container shows a two-column table of its contents beneath a truncated description.

## Effect tooltips

Items in the effect tray have their own tooltip showing the effect's name, source, duration, and enriched description. Durations render as *"2 Rounds 30 Seconds"*, `Ongoing` for effects with no duration, or `Condition` for condition markers.

## Performance note

Damage labels and enriched descriptions are the expensive part of a tooltip, so they are computed the first time you hover an item rather than for every item when the tray is built. A tooltip you have never opened costs nothing.

This means the very first hover of a heavy item can be marginally slower than subsequent ones. Descriptions are enriched in the background shortly after the tray loads, so in practice you rarely notice.

## Turning tooltips off

There is no setting for this — tooltips are core to how the tray communicates. If they are getting in the way, Foundry's own tooltip delay under **Configure Settings → Core** applies to them.
