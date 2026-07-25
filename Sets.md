# 24 — Sets

Sets group equipment into named collections and grant bonuses when a player wears enough elements.

## Files

- Settings: [modules/sets/settings.yml](../../src/main/resources/modules/sets/settings.yml)
- Set item: [modules/sets/items/wildcat.yml](../../src/main/resources/modules/sets/items/wildcat.yml)

## Commands and permissions

- Alias: sets
- sets reload — divinity.admin

## Configuration and example

elements maps set slots to material lists. bonuses.by-elements-amount activates bonuses at thresholds and can add item stats, damage/defense types, potion effects, and lore.

<details>
<summary>items/wildcat.yml — bundled Wild Cat set</summary>

~~~yaml
name: '&eWild Cat Set'
prefix: '&a&fBroken '
suffix: 'of Wild Cat'
elements:
  helmet:
    materials:
      - GOLDEN_HELMET
    name: '%prefix%Helmet %suffix%'
  chestplate:
    materials:
      - GOLDEN_CHESTPLATE
    name: '%prefix%Chestplate %suffix%'
bonuses:
  by-elements-amount:
    '2':
      item-stats:
        MAX_HEALTH: 10.0
        PVE_DAMAGE: 25
      potion-effects:
        SPEED: 1
~~~

</details>
