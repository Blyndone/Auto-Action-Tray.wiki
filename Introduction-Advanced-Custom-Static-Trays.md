# Custom Static Trays

A **custom static tray** is a tray built around a *resource item* — an item with limited uses that other items spend. Rage, Channel Divinity, Superiority Dice, Ki. The tray shows the resource item plus every item that consumes it, with the remaining uses on the label.

They are [static trays](Introduction-Basics-Static-Trays): regenerated from actor data, not rearrangeable.

## Automatic trays

Some resources are recognised by name with no configuration at all. If the actor has an item with one of these names, its tray is created automatically:

| Class | Recognised item names |
| --- | --- |
| Barbarian | Rage |
| Bard | Bardic Inspiration |
| Cleric / Paladin | Channel Divinity |
| Druid | Wild Shape, Wildshape |
| Fighter | Superiority Die, Superiority Dice, Arcane Shot |
| Monk | Ki, Ki Points |
| Sorcerer | Sorcery Points |
| — | Legendary Actions, Legendary Action |

Matching is case-insensitive but otherwise exact. *"Rage"* matches; *"Rage (Barbarian)"* does not.

**Legendary Actions** are also generated automatically for any actor with legendary action resources, without needing a named item — the tray collects every activity with a legendary activation or that consumes `resources.legact.value`.

## Adding your own

For anything not on that list:

1. Open **[Tray Config](Tray-Configuration)** (the <i class="fa-solid fa-gear"></i> button) → **Custom Trays** tab.
2. Type the resource item's name into **Additional Custom Static Tray**, exactly as it appears in the actor's inventory.
3. Click **Accept**.

For the tray to be useful, two things must be true of the item data:

- The **resource item has limited uses** (`uses.max` is set) — that is what the label counts.
- The **consuming items are configured to spend that item's uses**. In the dnd5e activity's *Consumption* section, the target must be the resource item itself.

If nothing consumes the resource, you get a tray containing just the resource item.

The list is per actor and additive — add several resources and you get several trays.

## Removing them

In the same tab, tick **Clear Custom Static Trays** and click Accept. That empties the list of manually added trays.

Automatic ones (Rage, Channel Divinity, and so on) come back on the next rebuild — they are derived from item names, not from the saved list. To stop one appearing, rename the item.

## Reading the tray

- The **label** shows the resource name and its remaining uses, e.g. `Channel Divinity 2 / 3`.
- The **first slot** is the resource item itself. Clicking it uses the resource directly.
- The **remaining slots** are the items that consume it.
- The **icon** is the matching class icon where one is known, otherwise the class icon of the actor's highest-level class, otherwise a generic <i class="fa-solid fa-swords"></i>. See [Spell Symbols](Introduction-Basics-Spell-Symbols).

The Legendary Actions tray puts its abilities first and the resource item last, on a fresh row.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| Tray does not appear | Item name typo, or the item has no limited uses |
| Tray shows only the resource item | No items are configured to consume it |
| An item is missing from the tray | That item's activity consumes something else — check its Consumption target |
| Uses never change | The consuming activity is not actually spending the resource |
| Wrong class icon | The resource name is not on the recognised list, so it falls back to the actor's primary class |
