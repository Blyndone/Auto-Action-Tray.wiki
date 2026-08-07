# Multiattack

![Multi](https://github.com/user-attachments/assets/f9477d46-ffa2-4a2e-bec9-2e0e2cfcae9b)

A statblock's **Multiattack** entry is a paragraph of prose. Auto Action Tray reads it, works out which attacks it refers to and how many of each, and lays them out at the front of the NPC's **Common** tray as separate, clickable attacks.

So *"The dragon makes three attacks: one with its bite and two with its claws"* becomes a bite slot and two claw slots, tinted as one group, before the rest of the statblock.

## What it recognises

**Counted attacks** — *"two claw attacks"*, *"three scimitar attacks"*. Number words `one` through `ten` followed by an item name. Each becomes that many slots.

**Named uses** — *"uses its Frightful Presence"*. `use` / `uses` followed by an item name.

**Alternatives** — the word *"or"* splits the description. Each branch becomes its own group, on its own row.

**Combinations** — *"makes three attacks with its longsword or shortbow in any combination"*. Every named item gets the full count of slots, each marked with a <i class="fa-solid fa-asterisk"></i> **wildcard** asterisk, indicating any of them may be swapped for another.

**Extra mentions** — any item named in the text but not captured by the rules above is appended with a <i class="fa-solid fa-sparkles"></i> sparkles marker.

**Spellcasting references** — links into the Spellcasting feature's activities are resolved back to the spell's name before matching.

The Multiattack feature itself is placed last in the block, so you can still click it to post the card.

## Reading the tray

| Marker | Meaning |
| --- | --- |
| **Group tint** | Attacks belonging to the same alternative. Each group gets its own tint |
| **Row break** | Between groups — each *"or"* branch starts a fresh row |
| <i class="fa-solid fa-asterisk"></i> **Asterisk** | Wildcard — this slot can be traded for another in the same combination |
| <i class="fa-solid fa-sparkles"></i> **Sparkles** | An extra attack mentioned in the text, outside any numbered group |

Clicking a slot uses that attack once. Three claw slots means clicking three times — the tray is a checklist for the turn, not a single button.

## After the multiattack block

The rest of the Common tray follows: every active non-spell, non-consumable item not already placed, sorted `weapon → feat → spell`.

Then everything from the other NPC trays (Features, Consumables, Reactions, Passive) is appended, so **Common alone covers the entire statblock**. The other trays still exist if you prefer them.

Parenthetical qualifiers are stripped from NPC item names during parsing, so *"Bite (Hybrid Form)"* is matched as *"Bite"*.

## When it does not work

Parsing prose is inherently best-effort. If the description does not match any pattern, the multiattack block is simply empty and the Common tray is built normally — nothing breaks, you just do not get the grouped attacks. A failed parse is logged to the console as a warning.

| Symptom | Likely cause |
| --- | --- |
| No grouping at all | The wording does not match a recognised pattern |
| Attack missing from a group | The name in the text does not match the item's name |
| Wrong count | A digit was used instead of a number word (*"3 attacks"* rather than *"three attacks"*) |
| Duplicate attacks | The item appears both in a group and as an extra mention |

**The fix is almost always the item name.** The parser matches the multiattack text against actual item names on the actor. If the text says *"claws"* and the item is called *"Claw"*, rename one to match the other.

## Third-party statblocks

Statblocks imported from other tools vary in wording. Anything close to the standard *5e Monster Manual* phrasing parses well; heavily reworded or homebrew descriptions may not. There is no configuration for this — if a particular creature will not parse and you run it often, rewriting its Multiattack description in standard phrasing is the practical fix.

## Turning it off

There is no setting. Multiattack parsing only runs on **NPC** actors, and only on the **Common** tray. It never touches player characters.
