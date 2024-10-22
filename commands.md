These are the base commands, you can find [modules](module) specific commands on the [modules](module) pages.

> The commands for setting stats to items is only meant for testing purposes. Make the items your players will receive within the Divinity [modules](modules).

* `/divinity buff [player] [damage/defense/stat] [id] [amount] [duration]`
  * Add specified attribute buff to a player.
  * Permission: `divinity.admin`
* `/divinity modify`
  * Modify meta of item in hand.
  * Permission: `divinity.admin`
* `/divinity set stat <type> <value> <position>`
  * Set the attribute stat to the item.
  * Permission: `divinity.admin`
* `/divinity set level <number> <position>`
  * Add level requirements to the item.
  * Permission: `divinity.admin`
* `/divinity set class <class1,class2,etc> [position]`
  * Add class requirements to the item.
  * Permission: `divinity.admin`
* `/divinity set damage <type> <min> <max> [position]`
  * Add the damage type to the item.
  * Permission: `divinity.admin`
* `/divinity set defense <type> value> [position]`
  * Add the defense type to the item.
  * Permission: `divinity.admin`
* `/divinity set ammo <type> [position]`
  * Add the ammo type to the bow or crossbow.
  * Permission: `divinity.admin`
* `/divinity hand <type> [position]`
  * Set the hand type to item, `one` or `two` handed.
  * Permission: `divinity.admin`
* `/divinity set socket <type> [position]`
  * Add an empty slot to the item.
  * Permission: `divinity.admin`
* `/divinity reload`
  * Reload the plugin.
  * Permission: `divinity.admin`