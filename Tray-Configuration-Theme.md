# Tray Configuration — Theme

![Class](https://github.com/user-attachments/assets/bd37a517-6c3f-4f0e-b96c-d17108a1c884)

Found on the **Appearance** tab of [Tray Configuration](Tray-Configuration).

---

**Tray Theme** *(Default: Default)*  
Overrides the theme for this actor only. Leave it on *Default* to use the automatic class / creature-type theme, or the global theme from [Settings → Appearance](Settings-Appearance).

**Target Line and Range Boundary Color**  
The colour used for this actor's [target lines](Introduction-Target-Helper) and range boundary overlays.

Colour is resolved in this order:

1. This setting, if you have picked one explicitly
2. The active theme's highlight colour, if **Auto Theme Targeting Color** is on
3. Your Foundry user colour
4. Red

Changing the **Tray Theme** while *Auto Theme Targeting Color* is on clears the explicit colour, so the new theme's colour takes over.

---

## How themes are chosen

With **Auto Theme** on ([Settings → Appearance](Settings-Appearance)), and no per-actor override:

**Player characters** use the theme of their **highest-level class**. A Fighter 6 / Rogue 3 gets the Fighter theme.

**NPCs** are themed by creature type:

| Creature Type | Theme | | Creature Type | Theme |
| --- | --- | --- | --- | --- |
| Aberration | Warlock | | Giant | Titan |
| Beast | Ranger | | Humanoid | Slate |
| Celestial | Cleric | | Monstrosity | Rogue |
| Construct | Fighter | | Ooze | Artificer |
| Dragon | Barbarian | | Plant | Druid |
| Elemental | Bard | | Undead | Subterfuge |
| Fey | Sorcerer | | *anything else* | Slate |
| Fiend | Ember | | | |

Humanoids with the **Goblinoid** subtype get the Monk theme instead of Slate.

If an actor has no class and no matching creature type, it falls back to the global **Color Theme**.

## The 24 themes

**Class themes** (13) — Artificer, Barbarian, Bard, Cleric, Druid, Fighter, Monk, Paladin, Ranger, Rogue, Sorcerer, Warlock, Wizard

**General themes** (11) — Mind Flayer, Arcane, Sanguine, Ocean, Ember, Frost, Subterfuge, Titan, Vesper, Earth, Slate

Mind Flayer is the module's original theme and the global default.

![Creature](https://github.com/user-attachments/assets/e5bafcb1-243a-4837-899e-9bf042c9950b)

## What a theme controls

- Tray background, borders, highlights
- Tooltip styling
- Slot pips and action-cost icons
- Target line and range boundary colour
- Concentration border animation

## Precedence, top to bottom

1. **Tray Theme** on this actor
2. **Auto Theme** class / creature-type match
3. **Color Theme** from Settings

Turning **Auto Theme** off skips step 2 entirely — every actor without an explicit override uses the global theme.
