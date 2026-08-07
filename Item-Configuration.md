# Item Configuration

![Targeting Settings](https://github.com/user-attachments/assets/ed3067ce-be55-49b0-bcb3-a396d6d4f5eb)

Per-item overrides for how the tray uses an item. Settings are stored as a **flag on the item**, so they travel with it — copy the item to another actor and its configuration comes along.

## Opening it

Two ways:

- **Right-click the item** in the tray → **Configure Item**. See [Item Context Menu](Introduction-Basics-Item-Context-Menu).
- **Drag the item onto the Item Config slot** on the tray.

The dialog shows the item's name, icon, and description at the top so you know what you are editing.

---

## Targeting

**Enable Target Helper** *(Default: Enabled)*  
Whether this item uses the guided [Target Helper](Introduction-Target-Helper) workflow. Overrides the tray-wide toggle in both directions — you can force targeting on for one item while the tray has it off, or off for one item while the tray has it on.

**Use Default Target Count** *(Default: Enabled)*  
Take the number of targets from the item's own data. Turn it off to use the override below.

Setting **Number of Targets** to anything automatically turns this off for you.

**Number of Targets**  
A fixed target count for this item, overriding whatever its data says. Leave blank to use the item's own value.

Useful where the dnd5e data does not express the real count — a Scorching Ray that should ask for 3, or a cleave attack that should ask for 2.

---

## Rolling & Animation

**Roll Individual Attacks** *(Default: Enabled)*  
Roll the item **once per target**, rather than a single roll applied to everything.

- **On** — three targets means three attack rolls. Correct for multiattacks and multi-ray spells.
- **Off** — one roll covering all targets. Correct for area saves.

**Concentration spells always roll once, regardless of this setting.**

**Always Fast Forward** *(Default: Tray Default)*  
Whether this item skips the activity and spell-level prompts:

| Value | Behaviour |
| --- | --- |
| **Tray Default** | Follow the <i class="fa-solid fa-forward"></i> Fast Forward button |
| **Always** | Always skip, even with Fast Forward off |
| **Never** | Always prompt, even with Fast Forward on |

*Always* is ideal for an item with several activities where only the first is ever actually used. *Never* is ideal for a spell you always want to choose an up-cast level for.

**Multiple Use Animation Wait Time**  
Maximum time in milliseconds to wait for animations to complete between repeated uses of this item.

When an item is fired once per target, the tray waits for Midi-QOL, Automated Animations, and Sequencer to finish before moving on. This caps that wait for this item specifically. Leave it blank for the default (roughly 10 seconds).

Lower it for an item with a long-running effect you do not want to wait out. See also **Multi Item Use Delay** under [Item Use](Settings-Item-Use), which is the *unconditional* pause applied on top.

---

## Reset

The **Reset** button clears every override on the item and removes the flag entirely, putting it back on tray defaults.

## Precedence

For any given use, settings resolve like this:

| Question | Resolved by |
| --- | --- |
| Skip the prompts? | Item *Always Fast Forward* → tray Fast Forward button |
| Use the Target Helper? | Item *Enable Target Helper* → tray Target Helper button |
| How many targets? | Item *Number of Targets* → spell-level target count → activity target count |
| One roll or many? | Concentration → item *Roll Individual Attacks* → many |

See [Targeting Logic](Item-Configuration-Targeting-Logic) for the whole decision path in order.
