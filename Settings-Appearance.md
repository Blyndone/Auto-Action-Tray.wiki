# Settings — Appearance

<i class="fa-solid fa-palette"></i> All settings on this tab are **client-scoped**.

---

## Theme

**Auto Theme** *(Default: On — requires reload)*  
Picks the theme from the selected actor rather than using a fixed one. Player characters use the theme of their **highest-level class**; NPCs are themed by **creature type**. See [Theme](Tray-Configuration-Theme) for the full mapping.

With this off, every actor uses the **Color Theme** below.

A per-actor override in [Tray Configuration](Tray-Configuration) beats both.

**Auto Theme Targeting Color** *(Default: On)*  
Derives the colour of target lines and range boundaries from the active theme, so a Warlock's lines look different from a Cleric's without any setup.

With this off, the colour falls back to the actor's configured targeting colour, then to your Foundry user colour.

Setting an explicit **Target Line and Range Boundary Color** in [Tray Configuration](Tray-Configuration-Theme) overrides this per actor.

**Color Theme** *(Default: Mind Flayer)*  
The theme used when Auto Theme is off, or when it is on but no class or creature type match is found.

24 options: 13 class themes (Artificer, Barbarian, Bard, Cleric, Druid, Fighter, Monk, Paladin, Ranger, Rogue, Sorcerer, Warlock, Wizard) and 11 general themes (Mind Flayer, Arcane, Sanguine, Ocean, Ember, Frost, Subterfuge, Titan, Vesper, Earth, Slate).

Applies immediately.

---

## Icons & Cursors

**Custom Condition Icons** *(Default: On — requires reload)*  
Replaces the dnd5e system's condition artwork with the module's own set, **globally** — token HUD, effect lists, condition tray, everywhere. Also replaces the Bloodied and Concentrating markers.

Turn it off to keep the system icons. Note that this affects only *your* client's rendering; it does not modify any item or actor data.

**Custom Targeting Cursors** *(Default: On — requires reload)*  
Swaps the canvas cursor for a crosshair while the [Target Helper](Introduction-Target-Helper) is picking targets.

This is implemented by wrapping PIXI's cursor handling. **If you have a cursor conflict with another module, turn this off first** — it is the most likely culprit, and with it disabled the module unregisters the wrapper entirely rather than merely skipping it. See [Compatibility](Compatibility).

---

## What themes change

A theme is a set of CSS variables, so it covers more than the panel colour:

- Tray background, borders, and highlights
- Tooltip styling
- Slot pip and action icon colours
- Target line and range boundary colour (with *Auto Theme Targeting Color* on)
- The concentration border animation colour

Theme SCSS sources live under `styles/themes/` in the module if you want to inspect or fork one.
