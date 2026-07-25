# 04 — Combat Log

Combat Log adds readable damage and defense messages, optional logging, and clickable detail sections.

## Files

- Settings only: [`modules/combat_log/settings.yml`](../../src/main/resources/modules/combat_log/settings.yml)

## Commands and permissions

- `combatlog log` — `divinity.combatlog.cmd.log`
- `combatlog reload` — `divinity.admin`

## Configuration

`general.logging.enabled` and `max-amount` control history. Under `format.buttons`, `damage`, `defense`, `details`, and `weapon` define the expandable message parts. `messages.types` controls normal damage messages.

<details>
<summary><code>settings.yml</code> — bundled damage log format</summary>

```yaml
general:
  logging:
    enabled: true
    max-amount: 5
    format:
      time: 'HH:mm'
      text: '&6[%time%] &r%message% %damage% %defense% %details% %weapon%'
      buttons:
        damage:
          name: '&c&l[Damage]'
        defense:
          name: '&b&l[Defense]'
        details:
          name: '&e&l[Details]'
```

</details>
