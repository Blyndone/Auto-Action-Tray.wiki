# Settings — Experimental

<i class="fa-solid fa-flask"></i> All settings on this tab are **client-scoped**.

> ⚠️ These features are under active development. They may change, misbehave, or depend on another module's internals. Everything here is safe to leave off.

---

## Quick Attack Automation

**Quick Attack Automation** *(Default: Off — requires reload)*

Turns the [quick slots](Introduction-Basics) into one-click move-and-attack. When armed, hovering an enemy token paths your token toward it and attacks in a single action.

### Using it

1. Enable the setting and reload.
2. **Right-click** the melee quick slot (slot 1) or the ranged quick slot (slot 2) to arm it. The armed slot is highlighted.
3. Hover an enemy token. A ghost token shows where you would end up.
4. The action fires from there.

Several conditions must all hold for it to trigger:

- A quick slot is armed and holds an item
- You are **in combat** and it is **your turn**
- The hovered token has a **different disposition** to yours
- You are not already targeting or picking an activity
- The tray is not showing the activity, spell level, or target-helper tray

If any of those fail, hovering does nothing and the quick slot behaves normally.

Right-click the slot again to disarm it. The armed slot is saved per actor.

**Unbounded Pathfinding Depth** *(Default: Off — requires reload)*  
By default the pathfinding search is bounded by the actor's walking speed — it will not plan a move you could not make. With this on, that bound is removed and only *Quick Action Depth* limits the search.

Leave this off unless you specifically want to path further than your movement allows. It makes the search substantially more expensive.

**Quick Action Depth** *(Default: 6 — range 1 to 50 — requires reload)*  
Maximum search distance in grid squares. Larger values search more of the map and cost more per hover.

`6` covers a typical 30 ft move. Values above roughly 15 are noticeably slow on large scenes.

### Caveats

- Pathfinding runs on **hover**, throttled to the [Target Line Poll Rate](Settings-Targeting-And-Range). On a big scene with a high depth this can be felt.
- It does not model difficult terrain, opportunity attacks, or reactions.
- Token control is temporarily overridden while an action is in flight.

---

## Midi-QOL Reactions

**Intercept Midi-QOL Reaction Prompts** *(Default: On — requires reload)*

Replaces Midi-QOL's reaction popup with a prompt rendered on the tray, complete with a countdown ring showing the time remaining. Pick a reaction to use it, or decline to pass.

The prompt only appears when the reaction belongs to **the actor currently shown in your tray**. Reactions for any other actor fall through to Midi's own popup.

With Midi-QOL not installed or not active, this setting does nothing.

> This hooks Midi-QOL's internal `ReactionDialog`, which is **not a public API**. It may break with future Midi-QOL releases. The interception checks the dialog's shape first and bails out to the native popup if it does not look right, so a breaking change should degrade rather than fail hard. If reaction prompts start behaving oddly after a Midi update, turn this off.
