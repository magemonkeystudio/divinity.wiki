# 🎁 Drops Module

The **Drops** module allows you to configure custom loot tables for mobs and entities. You can control which items drop, their chances, levels, and even run actions or give money.

---

## 📦 How It Works

Each drop table is defined in its own YAML file inside:

```
plugins/Divinity/modules/drops/
```

You can create one drop table per mob, boss, or scenario. These drop tables are then **linked to mobs** using a separate binding configuration.

---

## 🔗 Linking Drops to Mobs

To apply a drop table to a mob, you must create a linkage file. This connects a mob (vanilla or MythicMob) to one or more drop tables:

```yaml
chance: 100.0
roll-once: true
vanilla-mobs: []
mythic-mobs:
  - 'drownedofficer'
prevent-from: []
drop-tables:
  - drownedofficer
```

### 📝 Important Notes

- The example above uses **MythicMobs**, which requires the **MythicMobs plugin** to function.
- To use drops with **vanilla mobs**, use the `vanilla-mobs:` list and provide entity names like `ZOMBIE`, `SKELETON`, `WITHER`, etc.
- You can list multiple mob types in either list.

### 🔑 Fields

| Field           | Description                                                                 |
|------------------|-----------------------------------------------------------------------------|
| `chance`         | Chance to activate any drop table when the mob dies                        |
| `roll-once`      | If true, only one drop table is selected randomly                          |
| `vanilla-mobs`   | List of Bukkit entity types (e.g., `ZOMBIE`, `SKELETON`)                   |
| `mythic-mobs`    | Internal names of MythicMobs (requires MythicMobs plugin)                  |
| `drop-tables`    | References to drop table filenames (without `.yml`) in the `drops/` folder |
| `prevent-from`   | Optional blacklist for modules that should not trigger this drop config    |

---

## 🧰 Drop Table Format

This is what the referenced drop table (`drownedofficer.yml`) looks like:

```yaml
name: '&fDrowned Officer'
roll-once: false

level-penalty:
  enabled: false
  variance: 10

world-whitelist:
  - '*'
biome-whitelist:
  - '*'
region-blacklist: []

non-items:
  money:
    chance: 100.0
    min-amount: 600
    max-amount: 1675
    allow-decimals: false

items:
  drownedspores:
    chance: 30.0
    module-id: 'custom_items'
    item-id: 'drownedspores'
    min-amount: 1
    max-amount: 2
    min-level: '1'
    max-level: '1'
    additional-conditions: []
    actions-on-drop: {}

  mithrilkey:
    chance: 1.0
    module-id: 'custom_items'
    item-id: 'mithrilkey'
    min-amount: 1
    max-amount: 1
    min-level: '1'
    max-level: '1'
    additional-conditions: []
    actions-on-drop: {}
```

---

## 💰 Non-Item Rewards

You can give money directly using the `non-items:` section:

```yaml
non-items:
  money:
    chance: 100.0
    min-amount: 600
    max-amount: 1675
    allow-decimals: false
```

---

## 🎁 Item Drops

Define items under the `items:` section with full support for custom modules and conditions.

### 🔑 Fields

| Field                 | Description                                               |
|----------------------|-----------------------------------------------------------|
| `chance`             | Drop chance (in %) for this reward                        |
| `module-id`          | The module the item belongs to (e.g. `custom_items`)      |
| `item-id`            | The item file name (without extension)                   |
| `min/max-amount`     | Amount range to drop                                      |
| `min/max-level`      | Which item levels to roll                                 |
| `additional-conditions` | Conditions from the Actions system (optional)         |
| `actions-on-drop`    | Triggered effects like particles or commands on drop      |

---

## 🎯 Drop Behavior

- All items and commands are rolled independently unless `roll-once: true`.
- Level penalty (if enabled) can reduce reward chances if the player overlevels the mob.
- Regions, worlds, and biomes can be restricted using whitelists and blacklists.

---

## 🔐 Permissions

No player permissions are required to receive drops. However, make sure commands used in drops (e.g. `/eco give`) are safe to run from console.

---

## 📁 File Structure

```
plugins/Divinity/modules/drops/
  drownedofficer.yml       # Drop table
  zombieelite.yml          # Another drop table
  bosslink.yml             # Mob → Drop Table bindings
```

Each drop table must be referenced by at least one mob linkage file.

---

## 🧪 Tips

- Always define both a **drop table file** and a **mob linkage file**.
- Use realistic chances — e.g., 100% for core rewards, 1–10% for rare loot.
- `actions-on-drop` can trigger effects when a drop is given.
- Combine this with [[Custom Items|module-custom_items]] and [[Essences|module-essences]] for rich RPG progression.

---

## 📚 Related Pages

- [[Modules Hub|modules]]
- [[Actions System Hub|actions-system-hub]]
- [[Custom Items|module-custom_items]]
