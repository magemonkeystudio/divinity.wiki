## Settings.yml
```yaml
command-aliases: sets

format:
  element:
    active: '%c% %name% &aâœ“'
    inactive: '%c% %name% &câœ—'
  lore:
  - '&8---------------'
  - '%set%:'
  - '%elements%'
  - '%effects%'
```
## Example Item
```yaml
name: '&6Prefix Bonus'
prefix: 'Cold'
suffix: ''
color:
  active: '&e'
  inactive: '&8'
elements:
  coldironchestplate:
    materials:
    - IRON_CHESTPLATE
    name: 'Iron %prefix% Chestplate I'
  coldironleggings:
    materials:
    - IRON_LEGGINGS
    name: 'Iron %prefix% Leggings I'

bonuses:
  by-elements-amount:
    '2':
      lore:
      - '&6- &eCold Damage: &f+1'
      item-stats: {}
      damage-types: {}
      damage-types:
        damage_cold: 1
      defense-types: {}
      potion-effects: {}
```