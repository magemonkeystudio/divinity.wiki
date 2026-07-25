# 14 — Item Generator

Item Generator creates procedural items from material pools, tiers, names, stats, damage, defenses, sockets, and skills.

## Files

- Settings: [`modules/item_generator/settings.yml`](../../src/main/resources/modules/item_generator/settings.yml)
- Templates: [`items/common.yml`](../../src/main/resources/modules/item_generator/items/common.yml)

## Commands and permissions

- Alias: `itemgenerator`, `itemgen`
- Shared `list`, `get`, `give`, `drop`, and `reload` — `divinity.admin`
- Generator commands accept an optional material after the level and amount arguments.

## Configuration and example

The `common.yml` template uses placeholders such as `%BASE_NAME%`, `%GENERATOR_STATS%`, and `%GENERATOR_SOCKETS_GEM%`. The `generator` section controls prefix/suffix chances and available materials.

<details>
<summary><code>items/common.yml</code> — bundled generator template</summary>

```yaml
name: '%BASE_NAME% %prefix_tier% %prefix_material% %item_type% %suffix_tier%'
lore:
  - '%BASE_LORE%'
  - '&7Tier: %TIER_NAME%'
  - '&7Level: &f%ITEM_LEVEL%'
  - '%GENERATOR_STATS%'
  - '%GENERATOR_SOCKETS_GEM%'
  - '%GENERATOR_SOCKETS_ESSENCE%'
  - '%GENERATOR_SOCKETS_RUNE%'
unbreakable: true
item-flags:
  - '*'
tier: common
level:
  min: 1
  max: 50
generator:
  prefix-chance: 100.0
  suffix-chance: 100.0
```

</details>
