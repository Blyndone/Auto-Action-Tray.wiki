# Basics

This section walks through every control on the tray. If you would rather be shown than told, run **Auto Action Tray Tour** from Foundry's *Tours* sidebar.

## Using an item

Click an item to run its **default activity**.

- If the item has **more than one activity**, the [activity tray](Introduction-Advanced-Custom-Vs-Static-Trays) slides in so you can pick one.
- If it is a **scaled spell** cast above level 0, the **spell level tray** slides in so you can pick a slot — including a *Use Slot* checkbox that lets you cast without spending one.
- If the [Target Helper](Introduction-Target-Helper) is enabled and the activity has targets, you are put into targeting mode.
- **Fast Forward** skips both of those prompts. See [Tray Config Buttons](Tray-Config-Buttons).

Passive items are not clickable — clicking one opens its sheet instead.

## Advantage and disadvantage

Hold a modifier while clicking any attack, skill, save, ability check, or death save:

| Key | Effect |
| --- | --- |
| **Alt** | Roll with advantage — the tray highlights green |
| **Ctrl** | Roll with disadvantage — the tray highlights red |

Holding both cancels the highlight and rolls normally. The highlight appears the moment the key goes down, so you can confirm the modifier registered before you click.

## The character portrait

| Control | Behaviour |
| --- | --- |
| **Click portrait** | Opens the actor sheet |
| **Right-click portrait** | Context menu: *View Sheet*, *Macro Directory*, *Reset Data*, *Reset Tray Data* |
| **HP bar** | Current / max HP. Press `NumpadEnter` (rebindable) to type into it |
| **Red ring** | Missing-health indicator; starts filling in below 50% HP. Toggle under [Tray Configuration](Tray-Configuration-Portrait-Scale) |
| **Concentration badge** | The concentrated-on spell, with an animated border and a one-click `✕` to drop it |
| **Death save arc** | Appears at 0 HP on player characters — click the `d20` to roll; successes and failures track on the arc |

### Typing HP

With the HP input open, type a value and press Enter:

| Input | Result |
| --- | --- |
| `12` | Set current HP to 12 |
| `+7` | Heal 7 |
| `-7` | Take 7 damage — **temporary HP is consumed first** |

Leaving the field empty closes it without changing anything.

## Reset Data vs Reset Tray Data

Both live on the portrait's right-click menu.

- **Reset Tray Data** — clears the saved *layout* (`data` flag): custom tray arrangements, quick-slot weapons, stacked tray positions. Your Tray Config settings survive.
- **Reset Data** — clears layout **and** the actor's [Tray Configuration](Tray-Configuration) (`config` flag): theme override, targeting colour, portrait framing, class skills, custom static trays.

Use these when a tray gets into a weird state after heavy item churn.

## The `+` and `−` buttons

Flanking the portrait. What they do depends on the **Quick Elevation Change** setting ([General](Settings-General)):

- **On** (default) — raise / lower the selected token's elevation by 5 ft.
- **Off** — add or remove a row of item slots, between 3 and 6. The new row count is saved per actor.

The tooltip tells you which mode you are in.

## Quick slots

Two dedicated weapon slots sit left of the [tray config buttons](Tray-Config-Buttons): **melee** and **ranged**. They are populated automatically from the actor's equipped weapons on first load:

- **Melee** — the first equipped simple or martial melee weapon, or any natural weapon.
- **Ranged** — the first equipped simple or martial ranged weapon, or a natural weapon with a long range. If none exists, the *second* melee weapon is used instead.

Drag any weapon onto a slot to change it. Drag a slot out onto the canvas to clear it. The choice is saved per actor.

With **Quick Attack Automation** enabled ([Experimental](Settings-Experimental)), right-clicking a quick slot arms it for move-and-attack.

## Trays and pages

The bar below the portrait is the **center tray**. Which tray it shows is picked from the tray selector on its left edge:

- [Custom Trays](Introduction-Basics-Custom-Trays) — Common, Features, Items, Reactions, Passive, Custom, Favorites
- [Static Trays](Introduction-Basics-Static-Trays) — Action, Bonus Action, spell levels, Pact Magic, Rituals, Extra Spells, and any [Custom Static Trays](Introduction-Advanced-Custom-Static-Trays)
- The [Stacked Tray](Player-Stacked-Tray), which shows several custom trays side by side in one row

Players open on the Stacked Tray by default; NPCs open on Common.

## Right-clicking an item

Opens the [Item Context Menu](Introduction-Basics-Item-Context-Menu) — view, configure, post to chat, favourite, or remove from the tray.

## Keybindings

| Action | Default |
| --- | --- |
| Toggle HP Text Input | `NumpadEnter` |

Rebind under **Game Settings → Configure Controls**.
