# 🪄 Runes Module

The **Runes** module allows players to socket magical runes into gear, granting temporary or persistent buffs. This page serves as a hub for related configuration pages.

---

## 📁 File Locations

- [`rune_absorp.yml`](module-runes-item-rune_absorp)
- [`rune_jump.yml`](module-runes-item-rune_jump)
- [`rune_luck.yml`](module-runes-item-rune_luck)
- [`rune_resist.yml`](module-runes-item-rune_resist)
- [`rune_speed.yml`](module-runes-item-rune_speed) 
- [`rune_strength.yml`](module-runes-item-rune_strength)
- [`merchant.yml`](module-runes-merchant) — Merchant GUI configuration for socketing runes
- [`settings.yml`](module-runes-settings) — Settings and display format

Plugin path:  
`plugins/Divinity/modules/runes/`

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

### ⚙ Configuration
- [merchant.yml](module-runes-merchant)
- [settings.yml](module-runes-settings)