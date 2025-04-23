# Combat Log Module

The Combat Log module provides detailed, interactive logs of recent combat encounters for players. It includes features like floating damage indicators, action bar notifications, and a `/log` command to review recent fights.

---

## ⚙️ Configuration Overview

Located in `modules/combat_log/settings.yml` or injected programmatically, configuration controls are nested under:

```yaml
general:
  logging:
    enabled: true
    max-amount: 10
    format:
      time: 'HH:mm'
      text: '&6[%time%] &r%message% %damage% %defense% %details% %weapon%'
      buttons:
        damage:
          name: '&c&l[Damage]'
          text:
            - '&7Total: &c%amount_total% &8(%percent_total%%)'
            - '&7%damage_type%: &c%amount% &8(%percent%%)'
        defense:
          name: '&b&l[Defense]'
          text:
            - '&7Blocked: &b%amount_total% &8(%percent_total%%)'
            - '&7%defense_type%: &b%amount% &8(%percent%%)'
        details:
          name: '&e&l[Details]'
          text:
            - '&ePenetration: %penetrate_modifier%%'
            - '&eBlock: %block_modifier%%'
            - '&eCritical: %critical_modifier%%'
        weapon:
          name: '&d&l[Weapon]'
```

> These settings determine what gets displayed in the combat log and how it’s formatted per message.

---

## 📊 Message Indicators (Floating Damage)

When enabled, holograms appear on combat events showing:

- **%damage%** for each damage type (e.g. Physical, Fire, Poison).
- **%block%**, **%dodge%**, or **%critical%** effects.

Configured via:

```yaml
indicators:
  enabled: true
  format:
    order: [ "critical", "dodge", "block", "damage" ]
    damage-types:
      physical: "&c-%damage%"
      fire: "&6-%damage%"
    regen-sources:
      healing: "&a+%hp%"
```

> Requires **HolographicDisplays** plugin to display in-game indicators.

---

## 🔧 Command: `/log`

Players can run `/log` to view their most recent combat logs.

- Each log entry shows time, main text, and interactive buttons for:
  - Damage types
  - Defense stats
  - Damage breakdown (e.g., critical %, blocked %, modifiers)
  - Weapon used

> Tooltips and item previews are shown using clickable text elements.

---

## 📌 Notes

- The module ignores zero-damage hits if `ignore-zero-damage: true`.
- Logs are only stored temporarily per player and capped at `max-amount`.
- Combat logs are available to the victim and optionally the attacker.

---

## 📁 Source Folder

```
modules/combat_log/
├── settings.yml (auto-generated or manually created)
```

No manual item definitions are required for this module.
