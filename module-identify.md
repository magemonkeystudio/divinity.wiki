# 🧾 Identify

The **Identify** module allows you to create unidentified items and reveal them through use of identification tomes. This is a core mechanic for randomized item discovery and loot progression on your server.

---

## ✨ Features

- Create unidentified items with randomized stats or attributes
- Use tomes to identify items with one click
- Configure item behavior, identification requirements, and GUI
- Full in-game support for testing and spawning items

---

## 📁 Configuration Files

All configuration for the Identify module is located in:

```
plugins/Divinity/modules/identify/
```

Includes:

- `/items/` — Folder for defining unidentified items  
- `/tomes/` — Folder for defining identification tomes  
- `settings.yml` — Main configuration file for behavior and GUI

Each file will be documented on its own dedicated page in this wiki.

---

## 📜 Commands & Permissions

| Command | Description | Permission |
|--------|-------------|------------|
| `/identify help` | Shows help page | `divinity.identify.help` |
| `/identify identify` | Forces identification of item in hand | `divinity.identify.identify` |
| `/identify get <id> [level] [amount]` | Gets an item from the module | `divinity.identify.get` |
| `/identify give <player> <id> [level] [amount]` | Gives an item to a player | `divinity.identify.give` |
| `/identify drop <world> <x> <y> <z> <id> [level] [amount]` | Drops item into the world | `divinity.identify.drop` |
| `/identify list [page]` | Lists registered module items | `divinity.identify.list` |
| `/identify reload` | Reloads the module | `divinity.identify.reload` |

---

## 🔄 Workflow Summary

1. Define unidentified item files in `/items/`
2. Define tomes in `/tomes/` for different identify styles or rarities
3. Use `/identify give` or `/identify identify` to simulate the process
