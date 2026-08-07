# Tray Configuration — Misc Tray Options

The **Behavior** tab of [Tray Configuration](Tray-Configuration), plus the per-actor states that live outside the dialog.

---

## Tray Behavior

**Auto Add Items** *(Default: On)*  
Automatically place newly created items into the appropriate [custom tray](Introduction-Basics-Custom-Trays).

With it on, adding a potion to the character sheet drops it into the Items tray, a new feat into Features, and so on — see [Automatic Item Recognition](Introduction-Advanced-Automatic-Item-Recognition) for the full routing table.

Turn it off if you have curated your trays carefully and do not want loot appearing in them. Items still show up in the [static trays](Introduction-Basics-Static-Trays) either way — those are always regenerated.

> Spells are never auto-added to custom trays. They appear in their spell level tray automatically instead.

**Class Skills** *(Default: On)*  
Show the class-specific skill set on page 1 of the [Skill Tray](Introduction-Basics-Skill-Tray), based on the actor's highest-level class.

With it off, a fixed default set is used: Acrobatics, History, Medicine, Nature, Sleight of Hand, Survival.

---

## Skills

**Override Skills**  
A multi-select of all eighteen skills. Anything you pick here goes on page 1 of the skill tray **ahead of** the class skills, which then fill the remaining slots up to six.

Pick six and you have taken complete control of the page. Pick two and you get those two plus the first four class skills.

Skills not on page 1 are on page 2 — click <i class="fa-solid fa-rotate-reverse"></i> **Swap Skill Tray** to reach them. Nothing is ever hidden, only reordered.

---

## Per-actor states set outside this dialog

These are saved with the rest of the actor's config, but toggled from the tray itself:

| State | Set from | Default |
| --- | --- | --- |
| **Fast Forward** | <i class="fa-solid fa-forward"></i> [Tray Config Button](Tray-Config-Buttons) | On |
| **Target Helper** | <i class="fa-solid fa-bullseye"></i> Tray Config Button | On |
| **Range Boundary** | <i class="fa-solid fa-square-dashed"></i> Tray Config Button | From *Default Range Boundary* setting |
| **Locked** | <i class="fa-solid fa-lock"></i> Tray Config Button | Off |
| **Skill tray page** | <i class="fa-solid fa-rotate-reverse"></i> Swap Skill Tray | Page 1 |
| **Row count** | `+` / `−` buttons, when *Quick Elevation Change* is off | From the *Number of Rows* setting |
| **Quick slot weapons** | Dragging onto the melee / ranged slots | Auto-detected from equipped weapons |
| **Armed quick slot** | Right-clicking a quick slot, with Quick Attack Automation on | None |
| **Stacked tray divider positions** | Dragging the dividers | Evenly spaced |

## Resetting

Right-click the character portrait:

- **Reset Tray Data** — clears layouts, quick slots, and stacked positions. Behavior settings survive.
- **Reset Data** — clears both layout *and* everything on this page.
