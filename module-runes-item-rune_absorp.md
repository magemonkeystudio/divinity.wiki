# 🪄 Rune of Absorption

This rune grants the **Absorption** effect when socketed into a chestplate. Rune level determines the strength of the effect.

---

## 🔧 Configuration

```yaml
material: PLAYER_HEAD
name: Rune of Absorption
lore:
  - '&7Grants &fAbsorption %ITEM_LEVEL_ROMAN% &7effect'
item-flags:
  - '*'
tier: common
level:
  min: 1
  max: 2
uses-by-level:
  '1': 1
success-rate-by-level:
  '1': '75'
  '2': '30 * %ITEM_LEVEL%'
  '3': '30:50'
socket-display: '&bRune: Absorption %ITEM_LEVEL_ROMAN%'
effect: ABSORPTION
skull-hash: 'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvZmM2YmQ3ZjI1YWMxMzI4YzNmNjViMWVlMDIzZmE2YWUyMzExODg0YjU1MzE3N2Y5ZjI0ZTIxNDY0ZWQzZmYyIn19fQ=='
target-requirements:
  type:
    - chestplate
  level:
    '1': '10'
    '2': '20'
    '3': '30'
  module:
    - '*'
  socket: default
```

---

[← Back to Runes Module](module-runes)
