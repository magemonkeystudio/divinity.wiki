# 🪄 Runes Module

The **Runes** module allows players to socket magical runes into gear, granting temporary or persistent buffs. This page serves as a hub for related configuration pages.

---

## 📁 File Locations

- [`items/`](module-runes-items) — Example rune items
- [`merchant.yml`](module-runes-merchant) — Merchant GUI configuration for socketing runes
- [`settings.yml`](module-runes-settings) — Settings and display format

Plugin path:  
`plugins/Divinity/modules/runes/`

---

## 🧰 Commands

```text
/runes merchant [player] [force(true/false)] - Open Merchant Socketing GUI
/runes help                                 - Show help page
/runes get <id> [level] [amount]           - Get a module item
/runes give <player> <id> [level] [amount] - Give module item to a player
/runes drop <world> <x> <y> <z> <id> [level] [amount] - Drop item at location
/runes list [page]                         - List module items
/runes reload                              - Reload the module
```

---

## 🔐 Permissions

- `divinity.runes.help` — Access `/runes help`
- `divinity.runes.get` — Access `/runes get`
- `divinity.runes.give` — Access `/runes give`
- `divinity.runes.drop` — Access `/runes drop`
- `divinity.runes.list` — Access `/runes list`
- `divinity.runes.reload` — Access `/runes reload`
- `divinity.runes.merchant` — Access `/runes merchant`

---

## 📚 Subpages

- [🧾 Rune Items](module-runes-items) — Examples like `rune_strength.yml`, `rune_speed.yml`, and more
- [🛒 merchant.yml](module-runes-merchant) — GUI config for rune socketing
- [⚙️ settings.yml](module-runes-settings) — Module formatting, display, and item behavior

Each subpage will explain the respective file in detail.
