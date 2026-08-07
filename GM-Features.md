# GM Features

The tray works the same way for a GM as for a player, with a few differences that matter when you are running a table.

## Startup

The GM's tray starts **minimised**. It appears the first time you control a token, and thereafter follows your selection. This keeps the screen clear during prep and between encounters.

## NPC trays

Selecting an NPC token loads that NPC. NPCs differ from player characters in three ways:

- They open on the **Common** tray, not the [Stacked Tray](Player-Stacked-Tray).
- Their **Multiattack is parsed** into its component attacks and grouped — see [Multiattack](GM-Features-Multiattack).
- Their **Common tray absorbs everything**: after the multiattack block, every item from the other NPC trays is appended, so one tray covers the whole statblock.

NPC trays are: Common, Features, Consumables, Reactions, Passive, Custom.

**Unlinked tokens each keep their own tray data.** Four goblins from the same actor can have four different layouts, and damaging one does not touch the others.

## World settings

Three settings are world-scoped and only you can change them. They apply to every connected client.

**Save Npc Data** *(Default: On — requires reload)* — [Item Use](Settings-Item-Use)  
Whether NPC tray layouts persist to the NPC actor.

- **On** — arrange a recurring villain's tray once and it stays. Useful for a BBEG you will run across several sessions.
- **Off** — nothing is written to NPC actors at all. Trays regenerate every time. Useful if you do not want module flags on every creature in your world.

**Enable Targeting Chat Message** *(Default: On)* — [Targeting & Range](Settings-Targeting-And-Range)  
Whether players' target selections post a live chat message. The message is deleted when targeting resolves, so it never clutters the log — but if your table finds the flicker distracting, turn it off.

**Target Line Poll Rate** *(Default: 50 ms — requires reload)* — [Targeting & Range](Settings-Targeting-And-Range)  
How often each client broadcasts its target line position. Raise it if you see network pressure with many players; 100–150 ms is a reasonable compromise for a large remote table.

> Target line **visibility** is not a world setting — each player opts in or out individually with **Send Target Lines** and **Receive Target Lines**. You cannot force lines on or off for the table.

## Legendary actions

Any NPC with legendary action resources automatically gets a **Legendary Actions** [custom static tray](Introduction-Advanced-Custom-Static-Trays): every legendary-activation activity, plus anything consuming the legendary action resource, with the remaining uses on the label.

No configuration needed. See [Custom Static Trays](Introduction-Advanced-Custom-Static-Trays).

## Running an encounter

- The [turn tracker](Introduction-Basics-Combat-Turn-Tracker) counts **every** combatant for you, including hidden and defeated ones. Players see only visible, undefeated ones — so your countdown and theirs can legitimately differ.
- **End Turn** advances initiative from the tray.
- Action economy is tracked per combatant and cleared automatically on turn change.
- Elevation is one click, with **Quick Elevation Change** on ([General](Settings-General)).
- Conditions are one click from the [Condition Tray](Introduction-Basics-Condition-Tray) and apply as normal status effects.

## Delayed items

Items you create on an actor you are **not** currently viewing are queued on that actor and placed into its tray the next time it is loaded. This only happens for GMs, and only with **Auto Add Items** enabled on the target actor.

## Compendium and prep work

Tray data is stored as actor flags. That means:

- Importing an actor from a compendium brings any saved tray layout with it.
- Exporting an actor you have arranged preserves the arrangement.
- With **Save Npc Data** off, no flags are written, so your compendium actors stay clean.

## See also

- [Multiattack](GM-Features-Multiattack)
- [Compatibility](Compatibility) — what the module wraps, and what conflicts
- [Settings](Settings)
