## Core Plugin Settings
<pre>
core:
  lang: en
  command-aliases: quantumrpg,qrpg
  prefix: QuantumRPG
</pre>
## Database Settings
<pre>
data:
  auto-save: 15
  storage:
    type: sqlite
    username: none
    password: none
    host: none
    database: none
  purge:
    enabled: false
    days: 60
</pre>
## Custom Tiers
Tiers can be used to help you sort your items, drops and provide a global name and lore format.
<pre>
tiers:
  # Tier identifier. Must be unique.
  default:
    # Tier color.
    color: '&7'
    # Tier name. Use %TIER_COLOR% to insert color.
    # All items linked with tiers can use there tier placeholders in name and lore:
    # - %TIER_COLOR% - Tier color.
    # - %TIER_NAME% - Tier name (color is included if you put it).
    name: '%TIER_COLOR%Default'
  cursed:
    color: '&4'
    name: '%TIER_COLOR%Cursed'
  common:
    color: '&r&f'
    name: '%TIER_COLOR%Common'
  rare:
    color: '&a'
    name: '%TIER_COLOR%Rare'
  superior:
    color: '&9'
    name: '%TIER_COLOR%Superior'
  fabled:
    color: '&e'
    name: '%TIER_COLOR%Fabled'
  eternal:
    color: '&6'
    name: '%TIER_COLOR%Eternal'
  mythic:
    color: '&5'
    name: '%TIER_COLOR%Mythic'
</pre>
## Plugin Modules
Enable/Disable plugin modules.
<pre>
modules:
  item_hints:
    enabled: true
    name: Item Hints
  classes:
    enabled: true
    name: Classes
  gems:
    enabled: true
    name: Gems
  essences:
    enabled: true
    name: Essences
  runes:
    enabled: true
    name: Runes
  consumables:
    enabled: true
    name: Consumables
  arrows:
    enabled: true
    name: Arrows
  sets:
    enabled: true
    name: Sets
  active_items:
    enabled: true
    name: Active Items
  item_generator:
    enabled: true
    name: Item Generator
  refine:
    enabled: true
    name: Refine
  fortify:
    enabled: true
    name: Fortify
  identify:
    enabled: true
    name: Identify
  magic_dust:
    enabled: true
    name: Magic Dust
  soulbound:
    enabled: true
    name: Soulbound
  repair:
    enabled: true
    name: Repair
  dismantle:
    enabled: true
    name: Dismantle
  extractor:
    enabled: true
    name: Extractor
  party:
    enabled: true
    name: Party
  loot:
    enabled: true
    name: Loot
  drops:
    enabled: true
    name: Drops
  sell:
    enabled: true
    name: Sell
  combat_log:
    enabled: true
    name: Combat Log
