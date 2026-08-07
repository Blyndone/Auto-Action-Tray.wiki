# Target Helper

![fireBolt](https://github.com/user-attachments/assets/367f93d1-95f1-4424-a383-9390a30da3e0)

The Target Helper turns targeting into a guided step: after you use an item, you click targets on the canvas and a line is drawn from your token to each one. Other players see those lines too.

Toggle it with the <i class="fa-solid fa-bullseye"></i> button — see [Tray Config Buttons](Tray-Config-Buttons).

## The workflow

1. **Use an item.** Activity and spell level are resolved first, so by the time targeting starts the tray knows the exact range and target count.
2. **The tray switches to the target tray** and the cursor becomes a crosshair. The canvas tool is forced to *Select*.
3. **Click tokens** to target them. Each click draws a line and targets the token in Foundry.
4. **Right-click** a token, or empty canvas, to remove the last target.
5. When the count is reached, the tray **pauses briefly** so you can see the completed picture, then fires the item.

While targeting, the line tracks your cursor and changes appearance to show whether the cursor is **in range** of the item.

## The target tray

Three controls sit on the tray while you are picking:

| Control | Action |
| --- | --- |
| <i class="fa-solid fa-square-plus"></i> | Increase the required target count |
| <i class="fa-solid fa-square-minus"></i> | Decrease it — if that brings the requirement down to what you have already picked, targeting confirms immediately |
| <i class="fa-solid fa-square-check"></i> | Confirm now with the targets you have |

For scaled spells above level 0, a **Use Slot** checkbox lets you fire without spending the slot.

## Target count

The number of targets is resolved in this order:

1. **Number of Targets** on the item, if set and *Use Default Target Count* is off — see [Item Configuration](Item-Configuration).
2. The target count for the **exact spell level being cast**, for scaled spells.
3. The activity's own target count.

If the count comes out as zero, targeting is skipped and the item fires immediately.

## One roll or many

Once targets are picked, the item is used one of two ways:

**Individual rolls** *(default)* — the item is used once per target, with each target set in turn. Between uses the tray waits for Midi-QOL's workflow, Automated Animations, and Sequencer to finish (whichever are installed), then pauses for **Multi Item Use Delay**. This is what you want for a multiattack or a Scorching Ray.

**One roll for all** — a single use covering all targets. Used when:

- **Roll Individual Attacks** is off for the item, or
- the item **requires concentration** — concentration spells always roll once.

## Range boundary

![Rays](https://github.com/user-attachments/assets/5d9588b6-8e20-4ac6-886e-181c4bca3fd2)

Range is drawn on the canvas as a boundary around your token while targeting, and the line itself indicates in-range vs out-of-range. Range comes from the activity, falling back to the item; *touch* counts as 5 ft and *self* disables the check.

Separately, the <i class="fa-solid fa-square-dashed"></i> **Range Boundary** button draws the same boundary when you merely **hover** an item, before committing to anything.

When an activity places a measured template, its boundary is drawn too, and updated as you move the template.

## What other players see

With **Send Target Lines** on, your lines are broadcast over socketlib as *phantom lines*, and clients with **Receive Target Lines** on draw them. Each line carries your item's name, icon, and spell level, so the table can see what is coming.

Broadcast frequency is the world setting **Target Line Poll Rate** (default 50 ms). Both send and receive are per-client — you can watch everyone else's lines without sending your own.

Colour comes from the actor's [targeting colour](Tray-Configuration-Theme), which by default follows the active theme.

## Targeting chat message

With **Enable Targeting Chat Message** on (world setting, default on), a live chat message appears while you target:

> **Aldric** is casting **Scorching Ray**
> ▓▓▓▓▓▓▓░░░ 2 / 3 targets selected
> — Goblin, Goblin Boss

It updates as you pick and is **deleted** once targeting confirms or cancels. It leaves no trace in the log.

## Item use notification

When an item is used **without** targeting, the name and icon still float above your token — and are broadcast to other players. Controlled by **Enable Use Item Name** / **Enable Use Item Icon** and their size settings under [Item Use](Settings-Item-Use).

## Cancelling

| Action | Effect |
| --- | --- |
| Right-click a token or empty canvas | Removes the last target |
| Right-click with no targets picked | Cancels the whole action |
| Cancel button on the tray | Cancels |

Cancelling ends the item use entirely — no roll, no slot spent, and the chat message is removed.

## Per-item overrides

Any item can opt out of, or into, the helper independently of the tray toggle. See [Item Configuration](Item-Configuration) and [Targeting Logic](Item-Configuration-Targeting-Logic).

## Settings

| Setting | Where |
| --- | --- |
| Enable Range Hover | [Targeting & Range](Settings-Targeting-And-Range) |
| Default Range Boundary | [Targeting & Range](Settings-Targeting-And-Range) |
| Enable Range Boundary | [Targeting & Range](Settings-Targeting-And-Range) |
| Send / Receive Target Lines | [Targeting & Range](Settings-Targeting-And-Range) |
| Enable Targeting Chat Message | [Targeting & Range](Settings-Targeting-And-Range) *(world)* |
| Target Line Poll Rate | [Targeting & Range](Settings-Targeting-And-Range) *(world)* |
| Custom Targeting Cursors | [Appearance](Settings-Appearance) |
| Multi Item Use Delay | [Item Use](Settings-Item-Use) |
