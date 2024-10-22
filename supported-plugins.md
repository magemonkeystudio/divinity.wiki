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
## MythicMobs
## Leveled Mobs
LevelledMobs can be used for the level plugin hook within `plugins/divinity.engine.yml`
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