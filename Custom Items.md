# 06 — Custom Items

Custom Items is the simplest content module: define static items that do not need a specialized module.

## Files

- Settings: [`modules/custom_items/settings.yml`](../../src/main/resources/modules/custom_items/settings.yml)
- Items: [`items/basic.yml`](../../src/main/resources/modules/custom_items/items/basic.yml)

## Commands and permissions

Alias: `customitems`. Shared `list`, `get`, `give`, `drop`, and `reload` commands require `divinity.admin`.

## Configuration and example

Use item flags, enchantments, color, lore, and the normal tier/name fields. Static items can still be used as targets or ingredients in other modules.

<details>
<summary><code>items/basic.yml</code> — bundled static item</summary>

```yaml
name: 'Basic Item'
lore: []
material: IRON_INGOT
color: -1,-1,-1
unbreakable: true
item-flags: []
enchantments:
  sharpness: 4
```

</details>
