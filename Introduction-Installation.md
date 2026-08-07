# Installation

## Requirements

| Requirement | Version | Notes |
| --- | --- | --- |
| Foundry VTT | v13 (13.302 – 13.999) | |
| Game System | `dnd5e` 3.3.0 – 5.x | The module reads dnd5e's own Item and Activity data models |
| [libWrapper](https://foundryvtt.com/packages/lib-wrapper) | required | Used to wrap token click / cursor behaviour |
| [socketlib](https://foundryvtt.com/packages/socketlib) | required | Used to broadcast target lines and template boundaries |
| [Midi-QOL](https://foundryvtt.com/packages/midi-qol) | optional | Enables the on-tray Reaction Prompt |

Both required modules must be **installed and active**. If either is missing, the GM gets an error notification on startup and the tray will not function.

## Install via manifest URL (recommended)

1. In Foundry's setup screen, go to **Add-on Modules → Install Module**.
2. Paste this into the *Manifest URL* field:

```
https://github.com/Blyndone/Auto-Action-Tray/releases/latest/download/module.json
```

3. Click **Install**.

## Manual install

1. Download `module.zip` from the [latest release](https://github.com/Blyndone/Auto-Action-Tray/releases/latest).
2. Extract it into `FoundryVTT/Data/modules/` so that the module ends up at `FoundryVTT/Data/modules/auto-action-tray/`.
3. Restart Foundry.

## Enabling it

1. Launch a world running the **dnd5e** system.
2. Open **Game Settings → Manage Modules**.
3. Enable **Auto Action Tray**, **libWrapper**, and **socketlib**.
4. Save. The world reloads.

The core macro hotbar is hidden automatically once the tray loads. You do not need to disable it yourself.

## First run

1. Select a token. The tray fills with that actor's items.
2. Hover a few items to see the [tooltips](Introduction-Basics-Tooltips).
3. Run **Auto Action Tray Tour** from Foundry's *Tours* sidebar (17 steps) for a guided walkthrough.
4. Open **Game Settings → Configure Settings → Auto Action Tray → Configure Settings** and set [Scale](Settings-General) to taste — it defaults to `0.6`.

> **Scale, row count, and column count require a world reload to take effect.** Most other settings apply immediately. See [Settings](Settings) for which is which.

## Per-client vs per-world

Almost every setting is **client-scoped** — each player configures their own tray, and nothing you change affects anyone else. Only four settings are world-scoped and GM-only:

- Enable Targeting Chat Message
- Target Line Poll Rate
- Save Npc Data

See [Settings](Settings) for the full breakdown.
