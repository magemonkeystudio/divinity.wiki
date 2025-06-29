# 🛠️ Repair Module

The **Repair** module allows players to repair items using various cost types: EXP, materials, or Vault (money). Players can use special tools or shards to restore durability based on the configuration.

---

## 📁 File Locations

```
plugins/Divinity/modules/repair/items/repairshard1.yml
plugins/Divinity/modules/repair/items/sample_tool.yml
plugins/Divinity/modules/repair/settings.yml
```

---

## 🧪 Features

- Repair tools and shards with custom amounts, levels, and item targeting
- Supports repair by:
  - EXP
  - Materials
  - Vault (money)
- GUI-based repair options
- Configurable sounds, effects, and messages

---

## 💬 Commands

| Command | Description |
|--------|-------------|
| `/rpgrepair open` | Open custom repair anvil GUI |
| `/rpgrepair help` | Show help page |
| `/rpgrepair get <id> [level] [amount]` | Get a module item |
| `/rpgrepair give <player> <id> [level] [amount]` | Give a module item to a player |
| `/rpgrepair drop <world> <x> <y> <z> <id> [level] [amount]` | Drop a repair item in the world |
| `/rpgrepair list [page]` | List available module items |
| `/rpgrepair reload` | Reload the repair module |

---

## 🔐 Permissions

| Permission | Description |
|-----------|-------------|
| `divinity.repair.help` | Access `/rpgrepair help` |
| `divinity.repair.get` | Access `/rpgrepair get` |
| `divinity.repair.give` | Access `/rpgrepair give` |
| `divinity.repair.drop` | Access `/rpgrepair drop` |
| `divinity.repair.list` | Access `/rpgrepair list` |
| `divinity.repair.reload` | Access `/rpgrepair reload` |
| `divinity.repair.open` | Open the GUI via command |

---

## 📚 Subpages

- [🔧 repairshard1.yml](repairshard1)
- [🪓 sample_tool.yml](sample_tool)
- [⚙️ settings.yml](module-repair-settings)
