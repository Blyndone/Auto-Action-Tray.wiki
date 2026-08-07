# Tray Configuration

Opened with the <i class="fa-solid fa-gear"></i> **Tray Config** button. Everything here is saved **per actor**, so each character can look and behave differently.

![Tray Configuration Options](https://github.com/user-attachments/assets/46e4d336-d41e-4712-979d-34dd7735a9e8)

The dialog has three tabs:

| Tab | Covers |
| --- | --- |
| <i class="fa-solid fa-palette"></i> **Appearance** | Theme, targeting colour, portrait framing — [Theme](Tray-Configuration-Theme), [Portrait Scale](Tray-Configuration-Portrait-Scale) |
| <i class="fa-solid fa-sliders"></i> **Behavior** | Auto add items, skill selection — [Misc Tray Options](Tray-Configuration-Misc-Tray-Options) |
| <i class="fa-solid fa-layer-group"></i> **Custom Trays** | Resource-based static trays — [Custom Static Trays](Introduction-Advanced-Custom-Static-Trays) |

## Live preview

The four portrait controls — **Image Type**, **Image Scale**, **X Offset**, **Y Offset** — update the tray **as you drag**, so you can frame the portrait against the real thing. Clicking **Cancel** reverts them.

Everything else applies on **Accept**.

## What is saved where

| Setting | Stored |
| --- | --- |
| Everything in this dialog | Actor flag `auto-action-tray.config` |
| The state of the [tray config buttons](Tray-Config-Buttons) | Same flag |
| Per-actor row count (`+` / `−` buttons) | Same flag |
| Tray layouts, quick slots, stacked positions | Actor flag `auto-action-tray.data` |

Right-click the portrait → **Reset Data** clears both. **Reset Tray Data** clears only the layout.

## All options

**Appearance**

| Option | Description |
| --- | --- |
| Tray Theme | Override the theme for this actor only |
| Target Line and Range Boundary Color | Colour of this actor's target lines and range overlay |
| Select Character Image Type | Show the actor portrait or the token image |
| Image Scale | Resize the character image (0.1 – 5) |
| Image X Offset | Shift horizontally (−500 – 500) |
| Image Y Offset | Shift vertically (−1000 – 1000) |
| Health Indicator | Show the red missing-health ring around the portrait |

**Behavior**

| Option | Description |
| --- | --- |
| Auto Add Items | Automatically place newly created items into the tray |
| Class Skills | Use the class-specific skill set on page 1 of the skill tray |
| Override Skills | Manually pick which skills appear, ahead of the class defaults |

**Custom Trays**

| Option | Description |
| --- | --- |
| Additional Custom Static Tray | Name an item with limited uses to generate a static tray keyed to that resource |
| Clear Custom Static Trays | Remove previously added custom static trays |

## Not to be confused with

- **[Settings](Settings)** — client-wide preferences (scale, themes, target lines). Apply to every actor.
- **[Item Configuration](Item-Configuration)** — per-item behaviour (targeting, fast forward). Stored on the item.
