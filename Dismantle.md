# Dismantle

Dismantle consumes a configured tool and target item, then returns results from a source table.

## Files

- Settings: `modules/dismantle/settings.yml`
- Tools: `items/tool_armor.yml`, `tool_weapon.yml`
- Results: `source/table_default.yml`

- [Bundled resources on GitHub](https://github.com/magemonkeystudio/divinity/tree/dev/src/main/resources/modules/dismantle)

## Commands and permissions

- `dismantle open [player]` — `divinity.dismantle.cmd.open`
- GUI access — `divinity.dismantle.gui`
- Shared `list`, `get`, `give`, `drop`, and `reload` — `divinity.admin`

## Configuration and example

`gui.item-slots` accepts targets and `result-slots` displays the configured output. Tool `target-requirements` decide what may be dismantled.

## Administrator notes

- Treat source tables as economy configuration. Calculate expected output value before allowing players to dismantle farmable items.
- Require the narrowest target type, level, module, and tier ranges that fit the intended tool.
- Test insufficient charges, invalid targets, full inventories, shift-clicking, disconnects, and GUI cancellation.
- Grant `divinity.dismantle.gui` and `divinity.dismantle.cmd.open` only to the intended groups.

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

See [Modules](https://github.com/magemonkeystudio/divinity/wiki/08-Modules) and [Commands and Permissions](https://github.com/magemonkeystudio/divinity/wiki/06-Commands-and-Permissions).
