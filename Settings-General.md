# Settings — General

<i class="fa-solid fa-house"></i> The first tab of **Game Settings → Configure Settings → Auto Action Tray → Configure Settings**. All settings on this tab are **client-scoped**.

---

## Hotbar

**Enabled** *(Default: On — requires reload)*  
Turns the whole module on or off for your client. With it off, Foundry's normal macro hotbar comes back and no tray is created. Other players are unaffected.

**Scale** *(Default: 0.6 — range 0.2 to 1.5, step 0.05 — requires reload)*  
Overall size of the tray. `0.6` suits a 1080p display; go higher on a 1440p or 4K screen, lower if the tray crowds your canvas.

Scale affects the whole tray uniformly — icons, portrait, skill buttons, and the turn ring all shrink and grow together.

**Background Opacity** *(Default: 0.85 — range 0 to 1, step 0.05)*  
How opaque the tray's backing panel is. Applies **immediately** as you drag the slider, so you can dial it in against your actual map. At `0` the panel disappears and only the icons remain.

**Quick Elevation Change** *(Default: On)*  
Controls what the `+` and `−` buttons beside the portrait do:

- **On** — raise / lower the selected token's elevation by 5 ft per click.
- **Off** — add or remove a row of item slots (between 3 and 6). The per-actor row count is saved.

The buttons' tooltips update to match the mode.

---

## Grid

**Number of Rows** *(Default: 3 — range 2 to 5 — requires reload)*  
How many rows of item slots each tray has. More rows means a taller tray and more visible items.

An individual actor can override this with the `+` / `−` buttons when *Quick Elevation Change* is off; that override is stored in the actor's [Tray Configuration](Tray-Configuration).

**Number of Columns** *(Default: 15 — range 10 to 30 — requires reload)*  
How many columns wide each tray is. Total slots per tray is roughly rows × columns.

Wide trays and high scale together can push the tray past the edge of the screen — if it clips, lower one or the other.

---

## Sizing guidance

| Screen | Suggested Scale | Rows × Columns |
| --- | --- | --- |
| 1920×1080 | 0.5 – 0.6 | 3 × 15 |
| 2560×1440 | 0.7 – 0.8 | 3 × 18 |
| 3840×2160 | 0.9 – 1.1 | 4 × 20 |
| Small laptop | 0.4 – 0.5 | 2 × 12 |

Changing rows or columns **rebuilds every tray**, and slot positions shift as a result. Saved custom tray layouts are stored by index, so it is worth settling on a grid size before you invest time arranging trays.
