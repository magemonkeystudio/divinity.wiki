## Fabled
### Damage Mechanic
* Adds support to use Divinity's custom damage within the damage mechanic.  
* Add the `DIVIINTY_` prefix before the custom damage name.
* Example: `DIVIINTY_cold`
    
![Fabled Damage Mechanic](https://i.imgur.com/e93dQmm.png)
### Attributes
* Custom damage from Divinity can be used within the `/plugins/fabled/attributes.yml` file.
* The 2 stats that support Divinity's custom damage are:
  * `rpgdamage-<damage>`
  * `rpgdefense-<defense>`
#### Example Usage
<pre>
  stats:
    rpgdamage-cold: 'v(a*.05+1)'
    rpgdefense-chaos 'v(a*.05+1)'
</pre>
## McMMO
* The level system supports McMMO power level in the `plugins/divinity/engine.yml` file.
* Set the `player-level-plugin` to McMMO.
## Example Usage
<pre>
compatibility:
  player-level-plugin: McMMO
  player-class-plugin: Fabled
  mob-level-plugin: MythicMobs
</pre>
## MythicMobs
* The mob level system supports MythicMobs in the `plugins/divinity/engine.yml` file.
* Set the `mob-level-plugin` to MythicMobs.
### Example Usage
<pre>
compatibility:
  player-level-plugin: McMMO
  player-class-plugin: Fabled
  mob-level-plugin: MythicMobs
</pre> 
### Weapons & Armor
* Allow mobs from MythicMobs to wear and use armor and weapons from Divinity
* This allows MythicMobs to use the stats from the items created in Divinity
#### Instructions
Follow these steps to get Divinity's items into MythicMobs.
1. Give yourself the divinity item from in game.
2. While holding the item, type `/mm items import <name>`
1. 1. Replace `<name>` with the name you want to give it in MythicMobs
1. 1. This will add the item to MythicMobs equipment folder
1. 1. Now you can add it to your MythicMobs files under equipment.
## Leveled Mobs
LevelledMobs can be used for the level plugin hook within `plugins/divinity/engine.yml` file.
<pre>
compatibility:
  player-level-plugin: LevelledMobs
  player-class-plugin: Fabled
  mob-level-plugin: MythicMobs
</pre>
## Vault
Supports vault for the Sell module and for setting the `/plugins/divinity/worth.yml` file.
## ItemsAdder
When adding items to modules the material option can be prefixed with `ITEMSADDER_` to get the ItemsAdder items.
## Oraxen
When adding items to modules the material option can be prefixed with `ORAXEN_` to get the Oraxen items.