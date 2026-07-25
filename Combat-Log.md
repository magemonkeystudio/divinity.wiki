# Combat Log

Combat Log adds readable damage and defense messages, optional logging, and clickable detail sections.

## Files

- Settings only: `modules/combat_log/settings.yml`

- [Bundled resources on GitHub](https://github.com/magemonkeystudio/divinity/tree/dev/src/main/resources/modules/combat_log)

## Commands and permissions

- `combatlog log` — `divinity.combatlog.cmd.log`
- `combatlog reload` — `divinity.admin`

## Configuration

`general.logging.enabled` and `max-amount` control history. Under `format.buttons`, `damage`, `defense`, `details`, and `weapon` define the expandable message parts. `messages.types` controls normal damage messages.

## Administrator notes

- `general.logging.max-amount` limits retained combat entries; raise it carefully on busy servers.
- Verbose combat messages can overwhelm chat. Test each message type and clickable detail button with representative damage sources.
- Grant `divinity.combatlog.cmd.log` separately from `divinity.admin` when players or moderators may inspect their own logs.
- After formatting changes, test console errors and clients using different Minecraft languages or chat-modifying plugins.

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

See [Modules](https://github.com/magemonkeystudio/divinity/wiki/08-Modules) and [Commands and Permissions](https://github.com/magemonkeystudio/divinity/wiki/06-Commands-and-Permissions).
