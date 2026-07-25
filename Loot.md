# 16 — Loot

Loot controls protected loot containers, ownership time, blacklists, holograms, particles, and party drop modes.

## Files

- Settings only: [`modules/loot/settings.yml`](../../src/main/resources/modules/loot/settings.yml)

## Commands and permissions

- Alias: `loot`, `qloot`
- `loot reload` — `divinity.admin`

## Configuration and example

Use `general` to restrict where loot can spawn. `lootbox` controls the visual container; `party.drop-modes.roll-time` controls party rolling.

<details>
<summary><code>settings.yml</code> — bundled loot protections</summary>

```yaml
general:
  protect-drop: true
  air-only: true
  time-to-loot: 300
  entity-blacklist:
    - ARMOR_STAND
  world-blacklist:
    - someworld
    - anotherworld
  spawn-reason-blacklist:
    - SPAWNER
  death-cause-blacklist:
    - LAVA
lootbox:
  holograms:
    enabled: true
party:
  drop-modes:
    roll-time: 15
```

</details>
