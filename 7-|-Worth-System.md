# Worth System

Main file: `plugins/Divinity/worth.yml`

## What this page is for

This page explains the difference between an item's base value and the feature that spends or displays that value. `worth.yml` owns the number; Sell, Drops, Loot, or item generation may consume it.

## Configuration files

- `worth.yml` — base values used by the worth calculator.
- `modules/sell/settings.yml` — selling GUI and sell flow.
- `modules/drops/` and `modules/loot/` — reward content that may use values or multipliers.

The worth system assigns a base monetary value to materials and items. Modules such as Sell, Loot, Drops, and item generation can use that value when calculating rewards or prices.

## Configuration model

Add a material or item rule under `worth.yml` and give it the value expected by your economy. Keep values consistent with the currency plugin used by the server.

The file is intentionally separate from the Sell module: `worth.yml` defines value, while the Sell module defines how players access selling and how the result is presented.

## Practical guidance

- Start with values for common materials, drops, and custom items.
- Check whether a module applies a multiplier before changing the base value.
- Test selling, generated loot, and any item with `SALE_PRICE` after edits.
- Treat values as gameplay balance, not as a real-world currency conversion.
