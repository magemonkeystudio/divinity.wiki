# 23 — Runes

Runes are socketable potion-style effects such as speed, strength, jump, luck, resistance, and absorption.

## Files

- Settings: [modules/runes/settings.yml](../../src/main/resources/modules/runes/settings.yml)
- Items: rune_absorp.yml, rune_jump.yml, rune_luck.yml, rune_resist.yml, rune_speed.yml, rune_strength.yml in [modules/runes/items/](../../src/main/resources/modules/runes/items/)
- Merchant: [modules/runes/merchant.yml](../../src/main/resources/modules/runes/merchant.yml)

## Commands and permissions

- runes merchant [player] — divinity.runes.cmd.merchant / .merchant.others
- Socket GUI — divinity.runes.gui.user and .gui.merchant
- Shared item commands and reload — divinity.admin

## Configuration and example

socketing.failure.destroy-target is true in the bundled defaults, so a failed socketing attempt destroys the target unless you change it. socket-display, effect, and target-requirements define a rune.

<details>
<summary>items/rune_speed.yml — bundled speed rune</summary>

~~~yaml
material: PRISMARINE_SHARD
name: Rune of Speed
tier: rare
level:
  min: 1
  max: 3
uses-by-level:
  '1': 1
success-rate-by-level:
  '1': '75'
  '2': '30 * %ITEM_LEVEL%'
  '3': '30:50'
socket-display: '&bRune: Speed %ITEM_LEVEL_ROMAN%'
effect: SPEED
target-requirements:
  type:
    - boots
  level:
    '1': '10'
    '2': '20'
    '3': '30'
  module:
    - '*'
  socket: default
~~~

</details>
