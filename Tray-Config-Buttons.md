# Tray Config Buttons

![image](https://github.com/user-attachments/assets/1897c2de-d932-4988-99dc-7e5c4d15fa56)

Six small buttons sit to the right of the [quick slots](Introduction-Basics). Buttons that hold a state light up when active, and every one of those states is **saved per actor** — so a character can have Fast Forward on while another has it off.

---

**Fast Forward** — <i class="fa-solid fa-forward"></i>

Skips both the activity selection prompt and the spell slot selection prompt. The tray uses the item's first activity and its default spell level, and rolls without the dnd5e configuration dialog.

Useful for common actions you never need to configure. Individual items can override this either way — see [Always Fast Forward](Item-Configuration).

Fast Forward also controls whether skill, save, and death save rolls skip their roll dialog.

---

**Target Helper** — <i class="fa-solid fa-bullseye"></i>

Enables targeting immediately after using an item, letting you select targets interactively on the canvas. Targeting behaviour follows this precedence:

1. The item's individual targeting configuration ([Item Configuration](Item-Configuration))
2. Any hardcoded overrides
3. The default target count derived from the item's data

See [Target Helper](Introduction-Target-Helper) for the full workflow.

---

**Tray Config** — <i class="fa-solid fa-gear"></i>

Opens the per-actor [Tray Configuration](Tray-Configuration) dialog: theme, targeting colour, portrait position and scale, skill selection, and custom static trays.

---

**Range Boundary** — <i class="fa-solid fa-square-dashed"></i>

When on, hovering an item with a range draws that item's reach on the canvas as a boundary around your token, so you can check positioning before committing.

The starting state for each actor comes from the **Default Range Boundary** setting; the feature as a whole can be turned off with **Enable Range Boundary** ([Targeting & Range](Settings-Targeting-And-Range)).

---

**Minimize** — <i class="fa-solid fa-minimize"></i>

Collapses the tray out of the way. A restore button appears in the lower-left corner of the screen, next to the player list. Click it to bring the tray back.

The tray also minimises itself automatically if the token it is displaying is deleted.

---

**Lock** — <i class="fa-solid fa-lock"></i> / <i class="fa-solid fa-lock-open"></i>

Prevents items in the tray from being dragged, reordered, or removed. Ideal for preserving a layout you have finished arranging. Dropping items *onto* the tray is still blocked while locked, so a stray drag from a character sheet cannot disturb it.
