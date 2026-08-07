# FAQ

## Setup

**The tray doesn't appear.**  
Check in order: is the module enabled; are **libWrapper** and **socketlib** both active; is the world running **dnd5e**; is **Enabled** on under [General](Settings-General); is a token selected. As GM the tray starts minimised and appears when you first control a token.

**It's the wrong size.**  
**Scale** under [General](Settings-General) — default `0.6`. Requires a reload. `0.6` suits 1080p; go higher on larger displays.

**I changed a setting and nothing happened.**  
Settings marked *requires reload* need a full page refresh (F5). See the table in [Settings](Settings) for which.

**Where did Foundry's hotbar go?**  
Hidden on purpose — the tray replaces it. Drag macros onto a [custom tray](Introduction-Basics-Custom-Trays) slot instead. Turning **Enabled** off brings it back.

**Do all my players need to configure it?**  
No. It works out of the box. Almost every setting is per-client, so each player tunes their own.

## Items and trays

**An item is missing from a tray.**  
Usually item data. See the troubleshooting table in [Automatic Item Recognition](Introduction-Advanced-Automatic-Item-Recognition). Most common: a weapon that is not equipped, a spell that is not prepared, or an item with no activities.

**A spell isn't on its level tray.**  
It is not *prepared*, or it is not a *scaled* spell. A spell with limited uses, or one cast innately or at-will, does not consume slots — look for it in **Extra Spells** instead.

**I can't drag items into a tray.**  
Either the tray is locked (<i class="fa-solid fa-lock"></i>), or it is a [static tray](Introduction-Basics-Static-Trays) — static trays regenerate from actor data and cannot hold a layout.

**Why are there gaps in the Action tray?**  
Deliberate separators between item types. Not fillable.

**My layout keeps resetting.**  
For NPCs, check **Save Npc Data** ([Item Use](Settings-Item-Use)) — with it off, NPC layouts are never saved. Also note that the **Favorites** tray regenerates whenever favourites change, discarding manual arrangement; use the **Custom** tray for a permanent row.

**How do I start over?**  
Right-click the portrait. **Reset Tray Data** clears layouts; **Reset Data** clears layouts and [Tray Configuration](Tray-Configuration).

**Can I put macros on the tray?**  
Yes — drag from the macro directory onto any custom tray slot. Right-clicking the portrait has a *Macro Directory* shortcut.

## Rolling

**How do I roll with advantage?**  
Hold **Alt** while clicking (**Ctrl** for disadvantage). Works on attacks, skills, saves, ability checks, and death saves. The tray flashes green or red to confirm.

**How do I skip the roll dialog?**  
The <i class="fa-solid fa-forward"></i> **Fast Forward** button. Per-item overrides are in [Item Configuration](Item-Configuration).

**How do I cast without spending a slot?**  
Untick **Use Slot** in the spell level tray, or in the target tray while targeting. Rituals cast from the Rituals tray never spend a slot.

**How do I up-cast?**  
Click the spell on the level tray you want to cast it at — a Level 1 spell shown on the Level 3 tray casts at 3rd. Or use the spell level tray prompt with Fast Forward off.

**It rolled once instead of once per target.**  
Either **Roll Individual Attacks** is off for that item, or the item **requires concentration** — concentration spells always roll once, by design.

**Nothing happened when I clicked a passive item.**  
Passive items open their sheet rather than rolling. That is the intended behaviour.

## Targeting

**Targeting never starts.**  
The target count resolved to zero, or the [Target Helper](Introduction-Target-Helper) is off — on the tray, or for that item. See [Targeting Logic](Item-Configuration-Targeting-Logic).

**How do I cancel targeting?**  
Right-click empty canvas, or right-click with no targets picked. Right-clicking a token removes the last target.

**Other players can't see my lines.**  
They need **Receive Target Lines** on; you need **Send Target Lines** on. Both are per-client under [Targeting & Range](Settings-Targeting-And-Range) and both require a reload.

**The lines are laggy.**  
Lower **Target Line Poll Rate** for smoother lines at the cost of traffic, or raise it if the network is the problem. It is a world setting.

**Can I stop the targeting chat messages?**  
**Enable Targeting Chat Message** — world setting, GM only. Note they delete themselves when targeting resolves.

## Appearance

**The theme is wrong for my character.**  
Set **Tray Theme** in [Tray Config](Tray-Configuration-Theme) for that actor. Auto Theme uses the *highest-level* class, which multiclass characters sometimes disagree with.

**My portrait is badly cropped.**  
[Tray Config → Appearance](Tray-Configuration-Portrait-Scale). All four controls preview live as you drag.

**Can I keep the system's condition icons?**  
Turn off **Custom Condition Icons** ([Appearance](Settings-Appearance)). Requires a reload.

## Combat

**The turn countdown differs between me and the GM.**  
Expected. GMs count every combatant including hidden and defeated ones; players count only what they can see. See [Combat Turn Tracker](Introduction-Basics-Combat-Turn-Tracker).

**Does the tray stop me overspending actions?**  
No. It tracks and displays; it does not enforce.

**What do the `+` and `−` buttons do?**  
Elevation by default. With **Quick Elevation Change** off, they add and remove rows instead.

**How do I roll a bare die?**  
Click the die at the right of the tray; right-click it to change type. It is replaced by the turn tracker during combat — see [Quick Dice Button](Introduction-Basics-Quick-Dice-Button).

## NPCs

**Multiattack isn't grouping.**  
The description wording did not match a recognised pattern, or the item names in the text differ from the actual item names. See [Multiattack](GM-Features-Multiattack).

**How do I keep flags off my NPCs?**  
Turn off **Save Npc Data** ([Item Use](Settings-Item-Use)). Trays regenerate every time and nothing is written.

**Do unlinked tokens share a layout?**  
No. Each token keeps its own.

## Other modules

**Something conflicts.**  
Start with [Compatibility](Compatibility). If it involves the cursor, turn off **Custom Targeting Cursors** first. libWrapper reports conflicts itself — check its notification.

**Does it work with Midi-QOL?**  
Yes, including advantage passthrough and workflow waits. The on-tray reaction prompt hooks Midi internals and can be turned off if a Midi update breaks it.

**Can I use it with a non-dnd5e system?**  
No. It reads dnd5e's Item and Activity data models directly.

## Still stuck?

Open an issue on the [issue tracker](https://github.com/Blyndone/Auto-Action-Tray/issues) with your Foundry and dnd5e versions, the module list, and console output (F12) — the module prefixes its logs with `AAT |`.
