# Spell Symbols

Each tray carries a label with an icon that tells you what the tray costs and what you have left. Items themselves carry a second set of markers.

## Tray label icons

| Icon | Tray | Meaning |
| --- | --- | --- |
| <i class="fa-solid fa-circle"></i> Circle | Action | One action. Dimmed once the action is spent this turn |
| <i class="fa-solid fa-triangle"></i> Triangle | Bonus Action | One bonus action. Dimmed once spent |
| <i class="fa-solid fa-square"></i> Square (filled) | Level 1–9 Spells | One **available** slot of that level — one pip per slot |
| <i class="fa-solid fa-square"></i> Square (hollow) | Level 1–9 Spells | One **spent** slot |
| <i class="fa-solid fa-square-dashed"></i> Dashed square | Cantrips | No slot cost |
| <i class="fa-solid fa-square"></i> Square (pact colour) | Pact Magic | Pact slots, available then spent, same as above |
| <i class="fa-solid fa-square"></i> Square (ritual colour) | Rituals | Cast without spending a slot |
| <i class="fa-solid fa-square-plus"></i> Square-plus | Extra Spells | Spells that do not use slots — innate, at-will, limited-use |
| <i class="fa-solid fa-swords"></i> Swords | [Custom Static Tray](Introduction-Advanced-Custom-Static-Trays) | Replaced by a class icon where one is known |
| <i class="fa-solid fa-crown"></i> Crown | Legendary Actions | |
| <i class="fa-solid fa-flask"></i> Flask | Anything else | Default fallback |

Counting the pips on a spell level tray tells you your remaining slots at a glance: three filled and one hollow means three of four left.

### Spell slot depletion

Once you have cast a **levelled spell this turn**, every spell tray's pips are drawn in a further-depleted style. This reflects the one-levelled-spell-per-turn convention and is a visual reminder only — see [Combat Turn Tracker](Introduction-Basics-Combat-Turn-Tracker).

### Class icons on custom static trays

A [Custom Static Tray](Introduction-Advanced-Custom-Static-Trays) built around a recognised resource gets that class's icon rather than the generic swords:

| Class | Icon | | Class | Icon |
| --- | --- | --- | --- | --- |
| Artificer | <i class="fa-solid fa-gear"></i> gear | | Paladin | <i class="fa-solid fa-shield-quartered"></i> shield |
| Barbarian | <i class="fa-solid fa-axe-battle"></i> axe | | Ranger | <i class="fa-solid fa-bow-arrow"></i> bow |
| Bard | <i class="fa-solid fa-music"></i> music | | Rogue | <i class="fa-solid fa-dagger"></i> dagger |
| Cleric | <i class="fa-solid fa-sun"></i> sun | | Sorcerer | <i class="fa-solid fa-hand-sparkles"></i> sparkles |
| Druid | <i class="fa-solid fa-leaf"></i> leaf | | Warlock | <i class="fa-solid fa-eye-evil"></i> eye |
| Fighter | <i class="fa-solid fa-swords"></i> swords | | Wizard | <i class="fa-solid fa-wand-magic-sparkles"></i> wand |
| Monk | <i class="fa-solid fa-hand-fist"></i> fist | | Legendary | <i class="fa-solid fa-crown"></i> crown |

## Markers on items

| Marker | Meaning |
| --- | --- |
| **Roman numeral** (I, II, III…) | The spell's level, shown on spells that consume slots |
| **`+` overlay, dimmed icon** | On a [spell level tray](Introduction-Basics-Static-Trays): this spell is below the tray's level and will be **up-cast** |
| **Number in the corner** | Remaining uses (`3 / 5`) or, for consumables, quantity |
| <i class="fa-solid fa-scroll-old"></i> **Scroll** | The item is a spell scroll |
| <i class="fa-solid fa-asterisk"></i> **Asterisk** | A multiattack *wildcard* — this attack may be swapped for another in the group. See [Multiattack](GM-Features-Multiattack) |
| <i class="fa-solid fa-sparkles"></i> **Sparkles** | An additional attack found in the multiattack text but not part of a numbered group |
| **Animated border** | The item is the source of an active effect on this actor — a running concentration spell, an active Rage |
| **Coloured border** | Item rarity (uncommon, rare, very rare, legendary) |
| **Highlighted border** | The item is equipped |
| **Group tint** | Multiattack group membership, one tint per group |

## In-range highlight

With **Enable Range Hover** on ([Targeting & Range](Settings-Targeting-And-Range)), hovering a token on the canvas fades in a marker on every tray item whose range can reach it. Move off the token and the markers fade out.
