# 08 — Drops

Drops connects mob/entity conditions to reward tables and permission-based multipliers.

## Files

- Settings: [`modules/drops/settings.yml`](../../src/main/resources/modules/drops/settings.yml)
- Mob rules: [`mobs/animals.yml`](../../src/main/resources/modules/drops/mobs/animals.yml), `monsters.yml`
- Reward tables: `table_experience.yml`, `table_gems.yml`, `table_money.yml`, `table_multi.yml` in [`tables/`](../../src/main/resources/modules/drops/tables/)

## Commands and permissions

- `drops drop <world> <x> <y> <z> <item-id> [level|range] [amount]` — `divinity.admin`
- `drops give <player> <item-id> [level|range] [amount]` — `divinity.admin`
- `drops reload` — `divinity.admin`

## Configuration and example

`multipliers` maps permission groups to reward multipliers. Mob files choose vanilla or MythicMobs sources and attach one or more tables.

<details>
<summary><code>mobs/animals.yml</code> — bundled animal drop rule</summary>

```yaml
chance: 5.0
roll-once: true
vanilla-mobs:
  - 'ANIMAL'
mythic-mobs: []
prevent-from: []
drop-tables:
  - table_gems
```

</details>
