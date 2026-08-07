# Settings — Targeting & Range

<i class="fa-solid fa-crosshairs"></i> Two of these settings are **world-scoped** and GM-only; the rest are per client.

See [Target Helper](Introduction-Target-Helper) for the feature these configure.

---

## Range

**Enable Range Hover** *(Default: Off)*  
When you hover a token on the canvas, every tray item whose range can reach that token fades in an in-range marker. Move off the token and they fade out.

Distance is measured in grid squares between token origins, converted to feet at 5 ft per square — so it is a quick approximation rather than exact dnd5e range measurement. Items with no range are never highlighted.

**Default Range Boundary** *(Default: On)*  
The starting state of the <i class="fa-solid fa-square-dashed"></i> Range Boundary button for an actor that has never had it set. Each actor then remembers its own state from then on.

**Enable Range Boundary** *(Default: On — requires reload)*  
The master switch for the range boundary overlay. With this off, hovering an item never draws a boundary and the per-actor button does nothing.

---

## Target Lines

**Receive Target Lines** *(Default: On — requires reload)*  
Draw other players' target lines on your canvas. With this off you see nothing from anyone else, including template boundaries they create.

**Send Target Lines** *(Default: On — requires reload)*  
Broadcast your target lines to everyone else. With this off, your targeting is private — you still see your own lines.

These are independent. You can watch without broadcasting, or broadcast without watching.

**Enable Targeting Chat Message** — <b>World setting</b> *(Default: On)*  
Posts a live chat message while a player is picking targets, showing the item, a progress bar, and the target names. The message is **deleted** when targeting confirms or cancels, so it leaves nothing in the log.

Turn it off if your table finds the transient messages distracting.

**Target Line Poll Rate** — <b>World setting</b> *(Default: 50 ms — range 10 to 1000, step 10 — requires reload)*  
How often, in milliseconds, a targeting client broadcasts its line position to everyone else.

- **Lower** = smoother lines, more network traffic.
- **Higher** = choppier lines, less traffic.

Raise this if you have many players and see network pressure during combat. 50 ms is smooth on a LAN; 100–150 ms is a reasonable compromise for a busy remote table.

The same value is reused as the poll rate for [Quick Attack Automation](Settings-Experimental).

---

## What each setting costs

| Setting | Cost when on |
| --- | --- |
| Enable Range Hover | A DOM query per hover, throttled to 100 ms |
| Range Boundary | One canvas graphic while hovering |
| Receive Target Lines | One graphic per incoming line |
| Send Target Lines | One socket message per poll interval, per line |
| Targeting Chat Message | One chat message create + updates per target |

None are expensive individually; **Target Line Poll Rate** is the one worth tuning at a large table.
