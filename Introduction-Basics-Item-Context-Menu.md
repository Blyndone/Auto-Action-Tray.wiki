# Item Context Menu

**Right-click any item** in the tray to open its context menu.

| Entry | Action |
| --- | --- |
| <i class="fas fa-eye"></i> **View Item** | Opens the item's sheet |
| <i class="fas fa-cog"></i> **Configure Item** | Opens the [Item Config](Item-Configuration) dialog for this item |
| <i class="fas fa-comment-dots"></i> **Display in Chat** | Posts the item card to chat without using it |
| <i class="fas fa-star"></i> **Toggle Favorite** | Adds or removes the item from the character sheet's favourites — and therefore from the [Favorites tray](Player-Favorites). On an activity slot, it favourites that specific activity |
| <i class="fas fa-trash"></i> **Remove** | Clears the item from this tray slot. The item itself is untouched |

**Remove** only works on [Custom Trays](Introduction-Basics-Custom-Trays) — [Static Trays](Introduction-Basics-Static-Trays) regenerate from actor data, so a removal there would come straight back.

Right-clicking the **character portrait** opens a different menu — see [Basics](Introduction-Basics).

---

## Item Config Context Menu

Reached via **Configure Item**. Settings are stored as a flag on the item, so they follow the item between actors and across sessions. See [Item Configuration](Item-Configuration) and [Targeting Logic](Item-Configuration-Targeting-Logic) for the full picture.

**Enable Target Helper** *(Default: Enabled)*  
Overrides the use of the Target Helper. By default, it follows the tray's setting, but this option is useful if you need to specifically disable it for an item.

**Use Default Target Count** *(Default: Enabled)*  
If no targets are manually selected, the system will fall back to the default number of targets defined in the item data.

**Roll Individual Attacks** *(Default: Enabled)*  
Rolls a separate instance of the item for each target. This is used for abilities that make multiple attack rolls.  
Disable this if the item should make a single attack roll and apply it to all targets.

**Always Fast Forward**  
Skips all targeting and activity confirmations, using default values to immediately execute the action.  
Ideal for items with multiple activities when only the first is ever actively used.

**Number of Targets**  
Sets the fixed number of targets this item should call for. If left blank, it will default to the value derived from the item's data.

**Multiple Use Animation Wait Time**  
Maximum time in milliseconds to wait for animations to finish between repeated uses of this item.

Use **Reset** to clear every override on the item and go back to the tray defaults.

![Targeting Settings](https://github.com/user-attachments/assets/ed3067ce-be55-49b0-bcb3-a396d6d4f5eb)
