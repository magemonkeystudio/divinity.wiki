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

## 📄 Example (defense.yml)

```yaml
slashing:
  priority: 100
  name: Slashing Defense
  format: ' &7Gives %value% %name%'
  block-damage-types:
  - slashing
  protection-factor: 0.7
```

---

## ⚙️ What the Editor Lets You Modify

In the **Item Generator Editor**, the **Defense Types** option allows you to:

- **Add new defense types** from your predefined list.
- **Set a weight** (chance) for each type to roll.
- **Set the minimum and maximum number of defense types** that can be selected.
- **Control the lore format** using placeholders for each defense type.

These values directly affect what kind of defensive properties the item will gain during generation.

---

## 📄 Example (Item Generator File)

```yaml
defense-types:
  minimum: 1
  maximum: 2
  lore-format:
    - '%DEFENSE_PHYSICAL%'
    - '%DEFENSE_SLASHING%'
    - '%DEFENSE_PIERCING%'
    - '%DEFENSE_BLUDGEONING%'
    - '%DEFENSE_FIRE%'
    - '%DEFENSE_COLD%'
```

---

## 🔧 Placeholders

Use placeholders like:

```
%DEFENSE_{TYPE}%
```

Example: `%DEFENSE_SLASHING%`, `%DEFENSE_FIRE%`

---

## 🧪 Use Case

- Assign frost resistance to boots.
- Grant multiple layered defenses to rare armor.
- Build progression systems around elemental protection.

---

Return to: [[Item Generator Module|module-item_generator]]
