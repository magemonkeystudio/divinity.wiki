# 15 — Item Hints

Item Hints adds stack counts and optional glow to item displays.

## Files

- Settings only: [`modules/item_hints/settings.yml`](../../src/main/resources/modules/item_hints/settings.yml)

## Commands and permissions

- Alias: `itemhints`, `hints`
- `itemhints reload` — `divinity.admin`

## Configuration and example

`glow.enabled` controls the effect. `ignored-items` can filter vanilla items, materials, names, lore fragments, or module IDs. Packet-based color matching is controlled separately in `engine.yml`.

<details>
<summary><code>settings.yml</code> — bundled hint and glow filters</summary>

```yaml
glow:
  enabled: true
  ignored-items:
    vanilla: false
    by-material:
      - BEDROCK
      - BARRIER
    by-module:
      - 'module name'
hint:
  enabled: true
  format:
    singular: '%name%'
    plural: '%name% &7x%amount%'
```

</details>
