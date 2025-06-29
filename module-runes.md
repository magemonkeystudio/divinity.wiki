# 🪄 Runes Module

The **Runes** module allows players to socket magical runes into their gear, granting enchantment-based effects like potion buffs when equipped. Runes can be inserted into items with available sockets and offer powerful enhancements tailored to specific item types and levels.

---

Plugin path: `plugins/Divinity/modules/runes/`

### 📦 Items
- [rune_absorp.yml](module-runes-item-rune_absorp)
- [rune_jump.yml](module-runes-item-rune_jump)
- [rune_luck.yml](module-runes-item-rune_luck)
- [rune_resist.yml](module-runes-item-rune_resist)
- [rune_speed.yml](module-runes-item-rune_speed)
- [rune_strength.yml](module-runes-item-rune_strength)

### ⚙ Configuration
- [merchant.yml](module-runes-merchant)
- [settings.yml](module-runes-settings)

---

## 🧰 Commands & Permissions

| Command | Description | Permission |
|--------|-------------|------------|
| `/runes merchant [player] [force(true/false)]` | Open Merchant Socketing GUI | `divinity.runes.merchant` |
| `/runes help` | Show help page | `divinity.runes.help` |
| `/runes get <id> [level] [amount]` | Get a module item | `divinity.runes.get` |
| `/runes give <player> <id> [level] [amount]` | Give module item to a player | `divinity.runes.give` |
| `/runes drop <world> <x> <y> <z> <id> [level] [amount]` | Drop item at location | `divinity.runes.drop` |
| `/runes list [page]` | List module items | `divinity.runes.list` |
| `/runes reload` | Reload the module | `divinity.runes.reload` |

---
