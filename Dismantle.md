# 07 — Dismantle

Dismantle consumes a configured tool and target item, then returns results from a source table.

## Files

- Settings: [`modules/dismantle/settings.yml`](../../src/main/resources/modules/dismantle/settings.yml)
- Tools: [`items/tool_armor.yml`](../../src/main/resources/modules/dismantle/items/tool_armor.yml), `tool_weapon.yml`
- Results: [`source/table_default.yml`](../../src/main/resources/modules/dismantle/source/table_default.yml)

## Commands and permissions

- `dismantle open [player]` — `divinity.dismantle.cmd.open`
- GUI access — `divinity.dismantle.gui`
- Shared `list`, `get`, `give`, `drop`, and `reload` — `divinity.admin`

## Configuration and example

`gui.item-slots` accepts targets and `result-slots` displays the configured output. Tool `target-requirements` decide what may be dismantled.

<details>
<summary><code>items/tool_armor.yml</code> — bundled armor tool</summary>

```yaml
material: SHEARS
name: Armor Dismantle Tool
tier: common
uses-by-level:
  '1': 1
  '2': 2
  '3': 3
level:
  min: 1
  max: 3
target-requirements:
  type:
    - ARMOR
  level:
    '1': 1
  module:
    - '*'
```

</details>
