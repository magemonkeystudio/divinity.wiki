# 🛡️ Editor: Defense Types

The **Defense Types** editor option allows you to define what types of defense the item provides. These are custom, user-defined types that reduce incoming damage based on type (e.g., `Slashing`, `Fire`, `Cold`).

Defense types are manually configured, and this editor option controls **which defenses can roll** on a given item.

---

## 📁 Where Defense Types Are Defined

All custom defense types are configured in:

```
plugins/Divinity/item_stats/defense.yml
```

➡️ For full setup instructions, see: [[item_stats-defense]]

---

## ⚙️ What the Editor Lets You Modify

From the **Item Generator Editor**, you can:

- Add one or more defense types from your configured list.
- Set the **chance** that each defense type rolls.
- Define the **min/max value** for each type.
- Enable **scaling by item level**.
- Control how the defense values are **rounded or randomized**.
- Set how many defense types can roll per item.
- Customize **lore display order** with placeholders.

---

## 🧾 Explanation of Fields

| Field             | Description |
|------------------|-------------|
| `minimum` / `maximum` | Total number of defense types that will roll. |
| `chance`         | % chance for this specific defense type to roll. |
| `scale-by-level` | Multiplies the defense value by item level. |
| `flat-range`     | If true, uses a fixed value without random range. |
| `round`          | If true, rounds the final value to a whole number. |
| `lore-format`    | Controls the order and appearance of defense types in item lore. |

---

## 📄 Example (Item Generator File)

```yaml
defense-types:
  minimum: 1
  maximum: 2
  lore-format:
    - '%DEFENSE_POISON%'
    - '%DEFENSE_WATER%'
    - '%DEFENSE_WIND%'
    - ''
    - '%DEFENSE_SLASHING%'
    - '%DEFENSE_PIERCING%'
  list:
    poison:
      chance: 0.0
      scale-by-level: 1.0
      min: 0
      max: 0
      flat-range: false
      round: false
    water:
      chance: 0.0
      scale-by-level: 1.0
      min: 0
      max: 0
      flat-range: false
      round: false
    wind:
      chance: 0.0
      scale-by-level: 1.0
      min: 0
      max: 0
      flat-range: false
      round: false
    slashing:
      chance: 0.0
      scale-by-level: 1.0
      min: 0
      max: 0
      flat-range: false
      round: false
    piercing:
      chance: 0.0
      scale-by-level: 1.0
      min: 0
      max: 0
      flat-range: false
      round: false
```

---

## 🔧 Placeholders

Use placeholders in the format:

```
%DEFENSE_{TYPE}%
```

Examples:
- `%DEFENSE_FIRE%`
- `%DEFENSE_POISON%`
- `%DEFENSE_SLASHING%`

These are inserted based on the order in `lore-format`.

---

## 🧪 Use Case

- Build themed armor with poison, water, or slashing resistance.
- Design armor progression using damage-type protection.
- Randomize defenses for rare or elite gear drops.

---

Return to: [[Item Generator Module|module-item_generator]]
