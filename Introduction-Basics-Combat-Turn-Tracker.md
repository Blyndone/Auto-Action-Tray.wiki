# Combat Turn Tracker

When the selected actor is in an encounter, the circle at the right of the tray turns into a turn tracker. The ring around it fills as initiative advances toward your turn, and animates each time the turn changes.

## The two states

| State | Shows | Behaviour |
| --- | --- | --- |
| **Your turn** | *End Turn* with an hourglass | Click to advance initiative |
| **Not your turn** | *Next Turn: N Turns* | Counts down as combat moves around the table |

The ring is a progress arc for the same count: empty just after your turn, full as your turn comes back around.

## How the count is worked out

The count differs by role, deliberately:

- **GM** — counts every combatant in the tracker, defeated and hidden included. The GM sees the true initiative order.
- **Players** — count only combatants that are **visible, not hidden, and not defeated**. Hidden monsters do not leak into the player's countdown, and killing something shortens the wait as you would expect.

This means the GM and a player can legitimately show different numbers for the same encounter.

## Action economy tracking

While it is your turn, the tray tracks what you have spent. Using an item consumes the matching resource, and the tray icons dim to show it:

| Resource | Icon | Consumed by |
| --- | --- | --- |
| Action | <i class="fa-solid fa-circle"></i> circle | An action-cost activity |
| Bonus Action | <i class="fa-solid fa-triangle"></i> triangle | A bonus-action activity |
| Spell Slot | square pip | Casting a scaled spell |

A spent resource shows as a depleted icon on its [static tray](Introduction-Basics-Static-Trays) label — see [Spell Symbols](Introduction-Basics-Spell-Symbols).

Hovering an item highlights the resource it will cost, so you can see at a glance whether you can still afford it.

The tracked state is stored on the actor and stamped with the combat, round, and turn it belongs to. It resets automatically when any of those change — so it never leaks across turns, and it survives a page reload mid-turn.

> This is a **tracker, not an enforcer.** Nothing stops you spending an action you have already used. It is there to keep everyone honest, not to block play.

## Ending combat

When the encounter ends, or the actor's combatant is deleted, the tracker resets to zero and the [quick dice button](Introduction-Basics-Quick-Dice-Button) returns.
