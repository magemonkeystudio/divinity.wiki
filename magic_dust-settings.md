# ⚙️ Magic Dust — `settings.yml`

This file defines how Magic Dust behaves during application, formatting, and GUI presentation. It includes command aliases, success rate formatting, feedback actions, and GUI customization.

---

## 📁 File Location

```
plugins/Divinity/modules/magic_dust/settings.yml
```

---

## 🛠️ Configuration Example

```yaml
command-aliases: magicdust

general:
  actions-apply:
    default:
      conditions:
        list: []
        actions-on-fail: 'null'
      action-executors:
      - '[PARTICLE_SIMPLE] ~name: SPELL_WITCH; ~offset: 0.25,0.4,0.25; ~speed: 0.2; ~amount: 50; ~target: self;'
      - '[SOUND] ~name: BLOCK_NOTE_BLOCK_BELL; ~target: self;'
      target-selectors:
      - '[SELF] ~name: self;'

  actions-error:
    default:
      conditions:
        list: []
        actions-on-fail: 'null'
      action-executors:
      - '[SOUND] ~name: ENTITY_VILLAGER_NO; ~target: self;'
      target-selectors:
      - '[SELF] ~name: self;'

item-format:
  name: '%TIER_COLOR%%ITEM_NAME% %ITEM_LEVEL_ROMAN%'
  lore:
  - '&8&m               &f  ã€Œ INFO ã€  &8&m               '
  - '&7Increases the item success rate.'
  - '&7Amount: &a+%rate-amount%% &7| Capacity: &c%rate-max%%'
  - '%ITEM_CHARGES%'
  - '%ITEM_LORE%'
  - '&8&m         &f  ã€Œ REQUIREMENTS ã€  &8&m        '
  - '%TARGET_TYPE%'
  - '%TARGET_LEVEL%'
  - '%TARGET_MODULE%'
  - '%TARGET_TIER%'
  - '&8&m              &f  ã€Œ USAGE ã€  &8&m              '
  - '&7Drag & drop onto item to apply.'

gui:
  paid:
    title: Enchant Rate Improvement
    size: 36
    item-slot: 4

    dust-buttons:
      dust_1_percent:
        material: GLOWSTONE_DUST
        amount: 1
        name: '&e&lAdd 1%'
        lore:
        - '&cCapacity: &4%rate-max%%'
        - '&7'
        - '&6Result: &e%rate-old%% &6-> &a%rate-new%%'
        - '&6Cost: &e$%cost%'
        - '&6You have: &e$%balance%'
        rate-amount: 1
        rate-cost: 150
        rate-max: 80
        slots: 19
        type: NONE

      dust_2_percent:
        material: GLOWSTONE_DUST
        amount: 2
        name: '&e&lAdd 2%'
        lore:
        - '&cCapacity: &4%rate-max%%'
        - '&7'
        - '&6Result: &e%rate-old%% &6-> &a%rate-new%%'
        - '&6Cost: &e$%cost%'
        - '&6You have: &e$%balance%'
        rate-amount: 2
        rate-cost: 300
        rate-max: 80
        slots: 21
        type: NONE

      dust_5_percent:
        material: GLOWSTONE_DUST
        amount: 5
        name: '&e&lAdd 5%'
        lore:
        - '&cCapacity: &4%rate-max%%'
        - '&7'
        - '&6Result: &e%rate-old%% &6-> &a%rate-new%%'
        - '&6Cost: &e$%cost%'
        - '&6You have: &e$%balance%'
        rate-amount: 5
        rate-cost: 750
        rate-max: 80
        slots: 23
        type: NONE

      dust_10_percent:
        material: GLOWSTONE_DUST
        amount: 10
        name: '&e&lAdd 10%'
        lore:
        - '&cCapacity: &4%rate-max%%'
        - '&7'
        - '&6Result: &e%rate-old%% &6-> &a%rate-new%%'
        - '&6Cost: &e$%cost%'
        - '&6You have: &e$%balance%'
        rate-amount: 10
        rate-cost: 1500
        rate-max: 80
        slots: 25
        type: NONE

    content:
      filler_black:
        material: BLACK_STAINED_GLASS_PANE
        name: '&7'
        slots: 2,6,9,18,27,11,20,29,13,22,31,15,24,33,17,26,35
        type: NONE

      filler_yellow:
        material: YELLOW_STAINED_GLASS_PANE
        name: '&7'
        slots: 10,28,12,30,14,32,16,34
        type: NONE

      filler_orange:
        material: ORANGE_STAINED_GLASS_PANE
        name: '&7'
        slots: 1,3,5,7
        type: NONE

      exit:
        material: RED_STAINED_GLASS_PANE
        name: '&cClose & Exit'
        slots: 0,8
        type: EXIT
```

---

## 🔑 Key Sections

### 📛 `command-aliases`
- Players can use `/magicdust` to interact with dust features.

### 🪄 `actions-apply` / `actions-error`
- Define particles, sounds, and titles shown when dust is successfully or unsuccessfully applied.

### 🧾 `item-format`
- Controls how dust items appear to players, including success rate bonuses and required modules.

### 🧪 `gui.paid`
- Custom GUI to allow players to apply various dust amounts for rate boosts.
- Each dust option defines its boost amount, cost, and display slot.

---

[⬅ Return to **Magic Dust** Hub](magic-dust)
