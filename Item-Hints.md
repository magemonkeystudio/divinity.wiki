# Item Hints

Item Hints adds stack counts and optional glow to item displays.

## Files

- Settings only: `modules/item_hints/settings.yml`

- [Bundled resources on GitHub](https://github.com/magemonkeystudio/divinity/tree/dev/src/main/resources/modules/item_hints)

## Commands and permissions

- Alias: `itemhints`, `hints`
- `itemhints reload` — `divinity.admin`

## Configuration and example

`glow.enabled` controls the effect. `ignored-items` can filter vanilla items, materials, names, lore fragments, or module IDs. Packet-based color matching is controlled separately in `engine.yml`.

## Administrator notes

- Colored glow depends on packet handling in `engine.yml`; test conflicts with protocol, scoreboard-team, glow, and packet plugins.
- Keep ignored-name and ignored-lore filters specific so unrelated items are not silently excluded.
- Large numbers of dropped glowing items can increase client and packet load; test busy farms and loot events.
- Reload after filter changes and verify both new and already dropped items.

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

See [Modules](https://github.com/magemonkeystudio/divinity/wiki/08-Modules) and [Commands and Permissions](https://github.com/magemonkeystudio/divinity/wiki/06-Commands-and-Permissions).
