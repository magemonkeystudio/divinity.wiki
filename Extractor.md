# 10 — Extractor

Extractor removes a filled socket and returns the socket item through a GUI.

## Files

- Settings: [`modules/extractor/settings.yml`](../../src/main/resources/modules/extractor/settings.yml)
- Tools: `tool_armor.yml`, `tool_wpn.yml` in [`items/`](../../src/main/resources/modules/extractor/items/)

## Commands and permissions

- `extractor open [player]` — `divinity.extractor.cmd.open`
- GUI access — `divinity.extractor.gui`
- Shared `list`, `get`, `give`, `drop`, and `reload` — `divinity.admin`

## Configuration and example

`extraction.price` sets prices by socket type and category. The tool's level ranges can restrict which target item levels are valid.

<details>
<summary><code>items/tool_armor.yml</code> — bundled extraction tool</summary>

```yaml
material: SHEARS
name: 'Armor Extraction Tool'
tier: common
level:
  min: 1
  max: 3
uses-by-level:
  '1': 1
  '2': 2
  '3': 3
target-requirements:
  type:
    - ARMOR
  level:
    '1': '1:5'
    '2': '6:15'
    '3': '16:30'
  module:
    - '*'
```

</details>
