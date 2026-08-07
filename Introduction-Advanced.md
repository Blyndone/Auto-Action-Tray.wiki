# Advanced

The [Basics](Introduction-Basics) cover what each control does. This section covers *why the tray looks the way it does* — how items get sorted, which trays remember your layout, and how resource-based trays are built.

- **[Automatic Item Recognition](Introduction-Advanced-Automatic-Item-Recognition)** — the rules that decide which tray an item lands in, and what happens when you add a new one mid-session.
- **[Custom vs Static Trays](Introduction-Advanced-Custom-Vs-Static-Trays)** — the single most important distinction in the module: which trays you own and which the module owns.
- **[Custom Static Trays](Introduction-Advanced-Custom-Static-Trays)** — automatic resource trays (Rage, Channel Divinity, Superiority Dice) and how to make your own.

## Where tray data is stored

Everything the tray remembers lives on the **actor**, under two flags:

| Flag | Holds | Cleared by |
| --- | --- | --- |
| `auto-action-tray.data` | Tray layouts, quick-slot weapons, stacked tray positions, macro placements, custom static tray list | **Reset Tray Data** |
| `auto-action-tray.config` | [Tray Configuration](Tray-Configuration): theme, targeting colour, portrait framing, skills, row count, and the state of the [tray config buttons](Tray-Config-Buttons) | **Reset Data** (also clears `data`) |
| `auto-action-tray.combat` | Action economy for the current turn only. Self-expiring | Turn change |

Both reset options are on the character portrait's right-click menu.

Because this is actor data, not client data, **a layout follows the character to every player who controls it**. Unlinked tokens each carry their own copy.

> NPC trays only write to the actor when the world setting **Save Npc Data** is on ([Item Use](Settings-Item-Use)). With it off, NPC layouts regenerate every time and no flags are written — useful if you do not want tray data on every goblin in a compendium.

## Actor caching

The tray keeps the **last 10 actors** it has built in memory, so switching back and forth between tokens in an encounter is instant. Switching to an 11th evicts the oldest.

When you return to a cached actor, the tray reconciles the cache against the actor's current items rather than rebuilding from scratch — items that still exist keep their existing tooltips, and only genuinely new items are constructed.

## What triggers a rebuild

| Event | Effect |
| --- | --- |
| Selecting a different token | Full setup for that actor |
| Item created | Auto-placed into a tray if **Auto Add Items** is on |
| Item deleted | Removed from every tray |
| Item updated | That item is rebuilt; static trays regenerate |
| Actor updated | Static trays regenerate; effects and HP refresh |
| Active effect added / removed | Effect tray and condition tray refresh |
| Favourite added / removed | Favorites tray regenerates |
| Combat / turn change | Turn tracker and action economy update |

Items created on an actor you are **not** currently viewing are queued on that actor and placed the next time it is loaded.
