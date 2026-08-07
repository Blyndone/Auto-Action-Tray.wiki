# Stacked Tray

![stacked](https://github.com/user-attachments/assets/f4edbff2-bfd3-497e-9f58-cd9058a9ede3)

The stacked tray shows **four trays side by side in a single row**, rather than one tray at a time. It is the default view for player characters, and its icon in the tray selector is <i class="fa-solid fa-layer-group"></i>.

## What it contains

The first three [custom trays](Introduction-Basics-Custom-Trays) plus [Favorites](Player-Favorites):

1. **Common**
2. **Features**
3. **Items**
4. **Favorites** — if the actor has any

## Why it exists

Most of what a character does in a turn lives across two or three trays. Switching between them mid-combat costs a click and a moment of hunting. The stacked tray puts them all on screen at once, so your whole action set is visible without changing anything.

The cost is width — each tray gets a fraction of the row, so a very full tray will be clipped. That is what the dividers are for.

## Resizing

Between each pair of trays is a **draggable divider**. Drag it left or right to give one tray more room at the expense of its neighbour.

Positions are **saved per actor**, so a spellcaster can give Features the lion's share while a fighter gives it to Common.

Dividers start evenly spaced across the row.

## Using it

Items behave exactly as they do in their own tray:

- **Click** to use
- **Right-click** for the [item context menu](Introduction-Basics-Item-Context-Menu)
- **Drag** to rearrange — the item stays within its own tray
- **Hover** for the [tooltip](Introduction-Basics-Tooltips)

The <i class="fa-solid fa-lock"></i> Lock button applies here too, and locking prevents both item drags and divider drags.

## Switching away

Pick any other tray from the selector to leave the stacked view. Returning to <i class="fa-solid fa-layer-group"></i> restores your divider positions.

## NPCs

NPCs open on **Common** instead, not the stacked tray. NPC statblocks are usually flat enough that one tray covers everything, and the [multiattack parsing](GM-Features-Multiattack) puts the important attacks at the front of Common anyway.

## Resetting

Right-click the portrait → **Reset Tray Data** clears the divider positions along with the rest of the layout. They return to even spacing.
