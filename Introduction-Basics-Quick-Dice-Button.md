# Quick Dice Button

The circle at the far right of the tray does double duty. **Out of combat** it is a bare-die roller; **in combat** it becomes the [Combat Turn Tracker](Introduction-Basics-Combat-Turn-Tracker).

## Rolling

Click the die icon to roll one die of the current type and post it to chat, spoken by the selected token:

> *Rolling a d20*

No dialog, no modifiers — it is a bare die for the moments where someone says "just give me a d6".

## Changing the die

**Right-click** the die to cycle to the next type. The order loops:

`d20 → d12 → d10 → d8 → d6 → d4 → d100 → d20 …`

The `d100` is drawn as a pair of overlapping d10s. The current type persists until you change it again or reload.

## In combat

The moment the actor joins an encounter, the die is replaced by the turn tracker — End Turn on your turn, a countdown otherwise. It comes back when combat ends or the combatant is removed.

If you need a bare die during combat, use Foundry's chat (`/r 1d6`).
