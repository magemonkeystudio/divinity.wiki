# Consumables

The **Consumables** module allows players to use items like potions or food to gain temporary effects, restore health, and more. Items can be restricted by class, level, and usage limits, and can even execute commands or trigger effects when used.

---

## ⚙️ Configuration

File: `modules/consumables/settings.yml`

```yaml
command-aliases: consumables,consumes

consuming:
  allow-on-full-health: true   # Allow items to be consumed even when at full HP
  allow-on-full-food: true     # Allow items to be consumed even when at full food

item-format:
  name: '%ITEM_NAME%'
  lore:
    - '%ITEM_LORE%'
```

---

## 🍷 Item Example

File: `modules/consumables/items/small_loot_potion.yml`

```yaml
material: POTION
name: '&eSmall Loot Potion %ITEM_LEVEL_ROMAN%'
lore:
  - '%ITEM_CHARGES%'
  - '&7Cooldown: &f1 minute&7.'
  - ''
  - '%USER_LEVEL%'
  - '%USER_CLASS%'
  - ''
  - '&7Increases a chance to find the item'
  - '&7by &f10%&7 for &f10 minutes&7.'
tier: common
effects:
  health: 0
  hunger: 0
  saturation: 0
usage:
  RIGHT:
    cooldown: 1
    actions:
      default:
        target-selectors:
          self:
            - '[SELF]'
        conditions:
          list: [ ]
          actions-on-fail: 'null'
        action-executors:
          - '[COMMAND_CONSOLE] ~message: qrpg buff %executor% stat LOOT_RATE 10 600; ~target: self;'
          - '[PARTICLE_SIMPLE] ~name: VILLAGER_HAPPY; ~offset: 0.3,0.3,0.3; ~speed: 0.3; ~amount: 50; ~target: self;'
          - '[SOUND] ~name: BLOCK_NOTE_BLOCK_BELL; ~target: self;'
```

---

## 🔧 Item Stats and Behavior

| Field           | Description                                                       |
|----------------|-------------------------------------------------------------------|
| `health`       | Amount of HP restored on use                                      |
| `hunger`       | Hunger points restored                                             |
| `saturation`   | Saturation points added                                            |
| `cooldown`     | Cooldown before the item can be reused                             |
| `usage.RIGHT`  | Actions performed when the player right-clicks with the item       |
| `target-selectors` | Who receives the effect (e.g., `[SELF]`)                         |
| `action-executors` | Commands, particles, sounds, or skill triggers on use          |

---

## 🧪 Bonus: Integrating Fabled Skills

Using Fabled’s web editor, you can create and assign skills to consumable items with in-game commands. Here's an example configuration that executes a custom skill when the item is consumed:

```yaml
usage:
  RIGHT:
    cooldown: 0
    actions:
      default:
        conditions:
          list: []
          actions-on-fail: 'null'
        action-executors:
        - '[COMMAND_CONSOLE] ~message: class forcecast %target% potionofhealingq1; ~target: self;'
        target-selectors:
        - '[SELF] ~name: self;'
```

This would cast the skill `potionofhealingq1` (as defined in your Fabled skill list) whenever the item is right-clicked.

---

## 🧬 Notes

- All consumable items must be registered in `modules/consumables/items/`
- Skills used with consumables must be registered in Fabled
- `%executor%` is dynamically replaced with the name of the player using the item
- You can mix effects with commands and particles for deeper item interaction
