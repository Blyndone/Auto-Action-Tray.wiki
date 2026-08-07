# Item Configuration — Targeting Logic

The exact order of decisions the tray makes between you clicking an item and the roll landing. Worth reading if an item is not doing what you expect.

## The full sequence

**1. Resolve the activity**

- An activity was clicked directly → use it.
- The item has **one activity or fewer**, or Fast Forward applies → use the **default activity**.
- Otherwise → open the **activity tray** and wait for a pick. Cancelling here aborts everything.

Fast Forward here means: the item's *Always Fast Forward* is `always`; or it is `default` and the tray's Fast Forward button is on. `never` forces the prompt.

**2. Resolve the spell level**

Only for spells that are level 1+, **scaled** (consume slots), not cast from the Rituals tray, and not fast-forwarded.

→ Open the **spell level tray**. You pick a slot level and, optionally, untick **Use Slot** to cast without spending one. Cancelling aborts.

Pact spells resolve straight to the pact slot. Cantrips and non-scaled spells skip this entirely.

**3. Concentration check**

If the item requires concentration, the actor is already concentrating, and **Prompt Concentration Overwrite** is on → ask for confirmation. Declining aborts before anything is spent.

**4. Resolve the target count**

In order:

1. The item's **Number of Targets**, if set and *Use Default Target Count* is off
2. The **target count for the exact spell level** being cast, for scaled spells
3. The **activity's own target count**

**5. Decide whether to run the Target Helper**

All of these must be true:

- The tray's **Target Helper** toggle is on
- The resolved target count is **greater than zero**
- The item's **Enable Target Helper** is on — or the item has no config, in which case the tray toggle applies

If any fails, targeting is skipped and the item fires immediately.

**6. Collect targets**

The canvas tool is forced to *Select*, the cursor becomes a crosshair, and you pick targets. When the count is reached the tray pauses briefly, then continues. Cancelling aborts.

**7. Check the slot**

If a slot is being spent and the actor has none of that level left → error, and the use is aborted. Nothing is consumed.

**8. Consume the action economy**

The activity's activation cost is deducted from the [turn tracker](Introduction-Basics-Combat-Turn-Tracker) — but only if it is currently your turn.

**9. Fire**

Two paths:

**Individual rolls** — used when targets were collected, *Roll Individual Attacks* is on (or unset), and the item does **not** require concentration. The item is used once per target, waiting between uses for Midi-QOL / Automated Animations / Sequencer plus the **Multi Item Use Delay**. The spell slot is spent on the **first** use only.

**Single roll** — everything else. One use, and the floating name/icon notification is shown above your token for the duration.

---

## Common outcomes explained

| Symptom | Why |
| --- | --- |
| Targeting never starts | Target count resolved to 0 — check the activity's target data, or set *Number of Targets* |
| Asks for one target when it should ask for several | The activity data says one. Set *Number of Targets* |
| Rolls once for all targets | *Roll Individual Attacks* is off, or **the item requires concentration** — concentration always rolls once |
| Never prompts for a spell level | The spell is not scaled (it has limited uses, or is innate / at-will), or Fast Forward is on |
| Prompts for level despite Fast Forward | The item's *Always Fast Forward* is set to `never` |
| Spell slot spent when it should not be | *Use Slot* was left ticked in the spell level tray. Rituals never spend a slot regardless |
| Cast from Rituals used a slot | It should not — rituals bypass slot consumption entirely. Check the spell was cast from the Rituals tray |
| Different target count at different spell levels | Correct — the count is read per spell level, so an up-cast Scorching Ray asks for more |

## Range, and what it does not do

The range shown on the line and boundary comes from the activity, falling back to the item: explicit range → reach → *touch* (5 ft) → *self* (no check).

Range is **advisory**. An out-of-range line is drawn differently, but nothing stops you targeting anyway. The tray tells you; it does not enforce.
