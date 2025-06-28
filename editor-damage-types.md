# 🗡️ Editor: Damage Types

The **Damage Types** editor option lets you define what types of damage can roll on an item. These types are **fully customizable**, created manually in the plugin’s configuration files, and used to generate combat stats like `Slashing`, `Piercing`, `Bludgeoning`, etc.

---

## 📁 Where Damage Types Are Defined

Damage types are configured in your server’s plugins directory, typically at:

```
plugins/Divinity/item_stats/damage.yml
```

➡️ For full setup instructions, see: [[item_stats-damage]]

---

## 📄 Example (`damage.yml`)

```yaml
physical:
  priority: 100
  name: Physical Damage
  format: ' &7Gives %value% %name%'
  attached-damage-causes: {}
  on-hit-actions:
  - ENTITY_ATTACK
  biome-damage-modifier: {}
  entity-type-modifier: {}
  mythic-mob-faction-modifier:
    airwitch: 50
```

---

## ⚙️ What the Editor Lets You Modify

In the **Item Generator Editor**, the **Damage Types** option allows you to:

- **Add new damage types** from your list of predefined values.
- **Set a weight (chance)** for each type to roll.
- **Set a minimum and maximum number** of damage types that can be assigned.
- **Customize the lore-format**, which defines how rolled types appear on the item.

All damage values are dynamically generated during item creation and formatted using placeholders.

---

## 📄 Example (Item Generator File)

```yaml
damage-types:
  minimum: 1
  maximum: 1
  lore-format:
    - '%DAMAGE_PHYSICAL%'
    - '%DAMAGE__VANILLA_GENERIC%'
    - '%DAMAGE_SLASHING%'
    - '%DAMAGE_PIERCING%'
    - '%DAMAGE_BLUDGEONING%'
```

This example means that one damage type will roll and be displayed based on the placeholders provided.

---

## 🔧 Placeholders

Use this format:

```
%DAMAGE_{TYPE}%
```

Examples:
- `%DAMAGE_SLASHING%`
- `%DAMAGE_FIRE%`
- `%DAMAGE_MAGIC%`

These will be inserted in the item's lore according to the `lore-format`.

---

## 🧪 Use Case

- Build elemental weapon variety (fire swords, cold daggers).
- Create hybrid weapons with randomized damage types.
- Introduce damage mechanics for class roles or monster resistances.

---

Return to: [[Item Generator Module|module-item_generator]]
