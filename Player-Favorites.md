# Favorites

The **Favorites** tray mirrors the favourites on the dnd5e character sheet. Anything you star there appears here, and vice versa — there is no separate list to maintain.

## Adding a favourite

**From the tray** — right-click an item → <i class="fas fa-star"></i> **Toggle Favorite**.

**From the character sheet** — use the sheet's own favourite control.

Either way, the Favorites tray regenerates immediately.

## Activity-level favourites

Favouriting from a slot that represents a **specific activity** favourites *that activity*, not the whole item.

This is the useful case for items with several activities: you can put "Second Wind" on the tray without dragging the whole class feature along with every other activity attached to it. The tray slot then runs that activity directly, skipping the activity prompt.

## Behaviour

- The tray is a **[custom tray](Introduction-Basics-Custom-Trays)** — you can rearrange it and drop other items into it.
- It only appears if you have at least one favourite. With none, the tray is hidden.
- It is one of the four trays shown in the [Stacked Tray](Player-Stacked-Tray).
- Removing an item from the actor removes it from favourites, and from this tray.

## Regeneration

When the actor's favourites change, the tray is rebuilt from scratch: the stored layout is cleared and the tray is regenerated from the current favourites list.

**Any manual arrangement of the Favorites tray is lost when you add or remove a favourite.** If you want a hand-arranged row that survives everything, use the **Custom** tray instead.

## Favorites vs Custom

| | Favorites | Custom |
| --- | --- | --- |
| Populated by | The character sheet | You, by dragging |
| Survives favourite changes | No — regenerated | Yes |
| Holds macros | Not from the sheet | Yes |
| Activity-level entries | Yes | Yes, by dragging an activity |
| In the stacked tray | Yes | No |

Many players use both: Favorites for spells and features they star as they level, Custom for a fixed row of macros and utilities.
