# 💰 Money Module

The **Money Module** allows you to create in-game items that award players currency when used. These items can be configured with min/max payout, support for decimals, and lore formatting.

---

## 📁 File Locations

```
plugins/Divinity/modules/money/items/
plugins/Divinity/modules/money/settings.yml
```

---

## 🪙 Example Item File

```yaml
# Due to how this plugin handles modules a material is required even though no
# material will drop when giving money.
material: GOLD_NUGGET
name: 'Money'
lore:
  - '&6Gives you money'
tier: common
money:
  min: 1
  max: 10
  allow-decimals: false
level:
  min: 1
  max: 1
```

---

## ⚙️ `settings.yml`

```yaml
command-aliases: moneymodule

item-format:
  name: '%ITEM_NAME%'
  lore:
    - '%ITEM_LORE%'
```

---

## 🔑 Key Sections

### 🛠️ `money` (Item Section)
- `min` / `max`: The money range awarded.
- `allow-decimals`: If `true`, values like `1.5` can be granted.
- `tier`, `level`: Used for filtering or visual formatting.
- `material`: Required by the item system even though it doesn’t drop anything physical.

### 🎨 `item-format` (Settings File)
- Controls the display name and lore appearance using placeholders from the item definition.

---

## 💬 Commands & Permissions

| Command                      | Description             | Permission                    |
|------------------------------|-------------------------|-------------------------------|
| `/moneymodule help`          | Show help page          | `divinity.moneymodule.help`   |
| `/moneymodule reload`        | Reload the module       | `divinity.moneymodule.reload` |

---

This module is ideal for custom mob drops, rewards, or item-based economy integration.
