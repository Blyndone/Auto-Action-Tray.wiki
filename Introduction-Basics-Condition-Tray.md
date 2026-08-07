# Condition Tray

![Condition](https://github.com/user-attachments/assets/d13365ef-0867-44cd-bf55-42d32a2bf96e)

Click the <i class="fa-solid fa-flask-round-potion"></i> button (left of the turn ring) to slide the condition tray in over the center tray. Click it again to close.

Each condition is a toggle: click to apply it to the current actor, click again to remove it. Active conditions are highlighted. Hovering one shows the condition's rules text, pulled from the dnd5e compendium and enriched, so links and rolls inside it work.

## Standard conditions

Blinded, Charmed, Deafened, Exhaustion, Frightened, Grappled, Incapacitated, Invisible, Paralyzed, Petrified, Poisoned, Prone, Restrained, Stunned, Unconscious, Dead.

These map onto the system's own status effects — toggling one here is identical to toggling it on the token HUD, and other modules see it normally.

## Extra markers

Four entries are not dnd5e conditions. The module tracks them itself as plain Active Effects, so they show up on the token and in the effect tray, but carry no mechanical automation:

| Marker | Duration | Notes |
| --- | --- | --- |
| **Concentrating** | until removed | Also shown on the portrait with an animated border and a one-click `✕` |
| **Held Action** | 1 round (6 s) | Expires on its own at the end of the round |
| **Advantage** | until removed | A visual reminder — it does not modify rolls |
| **Disadvantage** | until removed | Likewise |

> Advantage and Disadvantage markers are notes for the table, not automation. To actually roll with advantage, hold **Alt** (or **Ctrl** for disadvantage) when you click.

## Concentration

Toggling **Concentrating** here creates or deletes the concentration effect directly. When the actor is concentrating on a spell cast through the tray, the portrait shows that spell's icon with its tooltip and a cancel button — that is usually the easier way to drop it.

If you cast a second concentration spell, the tray asks first:

> *You are about to cast **Bless**. This will end concentration on **Bane**. Do you wish to proceed?*

Turn that prompt off with **Prompt Concentration Overwrite** under [Item Use](Settings-Item-Use).

## Custom icons

The module ships its own artwork for every condition. With **Custom Condition Icons** enabled ([Appearance](Settings-Appearance)), these replace the system icons **everywhere** — token HUD, effect lists, the Bloodied and Concentrating markers — not just inside the tray.

Turn the setting off to keep the dnd5e defaults. It requires a world reload either way.

## Where else conditions show up

- **Effect tray** — above the main tray, listing every applied effect with its duration and enriched description. Right-click one to remove it (with a confirmation).
- **Token HUD** — normal Foundry behaviour, using the module's icons if enabled.
