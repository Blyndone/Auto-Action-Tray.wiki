# Static Trays

Static trays are generated from the actor's data **every time the tray is built**, and again whenever an item or the actor updates. They always tell the truth about what the character can currently do — and for that reason they cannot be rearranged, and dropping items onto them does nothing.

Compare with [Custom Trays](Introduction-Basics-Custom-Trays), which you arrange yourself.

## The trays

Static trays appear in this order, and any tray that ends up empty is hidden:

| Tray | Contents |
| --- | --- |
| **Action** | Every active item with an action-cost activity |
| **Bonus Action** | Every active item with a bonus-action activity |
| **Custom Static Trays** | One tray per tracked resource — Rage, Channel Divinity, Superiority Dice, and so on. See [Custom Static Trays](Introduction-Advanced-Custom-Static-Trays) |
| **Legendary Actions** | Generated automatically for any actor with legendary action resources |
| **Extra Spells** | Spells that do not scale with slots — innate, at-will, and limited-use casting |
| **Cantrips** | Prepared level-0 spells |
| **Level 1–9 Spells** | One tray per level you have slots for, or have prepared scaled spells for |
| **Pact Magic** | Spells using the pact casting method |
| **Rituals** | Every spell with the ritual property |

## Sorting

Action and Bonus Action trays sort by item type first, then by whether the item is equipped:

`weapon → (everything else) → feat → spell → consumable → tool`

Where a run of one type ends and another begins, the tray **pads to the next column boundary** so each type starts cleanly. That is why you will see gaps in these trays — they are deliberate visual separators, not empty slots you can fill.

## Spell level trays

A spell level tray is created for a level when the actor either **has a slot of that level**, or **has a prepared scaled spell** at that level.

Each level tray contains every prepared, scaled, non-pact spell of that level **or lower**. A level 2 tray therefore shows your level 1 spells as well, marked as up-casts:

- A spell **at** the tray's level shows normally.
- A spell **below** the tray's level is dimmed and marked with a `+`, indicating it will be cast up.

Clicking a spell in a level tray casts it at that tray's level directly — no slot prompt.

The slot pips beside the tray label show how many slots you have left. See [Spell Symbols](Introduction-Basics-Spell-Symbols).

## Rituals

Casting from the **Rituals** tray casts at the spell's own level and **does not consume a slot**, regardless of the *Use Slot* toggle.

## Why can't I drag into these?

Because the tray is not a stored layout — it is a query over the actor's items, rerun on every change. There is nowhere to save a manual arrangement, and it would be overwritten on the next item update anyway.

If you want a hand-arranged version of a static tray, build it in the **Custom** tray instead.
