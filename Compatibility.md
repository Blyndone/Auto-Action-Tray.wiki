# Compatibility

## Requirements

| | |
| --- | --- |
| **Foundry VTT** | v13 (13.302 – 13.999) |
| **Game System** | `dnd5e` 3.3.0 – 5.x |
| **Required modules** | [libWrapper](https://foundryvtt.com/packages/lib-wrapper), [socketlib](https://foundryvtt.com/packages/socketlib) |

Both required modules must be installed and active. If either is missing you get an error notification as GM, and the tray will not function.

## What the module wraps

Auto Action Tray uses libWrapper in `MIXED` mode on these core methods:

| Wrapped | Why |
| --- | --- |
| `Token#_onClickLeft` | Intercept token clicks during targeting |
| `Token#_onClickLeft2` | Intercept double-clicks during targeting |
| `Token#_onClickRight` | Remove the last target / cancel targeting |
| `Token#_canControl` | Allow targeting tokens you do not control |
| `TokenLayer#_onClickRight` | Cancel targeting from empty canvas |
| `PIXI.EventSystem#setCursor` | Crosshair cursor while targeting |

The cursor wrapper is **unregistered entirely** when **Custom Targeting Cursors** is off ([Appearance](Settings-Appearance)) — so disabling that setting removes the wrapper rather than merely skipping it.

It also **hides the core macro hotbar** on load.

## Known conflict areas

| Kind of module | Symptom | Try |
| --- | --- | --- |
| **Replaces the hotbar** | Two bars, or a fight over screen space | Disable one of them |
| **Overrides token click / selection** | Targeting does not register clicks, or selection misbehaves | Check libWrapper's conflict report |
| **Swaps the canvas cursor** | Cursor flickers or stays wrong | Turn off **Custom Targeting Cursors** first |
| **Replaces condition icons** | Icons fight over `CONFIG.statusEffects` | Turn off **Custom Condition Icons** |
| **Modifies activity use** | Items roll oddly or twice | See the module-specific notes below |

libWrapper reports conflicts itself. If something misbehaves after adding a module, check its conflict notification — that is usually a faster diagnosis than guesswork.

## Modules known to work with it

**[Midi-QOL](https://foundryvtt.com/packages/midi-qol)** — supported and integrated.

- Advantage and disadvantage from Alt / Ctrl are passed through as `midiOptions`.
- When firing an item once per target, the tray waits for `midi-qol.RollComplete` between uses.
- The **Reaction Prompt** replaces Midi's reaction popup with an on-tray prompt — see [Experimental](Settings-Experimental). This hooks Midi's internal `ReactionDialog`, which is **not a public API**, so it may break with future Midi releases. It checks the dialog's shape and falls back to the native popup if it does not match. Turn the setting off if reactions misbehave after a Midi update.

**[Automated Animations](https://foundryvtt.com/packages/autoanimations)** — the tray waits for `aa.animationEnd` between repeated uses, so animations do not stack on top of each other.

**[Sequencer](https://foundryvtt.com/packages/sequencer)** — likewise, waits for `endedSequencerEffect`.

For all three, a module that is not installed is treated as already complete, and a safety timeout releases the wait if a hook never fires. Per-item control over that timeout is in [Item Configuration](Item-Configuration).

## Performance

The tray does most of its work when you select a token. Costs scale with the number of items on the actor.

Things that help on a busy table:

| Lever | Where |
| --- | --- |
| Raise **Target Line Poll Rate** | [Targeting & Range](Settings-Targeting-And-Range) *(world)* |
| Turn off **Enable Range Hover** | [Targeting & Range](Settings-Targeting-And-Range) |
| Turn off **Quick Attack Automation** | [Experimental](Settings-Experimental) |
| Lower **Quick Action Depth** | [Experimental](Settings-Experimental) |
| Leave **Unbounded Pathfinding Depth** off | [Experimental](Settings-Experimental) |

Tooltip damage calculations and description enrichment are deferred until first use, so a large spell list does not slow down tray setup.

## Reporting a conflict

Open an issue on the [issue tracker](https://github.com/Blyndone/Auto-Action-Tray/issues) with:

- Foundry version and dnd5e version
- The conflicting module and its version
- Any libWrapper conflict notification
- Console output (F12) — the module logs its errors prefixed with `AAT |`
