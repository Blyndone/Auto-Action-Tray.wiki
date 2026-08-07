# Settings

Auto Action Tray's settings live in their own window, not scattered through Foundry's settings list.

**Game Settings → Configure Settings → Auto Action Tray → Configure Settings**

The window has five tabs:

| Tab | Covers |
| --- | --- |
| <i class="fa-solid fa-house"></i> [General](Settings-General) | Enable, scale, opacity, grid size, elevation buttons |
| <i class="fa-solid fa-palette"></i> [Appearance](Settings-Appearance) | Themes, condition icons, targeting cursors |
| <i class="fa-solid fa-crosshairs"></i> [Targeting & Range](Settings-Targeting-And-Range) | Range hover, range boundary, target lines, targeting chat |
| <i class="fa-solid fa-hand-fist"></i> [Item Use](Settings-Item-Use) | Use notifications, delays, concentration prompt, NPC data |
| <i class="fa-solid fa-flask"></i> [Experimental](Settings-Experimental) | Quick attack automation, pathfinding, Midi-QOL reactions |

Changes are applied on **Accept**, and only settings you actually changed are written.

## Scope

Almost everything is **client-scoped**: each player configures their own tray and affects nobody else. Only three settings are **world-scoped**, editable by the GM and shared by everyone:

| World setting | Tab |
| --- | --- |
| Enable Targeting Chat Message | Targeting & Range |
| Target Line Poll Rate | Targeting & Range |
| Save Npc Data | Item Use |

Non-GMs see world settings greyed out.

## Reload required

Settings marked <b>Reload</b> only take effect after a full world reload (F5). Everything else applies immediately.

## Quick reference

### [General](Settings-General)

| Setting | Default | Reload |
| --- | --- | --- |
| Enabled | On | ✔ |
| Scale | 0.6 | ✔ |
| Background Opacity | 0.85 | |
| Quick Elevation Change | On | |
| Number of Rows | 3 | ✔ |
| Number of Columns | 15 | ✔ |

### [Appearance](Settings-Appearance)

| Setting | Default | Reload |
| --- | --- | --- |
| Auto Theme | On | ✔ |
| Auto Theme Targeting Color | On | |
| Color Theme | Mind Flayer | |
| Custom Condition Icons | On | ✔ |
| Custom Targeting Cursors | On | ✔ |

### [Targeting & Range](Settings-Targeting-And-Range)

| Setting | Default | Reload |
| --- | --- | --- |
| Enable Range Hover | Off | |
| Default Range Boundary | On | |
| Enable Range Boundary | On | ✔ |
| Receive Target Lines | On | ✔ |
| Send Target Lines | On | ✔ |
| Enable Targeting Chat Message *(world)* | On | |
| Target Line Poll Rate *(world)* | 50 ms | ✔ |

### [Item Use](Settings-Item-Use)

| Setting | Default | Reload |
| --- | --- | --- |
| Enable Use Item Name | On | |
| Enable Use Item Icon | On | |
| Use Item Icon Size | 45 | |
| Use Item Text Size | 19 | |
| Multi Item Use Delay | 1000 ms | ✔ |
| Prompt Concentration Overwrite | On | ✔ |
| Save Npc Data *(world)* | On | ✔ |

### [Experimental](Settings-Experimental)

| Setting | Default | Reload |
| --- | --- | --- |
| Quick Attack Automation | Off | ✔ |
| Unbounded Pathfinding Depth | Off | ✔ |
| Quick Action Depth | 6 | ✔ |
| Intercept Midi-QOL Reaction Prompts | On | ✔ |

## Per-actor settings

Settings here are global to your client. Anything that should differ **per character** — theme override, portrait framing, skill selection, custom static trays — lives in [Tray Configuration](Tray-Configuration) instead. Per-item behaviour lives in [Item Configuration](Item-Configuration).
