# 🧿 Divinity Wiki

**Divinity** is a modular Minecraft RPG plugin that handles items, stats, durability, refinement, upgrades, and loot. This wiki provides comprehensive documentation for everything you need to configure and integrate Divinity into your server.

---

## 📘 Getting Started

- [[Installation & Setup|Getting-Started]] — A step-by-step guide to get Divinity running on your server.
- [[Understanding Data Storage|data-db]] — Explains how and where player and plugin data is stored.

---

## 🔐 Integration & Permissions

- [[Commands|commands]] — A complete reference for all admin and player commands.
- [[Permission|permissions]] — A list of all permission nodes for controlling access to commands and features.
- [[PlaceholderAPI Placeholders|placeholders]] — A guide to displaying Divinity data in other plugins like scoreboards and chat.
- [[Supported Plugins|supported-plugins]] — Lists all plugins and services that Divinity is designed to work with.

---

## 🛠️ Troubleshooting & Help

- [[Common Errors & Fixes|troubleshooting]] — A guide to resolving the most frequently encountered issues.
- [[How to Report Bugs|reporting-bugs]] — Provides the correct format and procedure for submitting effective bug reports.

---

## ⚙️ Actions Guide

- [[Actions Config|actions-config]] — Learn how to use Divinity's internal scripting system to create custom events.
- [[Action Executors|action-executors]] — A list of all the commands and effects that can be triggered by an Action.
- [[Action Conditions|action-conditions]] — A list of all the checks that can be used to control when an Action runs.
- [[Target Selectors|target-selectors]] — Explains how to define the players or entities an Action will affect.
- [[Action Target Parameters|action-target-parameters]] — Details the advanced options available for refining your targets.

---

## 🗃️ Configuration Files

---

## 🧩 Modules

- [[arrows|module-arrows]] — Manages custom arrow types, behaviors, and effects.
- [[combat_log|module-combat_log]] — Configure the in-game logging of combat events for players.
- [[consumables|module-consumables]] — Create custom food, potions, and other items that are consumed on use.
- [[custom_items|module-custom_items]] — A guide to defining your own unique items with custom stats and lore.
- [[dismantle|module-dismantle]] — Configure how players can break down items into crafting materials.
- [[drops|module-drops]] — Control custom mob drops and loot tables.
- [[essences|module-essences]] — Defines magical essences used for enchanting or crafting.
- [[extractor|module-extractor]] — Configure how players can extract gems or runes from socketed items.
- [[fortify|module-fortify]] — Set up the system for strengthening and upgrading equipment.
- [[gems|module-gems]] — Create and manage gems that can be socketed into items for powerful bonuses.
- [[identify|module-identify]] — Configure the system for revealing the stats of unidentified items.
- [[item_generator|module-item_generator]] — Control the procedural generation of random loot and treasure.
- [[item_hints|module-item_hints]] — Manage the hints and lore that appear on item tooltips.
- [[loot|module-loot]] — Defines loot chests and other container-based rewards.
- [[magic_dust|module-magic_dust]] — Configure the properties of dust used in refinement and enchanting.
- [[money|module-money]] — Manages the server's economy and integrates with currency plugins.
- [[party|module-party]] — Configure the settings for player parties and group mechanics.
- [[refine|module-refine]] — Control the item refinement process for improving equipment quality.
- [[repair|module-repair]] — Configure custom item repair costs, methods, and mechanics.
- [[runes|module-runes]] — Create and manage runes that grant special abilities when socketed.
- [[sell|module-sell]] — Configure how players can sell items to the server or NPC shops.
- [[sets|module-sets]] — A guide to creating item sets that provide powerful bonuses when worn together.
- [[soulbound|module-soulbound]] — Configure how items can be permanently bound to a player.

### Root Files
- **config.yml**
  - [[divinity|config-divinity]] — High-level plugin settings and version info.
  - [[data|config-data]] — Configure database connections and data saving intervals.
  - [[tiers|config-tiers]] — Define the different item rarity tiers (e.g., Common, Rare, Legendary).
  - [[modules|config-modules]] — Enable or disable specific gameplay modules globally.
  - [[Item Definitions (Sub-Types & Groups)|config-item-definitions]] — Create custom categories and types for items.
  - [[core|config-core]] — Core settings that affect the entire plugin.
- [[data.db|data-db]] — Information on the SQLite database file where local data is stored.
- **engine.yml**
  - [[packets|engine-packets]] — Low-level settings for managing network packets to reduce lag.
  - [[compatibility|engine-compatibility]] — Settings for ensuring compatibility with other server plugins.
  - [[performance|engine-performance]] — Adjust settings to optimize plugin performance and reduce TPS loss.
  - [[attributes|engine-attributes]] — Define custom player attributes and how they are handled.
  - [[combat|engine-combat]] — Configure the core combat mechanics, including damage formulas and effects.
  - [[lore|engine-lore]] — Control the format and appearance of item lore and tooltips.
- [[worth.yml|worth-yml]] — Define the base monetary value for items and materials.

### 📁 item_stats/
- [[ammo.yml|item_stats-ammo]] — Defines stats specific to custom arrows and ammunition.
- [[damage.yml|item_stats-damage]] — Configure all possible damage-related stats for weapons.
- [[defense.yml|item_stats-defense]] — Configure all possible defense-related stats for armor.
- [[hand.yml|item_stats-hand]] — Defines stats related to a player's main-hand and off-hand.
- [[sockets.yml|item_stats-sockets]] — Configure how gem and rune sockets are defined on items.
- [[stats.yml|item_stats-stats]] — Defines all general player stats that can appear on gear (e.g., Strength, Health).

### 📁 lang/
- [[messages_en.yml|lang-messages-en]] — English language file for all player-facing messages.
- [[messages_cn.yml|lang-messages-cn]] — Chinese language file for all player-facing messages.

### 📁 profiles/
- [[gui.profile.yml|profiles-gui-profile]] — Configure the layout and design of player-facing GUIs, like the profile screen.
- [[gui.profiles.yml|profiles-gui-profiles]] — Manages the different available GUI profiles a server can use.
- [[gui.settings.yml|profiles-gui-settings]] — Defines the options available in the GUI settings menu.
- [[settings.yml|profiles-settings]] — Configure the default player-specific settings.