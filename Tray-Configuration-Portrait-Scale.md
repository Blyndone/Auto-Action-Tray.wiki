# Tray Configuration — Portrait Scale

Found on the **Appearance** tab of [Tray Configuration](Tray-Configuration), under *Character Image*.

Actor portraits are rarely framed for a small circular window — most are full-body art or a wide illustration. These four controls let you crop and position the image so the face sits in the frame.

---

**Select Character Image Type** *(Default: Portrait)*  
Which image to show:

- **Portrait** — the actor's `img`, the artwork on the character sheet.
- **Token** — the prototype token's texture.

**Changing this resets scale and both offsets to their defaults**, since framing for a portrait rarely suits a token and vice versa.

**Image Scale** *(Default: 1 — range 0.1 to 5, step 0.1)*  
Zooms the image inside the frame. Values above 1 crop in; below 1 zoom out.

**Image X Offset** *(Default: 0 — range −500 to 500, step 5)*  
Shifts the image horizontally. Positive moves right.

**Image Y Offset** *(Default: 0 — range −1000 to 1000, step 5)*  
Shifts the image vertically. Positive moves down. The larger range exists because full-body art usually needs a big vertical shift to bring the head into frame.

**Health Indicator** *(Default: On)*  
Draws a red ring around the portrait that fills as the actor loses health. It stays clear above 50% HP and grows as HP drops below that.

---

## Framing workflow

All four controls **preview live** — the portrait updates as you drag, so you can work against the real thing rather than guessing.

1. Open Tray Config on the actor.
2. Pick Portrait or Token first — this resets the other three.
3. Drag **Image Scale** up until the face fills a comfortable amount of the frame.
4. Drag **Y Offset** to bring the head into the window. Full-body art usually needs a large negative value.
5. Nudge **X Offset** to centre it.
6. Click **Accept**.

**Cancel** reverts all four to what they were when you opened the dialog, so it is safe to experiment.

## Tips

- Scale first, then offset. Scaling changes what a given offset means.
- For full-body art, expect scale around `2–3` and a Y offset in the hundreds.
- Token images usually need no adjustment at all — they are already square and centred.
- The settings are per actor, so a party of six needs six passes. It takes about fifteen seconds each.

## Related displays on the portrait

| Element | Notes |
| --- | --- |
| **HP bar** | Below the portrait. `NumpadEnter` opens a text input — see [Basics](Introduction-Basics) |
| **Concentration badge** | Top corner, with an animated border and a one-click cancel |
| **Death save arc** | Appears at 0 HP on player characters |
| **Health ring** | The Health Indicator above |
| **`+` / `−` buttons** | Elevation or row count — see [General](Settings-General) |
