# Custom vs Static Trays

This is the distinction that explains most of the tray's behaviour. Every tray is one or the other.

| | [Custom Trays](Introduction-Basics-Custom-Trays) | [Static Trays](Introduction-Basics-Static-Trays) |
| --- | --- | --- |
| **Built** | Once, then loaded from saved layout | Every time the tray is built, and on every item or actor update |
| **Rearrange** | Yes — drag anywhere | No |
| **Drop items in** | Yes | No — drops are ignored |
| **Remove items** | Yes | No |
| **Macros** | Yes | No |
| **Empty slots** | Yes, and they persist | Only as automatic separators |
| **Saved to actor** | Yes (`data` flag) | No |
| **Reflects item changes** | Reconciled — the slot keeps its position | Fully regenerated |
| **Examples** | Common, Features, Items, Reactions, Passive, Custom, Favorites | Action, Bonus Action, spell levels, Pact, Rituals, Extra Spells, Legendary, Custom Static |

## Why both exist

They answer different questions.

**Static trays answer "what can I do right now?"** They are a live query over the actor. If you learn a spell, gain a feature, or run out of slots, the static tray shows it immediately without you touching anything. That reliability is worth giving up control over layout.

**Custom trays answer "what do I actually reach for?"** A wizard has forty spells but uses six. A custom tray lets you put those six in a row you can hit without looking, keep them there all campaign, and add macros next to them.

## Practical consequences

**Your layout is safe from item churn.** Editing an item updates it in place; the slot does not move. Deleting an item empties its slot rather than collapsing everything after it.

**Static trays can't be tidied.** The gaps in the Action tray are type separators, inserted where one item type ends and another begins. They are not fillable.

**Only custom trays accept macros.** Drag a macro from the directory onto a custom slot; clicking it executes it. Macro placements are saved alongside items.

**A "full" custom tray stops auto-adding.** New items only auto-place into a free slot. If Common is packed, new items will not appear there — they will still be in the static trays.

**Resetting differs.** *Reset Tray Data* clears custom layouts and lets them regenerate. It has no visible effect on static trays, because they were never stored.

## The stacked tray

The [Stacked Tray](Player-Stacked-Tray) is a third mode, not a third kind of tray: it shows the first three custom trays plus Favorites side by side in one row, with draggable dividers. It is the default view for player characters.

## Which one am I looking at?

- Can you drag an item into it? **Custom.**
- Does its label show slot pips, an action circle, or a bonus triangle? **Static.**
- Is it labelled Common / Features / Items / Reactions / Passive / Custom / Favorites? **Custom.**
