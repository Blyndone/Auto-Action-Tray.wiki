# Settings — Item Use

<i class="fa-solid fa-hand-fist"></i> One setting here is **world-scoped**; the rest are per client.

---

## Use Feedback

When you use an item, its name and icon float above your token — and are broadcast to other players alongside your [target lines](Introduction-Target-Helper), so the table can see what is happening without reading chat.

**Enable Use Item Name** *(Default: On)*  
Show the item's name above the token on use.

**Enable Use Item Icon** *(Default: On)*  
Show the item's icon above the token on use.

Turning both off disables the floating notification entirely.

**Use Item Icon Size** *(Default: 45 — range 20 to 100, step 5)*  
Size of that icon in pixels.

**Use Item Text Size** *(Default: 19 — range 5 to 30)*  
Size of that text.

> These control what **you send**. Whether you *see* other players' notifications is governed by **Receive Target Lines** under [Targeting & Range](Settings-Targeting-And-Range).

---

## Behavior

**Multi Item Use Delay** *(Default: 1000 ms — range 0 to 3000, step 100 — requires reload)*  
Pause between consecutive uses when an item is fired **once per target** — a multiattack, Scorching Ray, Eldritch Blast.

The tray already waits for Midi-QOL's workflow, Automated Animations, and Sequencer to finish (whichever are installed) before it moves on. This delay is applied *on top* of that, to give the table a beat between rolls.

Set it to `0` for the fastest possible resolution. Raise it if rolls are landing on top of each other in chat.

A **per-item** cap on how long to wait for animations is available as *Multiple Use Animation Wait Time* in [Item Configuration](Item-Configuration).

**Prompt Concentration Overwrite** *(Default: On — requires reload)*  
Ask for confirmation before casting a concentration spell while already concentrating:

> *You are about to cast **Bless**. This will end concentration on **Bane**. Do you wish to proceed?*

Declining cancels the cast without spending a slot. Turn this off if your table handles concentration through another module and the double prompt is redundant.

**Save Npc Data** — <b>World setting</b> *(Default: On — requires reload)*  
Whether NPC tray layouts are persisted to the NPC actor.

- **On** — an NPC's tray arrangement, quick slots, and stacked tray positions are saved and reused. Arranging a recurring villain's tray is worth doing once.
- **Off** — NPC trays regenerate from scratch every time and **nothing is written to NPC actors**. No flags on your goblins.

This applies to unlinked tokens too — each token keeps its own layout when the setting is on.

Player character data is always saved regardless of this setting.

---

## Interaction with other modules

The individual-roll path deliberately waits on three hooks before proceeding to the next target:

| Module | Hook waited on |
| --- | --- |
| Midi-QOL | `midi-qol.RollComplete` |
| Automated Animations | `aa.animationEnd` |
| Sequencer | `endedSequencerEffect` |

Modules that are not installed are treated as already complete. If a hook never fires, a safety timeout releases the wait — by default after roughly 10 seconds, or after *Multiple Use Animation Wait Time* if the item sets one.
