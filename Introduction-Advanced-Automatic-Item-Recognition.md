# Automatic Item Recognition

The tray sorts a character with no setup. This page documents the rules it uses, so that when something lands somewhere surprising you can tell whether it is a bug or the item's data.

## The vocabulary

Two properties do most of the work:

- **Active** — the item has at least one activity. Anything without activities is *passive*.
- **Scaled spell** — a spell that consumes spell slots. Concretely: a spell with **no limited uses**, and a preparation method that is not *innate* and not *at-will*. Innate, at-will, and limited-use spells are **not** scaled, and go to Extra Spells rather than a level tray.

## Where each item lands

### Custom trays

| Tray | Rule |
| --- | --- |
| **Common** | Active, and either an *equipped* weapon, or a non-weapon that is not a consumable, not a tool, and not a scaled spell. Items already claimed by Features, Items, or Reactions are then removed |
| **Features** | Active `feat` items. Sorted class features → racial → other |
| **Items** | Consumables, in groups: potions + scrolls → tools → containers → remaining consumables. Each group starts a new row |
| **Reactions** | Anything with a reaction-type activity |
| **Passive** | No activities, **or** equipment carrying transferred effects, **or** any equipped equipment. Excludes loot, containers, class/subclass/background/race entries, and consumables |
| **Custom** | Nothing. Yours to fill |
| **Favorites** | Whatever is favourited on the character sheet — see [Favorites](Player-Favorites) |

In the Common tray, non-spells are laid out first, then spells, with a row break between them.

### Static trays

| Tray | Rule |
| --- | --- |
| **Action** | Active, has an action-cost activity, and is not a scaled spell |
| **Bonus Action** | Same, for bonus-action activities |
| **Cantrips** | Prepared level-0 spells |
| **Level N Spells** | Prepared, scaled, non-pact spells of level ≤ N. Requires the actor to have a slot at N, or a prepared scaled spell at N |
| **Pact Magic** | Spells using the pact casting method |
| **Rituals** | Spells with the ritual property |
| **Extra Spells** | Spells that are **not** scaled — innate, at-will, and limited-use casting |
| **Custom Static Tray** | Items whose activities consume a tracked resource — see [Custom Static Trays](Introduction-Advanced-Custom-Static-Trays) |
| **Legendary Actions** | Activities with a legendary activation, or that consume `resources.legact.value` |

Scaled spells are deliberately kept out of Action and Bonus Action so those trays do not duplicate your entire spell list — cast spells from their level tray.

### Sort order within a tray

Action and Bonus Action:

`weapon → other → feat → spell → consumable → tool`, equipped first within a tie.

Every tray then preserves the item **sort order from the character sheet** as a tiebreak, so reordering items on the sheet reorders them on the tray.

## Adding an item mid-session

With **Auto Add Items** enabled (default, per actor — see [Tray Config](Tray-Configuration-Misc-Tray-Options)), creating an item on the displayed character drops it into the first free slot of the matching tray:

| Item | Goes to |
| --- | --- |
| No activities | Passive |
| Has a reaction activity | Reactions |
| Consumable | Items |
| Feat | Features |
| Container | *nothing — skipped* |
| Anything else | Common |
| **Spell** | *nothing — static trays regenerate on their own* |

If the tray it belongs to is full, the item is not placed — it still appears in the static trays and in the item list, just not in a custom slot.

### Items added to another actor

If the item is created on an actor you are **not** currently viewing, its ID is queued on that actor. The next time the tray loads that character, the queued items are placed and the queue is cleared. This only happens for GMs.

## When recognition gets it wrong

Almost always this traces back to item data rather than the tray:

| Symptom | Usual cause |
| --- | --- |
| A spell is missing from its level tray | Not prepared, or it has limited uses (making it *not* a scaled spell → check Extra Spells) |
| An active item shows as passive | It has no activities |
| A weapon is missing from Common | It is not equipped |
| A feature is in Common, not Features | Its item type is not `feat` |
| A level tray does not exist | No slots at that level and nothing prepared at it |
| An item is in two trays | Expected — static and custom trays are independent views of the same item |

To force a clean rebuild after fixing item data, right-click the portrait → **Reset Tray Data**.