</pre>
## Custom Item Groups
When creating your items in the item generator in the item blacklist and whitelist you can specify groups of items, instead of having to add every item.
<pre>
item-sub-types:
  # Group identifier. Must be unique.
  axe:
    # Localized group name.
    name: Axe
    # List of materials this group contains. Many groups can contain the same materials if you need it.
    # Bukkit Materials List: - <span>[https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html HERE]</span> -
    materials:
    - WOODEN_AXE
    - GOLDEN_AXE
    - IRON_AXE
    - DIAMOND_AXE
    - STONE_AXE
  sword:
    name: Sword
    materials:
    - WOODEN_SWORD
    - GOLDEN_SWORD
    - IRON_SWORD
    - DIAMOND_SWORD
    - STONE_SWORD
  shears:
    name: Shears
    materials:
    - SHEARS
  shovel:
    name: Shovel
    materials:
    - WOODEN_SHOVEL
    - GOLDEN_SHOVEL
    - IRON_SHOVEL
    - DIAMOND_SHOVEL
    - STONE_SHOVEL
  pickaxe:
    name: Pickaxe
    materials:
    - WOODEN_PICKAXE
    - GOLDEN_PICKAXE
    - IRON_PICKAXE
    - DIAMOND_PICKAXE
    - STONE_PICKAXE
  hoe:
    name: Hoe
    materials:
    - WOODEN_HOE
    - GOLDEN_HOE
    - IRON_HOE
    - DIAMOND_HOE
    - STONE_HOE
  helmet:
    name: Helmet
    materials:
    - GOLDEN_HELMET
    - IRON_HELMET
    - DIAMOND_HELMET
    - CHAINMAIL_HELMET
    - LEATHER_HELMET
    - TURTLE_HELMET
  chestplate:
    name: Chestplate
    materials:
    - GOLDEN_CHESTPLATE
    - IRON_CHESTPLATE
    - DIAMOND_CHESTPLATE
    - CHAINMAIL_CHESTPLATE
    - LEATHER_CHESTPLATE
  leggings:
    name: Leggings
    materials:
    - GOLDEN_LEGGINGS
    - IRON_LEGGINGS
    - DIAMOND_LEGGINGS
    - CHAINMAIL_LEGGINGS
    - LEATHER_LEGGINGS
  boots:
    name: Boots
    materials:
    - GOLDEN_BOOTS
    - IRON_BOOTS
    - DIAMOND_BOOTS
    - CHAINMAIL_BOOTS
    - LEATHER_BOOTS
  elytra:
    name: Elytra
    materials:
    - ELYTRA
  shield:
    name: Shield
    materials:
    - SHIELD
  bow:
    name: Bow
    materials:
    - BOW
  fishing_rod:
    name: Fishing Rod
    materials:
    - FISHING_ROD
  trident:
    name: 'Trident'
    materials:
    - TRIDENT
</pre>
## Global Item Groups
When creating your items in the item generator in the item blacklist and whitelist you can specify groups of items, instead of having to add every item.
<pre>
item-groups:
  # Item listed here will be defined as weapons and will have all weapon effects.
  # Items with weapon stats (like damage) not listed here will not work.
  WEAPON:
    # Localized group name.
    name: Weapon
    # List of materials this group contains. Do NOT inclide the same materials in different groups.
    # Bukkit Materials List: - HERE -
    materials:
    - WOODEN_SWORD
    - WOODEN_AXE
    - STONE_SWORD
    - STONE_AXE
    - GOLDEN_SWORD
    - GOLDEN_AXE
    - IRON_SWORD
    - IRON_AXE
    - DIAMOND_SWORD
    - DIAMOND_AXE
    - SHEARS
    - FISHING_ROD
    - BOW
    - CROSSBOW
    - TRIDENT
  TOOL:
    name: Tool
    materials:
    - WOODEN_HOE
    - WOODEN_AXE
    - WOODEN_SHOVEL
    - WOODEN_PICKAXE
    - STONE_HOE
    - STONE_AXE
    - STONE_SHOVEL
    - STONE_PICKAXE
    - GOLDEN_HOE
    - GOLDEN_AXE
    - GOLDEN_SHOVEL
    - GOLDEN_PICKAXE
    - IRON_HOE
    - IRON_AXE
    - IRON_SHOVEL
    - IRON_PICKAXE
    - DIAMOND_HOE
    - DIAMOND_AXE
    - DIAMOND_SHOVEL
    - DIAMOND_PICKAXE
    - SHEARS
    - FISHING_ROD
  ARMOR:
    name: Armor
    materials:
    - LEATHER_HELMET
    - LEATHER_CHESTPLATE
    - LEATHER_LEGGINGS
    - LEATHER_BOOTS
    - GOLDEN_HELMET
    - GOLDEN_CHESTPLATE
    - GOLDEN_LEGGINGS
    - GOLDEN_BOOTS
    - CHAINMAIL_HELMET
    - CHAINMAIL_CHESTPLATE
    - CHAINMAIL_LEGGINGS
    - CHAINMAIL_BOOTS
    - IRON_HELMET
    - IRON_CHESTPLATE
    - IRON_LEGGINGS
    - IRON_BOOTS
    - DIAMOND_HELMET
    - DIAMOND_CHESTPLATE
    - DIAMOND_LEGGINGS
    - DIAMOND_BOOTS
    - SHIELD
    - ELYTRA
    - TURTLE_HELMET
</pre>