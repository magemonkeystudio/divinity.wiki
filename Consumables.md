# 05 — Consumables

Consumables are food, potions, and other items consumed on use. They can restore health, hunger, saturation, apply effects, and use charges.

## Files

- Settings: [`modules/consumables/settings.yml`](../../src/main/resources/modules/consumables/settings.yml)
- Items: `burger.yml`, `small_health_potion.yml`, `small_loot_potion.yml` in [`items/`](../../src/main/resources/modules/consumables/items/)

## Commands and permissions

Alias: `consumables`, `consumes`. Shared `list`, `get`, `give`, `drop`, and `reload` commands require `divinity.admin`.

## Configuration and example

`consuming.allow-on-full-health` and `allow-on-full-food` decide whether a player can consume at full values.

<details>
<summary><code>items/burger.yml</code> — bundled food item</summary>

```yaml
material: PLAYER_HEAD
name: '&6Burger on a Plate'
tier: common
level:
  min: 1
  max: 3
effects:
  health: 5
  hunger: 5
  saturation: 3
user-requirements-by-level:
  level:
    '1': 10
  class:
    '1': Warrior,Berserker
uses-by-level:
  '1': 1
  '2': 2
  '3': 3
```

</details>
