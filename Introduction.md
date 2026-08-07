# Introduction

Auto Action Tray is an action bar and character HUD for Foundry VTT running the **dnd5e** system. It hides Foundry's macro hotbar and replaces it with a tray that reads the selected actor and lays out everything they can do.

## What it does

- **Sorts your character automatically.** Weapons, features, spells, consumables, and passives are pulled off the actor and dropped into categorised trays without any setup. See [Automatic Item Recognition](Introduction-Advanced-Automatic-Item-Recognition).
- **Separates layout you control from layout it controls.** [Custom Trays](Introduction-Basics-Custom-Trays) are yours to rearrange and remember their layout per actor. [Static Trays](Introduction-Basics-Static-Trays) are regenerated from the actor's data every time and always reflect the truth.
- **Puts skills, saves, and conditions one click away.** See [Skill Tray](Introduction-Basics-Skill-Tray) and [Condition Tray](Introduction-Basics-Condition-Tray).
- **Shows real numbers before you commit.** Tooltips carry the damage range, save DC, range, and activation cost of the exact activity and spell level you are about to use. See [Tooltips](Introduction-Basics-Tooltips).
- **Makes targeting visible to the table.** The [Target Helper](Introduction-Target-Helper) draws a line from your token to each target, broadcasts it to other players, and can post a live chat message as you pick.
- **Themes itself.** 24 themes, applied automatically from the actor's class or creature type. See [Theme](Tray-Configuration-Theme).

## The layout

The tray is built from five regions, left to right:

| Region | Contains |
| --- | --- |
| **Character** | Portrait, HP, concentration marker, death save arc, `+` / `−` buttons |
| **Equipment & Utility** | Melee and ranged quick slots, plus the six [tray config buttons](Tray-Config-Buttons) |
| **Center Tray** | The active tray — items, activities, spell levels, conditions, targeting |
| **Skills & Saves** | Six skills and six saving throws, pageable |
| **Turn** | Initiative ring, End Turn / next-turn counter, [quick dice](Introduction-Basics-Quick-Dice-Button), skill-page swap, condition tray toggle |

Above the tray, the **effect tray** lists the actor's active effects with enriched tooltips.

## Selecting an actor

Selecting a token loads that actor into the tray. Players with no token selected fall back to their assigned character. Vehicle and group actors are ignored.

The GM starts with the tray minimised; it appears the first time a token is controlled.

Right-clicking a token — or right-clicking empty canvas — cancels an in-progress targeting action.

## Next steps

- [Installation](Introduction-Installation)
- [Basics](Introduction-Basics) — every control, one by one
- [Advanced](Introduction-Advanced) — how sorting and tray persistence actually work
