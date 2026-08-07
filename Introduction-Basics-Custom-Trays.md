# Custom Trays

Custom trays are the trays **you** control. They are generated once from the actor's items, then their layout is saved to the actor and reused from then on — so anything you rearrange, stays rearranged.

Compare with [Static Trays](Introduction-Basics-Static-Trays), which are rebuilt from the actor's data every time and cannot be edited. See [Custom vs Static Trays](Introduction-Advanced-Custom-Vs-Static-Trays) for when each is used.

## The trays

| Tray | Contents |
| --- | --- |
| **Common** | Everything you use regularly — equipped weapons, non-scaled spells, and active features, minus anything already claimed by Features, Items, or Reactions |
| **Features** | Active `feat` items, class features first, then racial, then everything else |
| **Items** | Consumables, grouped: potions and scrolls → tools → containers → other consumables, each group starting on a fresh row |
| **Reactions** | Anything with a reaction-type activity |
| **Passive** | Items with no activity, equipped gear, and equipment carrying transferred effects. Clicking one opens its sheet rather than using it |
| **Custom** | Empty by design. Yours to fill |
| **Favorites** | Items and activities favourited on the character sheet — see [Favorites](Player-Favorites) |

Common, Features, Items, and Custom are always shown even when empty. The rest only appear if they have something in them.

NPCs get a slightly different set — see [Multiattack](GM-Features-Multiattack).

## Arranging a tray

- **Drag an item** from a character sheet, the sidebar, a compendium, or another tray slot into any custom tray slot.
- **Drag a macro** from the macro directory into a slot to put it on the tray. Clicking it executes the macro.
- **Drag a slot out onto the canvas** to empty it.
- **Right-click → Remove** does the same thing.
- **Lock the tray** ([Tray Config Buttons](Tray-Config-Buttons)) once you are happy with it, to stop accidental drags.

Dragging an item from one slot to another **moves** it — the source slot is emptied.

> Dropping onto a [static tray](Introduction-Basics-Static-Trays) does nothing. Static trays are regenerated from actor data and cannot hold a manual layout.

## How the layout is saved

Each tray's arrangement is stored on the actor as a flag under `auto-action-tray.data.<trayId>`, as a list of item IDs by slot position. Because it is stored per actor:

- Unlinked tokens each keep their own layout.
- Two characters sharing an item type do not share layouts.
- Deleting an item removes it from every tray automatically.
- Adding an item drops it into the appropriate tray if **Auto Add Items** is on — see [Automatic Item Recognition](Introduction-Advanced-Automatic-Item-Recognition).

To wipe a layout and let it regenerate, right-click the portrait and pick **Reset Tray Data**.

> NPC layouts are only saved if the world setting **Save Npc Data** is enabled ([Item Use](Settings-Item-Use)). With it off, NPC trays regenerate fresh every time and nothing is written to the actor.

## Rows and columns

The grid is sized by the **Number of Rows** (2–5) and **Number of Columns** (10–30) settings under [General](Settings-General). Both need a world reload.

An individual actor can add or remove rows on the fly with the `+` / `−` buttons, if **Quick Elevation Change** is turned off — that per-actor row count is saved with the rest of the tray config.
