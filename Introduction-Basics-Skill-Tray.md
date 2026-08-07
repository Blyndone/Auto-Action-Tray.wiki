# Skill Tray

![Skill](https://github.com/user-attachments/assets/d7c3c930-1cd4-40c1-a091-52d936780d54)

The right-hand pane holds twelve buttons: six skills and six saving throws, each showing its icon and total modifier. Click one to roll it.

## Rolling

| Action | Result |
| --- | --- |
| **Click** | Roll the skill or save |
| **Alt + Click** | Roll with advantage |
| **Ctrl + Click** | Roll with disadvantage |

Rolls are posted publicly. Whether the dnd5e roll configuration dialog appears is controlled by **Fast Forward** ([Tray Config Buttons](Tray-Config-Buttons)) — with Fast Forward on, the dialog is skipped.

## Pages

The tray has two pages. Click the <i class="fa-solid fa-rotate-reverse"></i> **Swap Skill Tray** button (left of the turn ring) to flip between them.

- **Page 1** — six skills plus all six saving throws.
- **Page 2** — the remaining twelve skills.

The page you are on is saved per actor.

## Which six skills appear

The first page's skill selection is resolved in this order:

1. **Override Skills**, if you have set any in [Tray Configuration → Behavior](Tray-Configuration-Misc-Tray-Options). These always come first.
2. **Class skills** for the actor's highest-level class, if **Class Skills** is enabled (it is by default). Any skill already picked as an override is not repeated.
3. Otherwise a **default set**: Acrobatics, History, Medicine, Nature, Sleight of Hand, Survival.

Only the first six survive; the saving throws are then appended.

### Class skill sets

| Class | Skills |
| --- | --- |
| Barbarian | Animal Handling, Athletics, Insight, Intimidation, Perception, Survival |
| Bard | Acrobatics, Deception, Insight, Persuasion, Perception, Performance |
| Cleric | History, Insight, Medicine, Persuasion, Perception, Religion |
| Druid | Animal Handling, Insight, Medicine, Nature, Perception, Survival |
| Fighter | Acrobatics, Athletics, Investigation, Intimidation, Perception, Survival |
| Monk | Acrobatics, Athletics, Insight, Perception, Religion, Stealth |
| Paladin | Athletics, Insight, Intimidation, Medicine, Persuasion, Religion |
| Ranger | Animal Handling, Investigation, Nature, Perception, Stealth, Survival |
| Rogue | Acrobatics, Deception, Investigation, Perception, Sleight of Hand, Stealth |
| Sorcerer | Arcana, Deception, Insight, Persuasion, Perception, Religion |
| Warlock | Arcana, Deception, Insight, Intimidation, Persuasion, Religion |
| Wizard | Arcana, History, Investigation, Medicine, Perception, Religion |

Artificers and NPCs fall through to the default set.

> These are the skills the class *typically uses*, not the skills it is proficient in. Proficiency is shown by the button styling and the modifier itself.

## Customising it

To pin specific skills to page 1 regardless of class, open [Tray Config](Tray-Configuration) → **Behavior** → **Override Skills** and select them. To use the default set instead of your class set, turn **Class Skills** off there.
