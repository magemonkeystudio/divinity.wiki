# 🛠️ Common Errors & Fixes

This page lists frequent setup or runtime issues encountered when using Divinity, along with quick solutions. If you can't resolve your issue here, join our [Discord](https://discord.gg/6UzkTe6RvW) for support.

---

## ❌ Plugin Doesn’t Load

**Error:**  
`Plugin 'Divinity' could not be loaded: ClassNotFoundException or NoClassDefFoundError`

**Fix:**  
- Make sure you are using **Java 17 or higher**.
- Ensure the required **Codex plugin** is installed and loaded first.
- Check that you're using a supported server type: **Spigot** or **Paper**.

---

## ❌ Missing Config Files or Folders

**Symptoms:**  
Files like `worth.yml`, `engine.yml`, or entire folders are missing.

**Fix:**  
- Delete `/plugins/Divinity/` and restart the server to regenerate defaults.
- Make sure the `.jar` file is not corrupted or outdated.
- Ensure the server has file write permissions.

---

## ❌ Placeholders Not Working

**Symptoms:**  
`%divinity_itemstat_strength%` shows as-is in chat or GUI.

**Fix:**
- Confirm that [PlaceholderAPI](https://www.spigotmc.org/resources/6245/) is installed.
- Restart the server after installing Divinity and PlaceholderAPI.
- Check if placeholders are used in a compatible plugin (e.g. TAB, Scoreboard, EssentialsX).

---

## ❌ Items Not Registering in MythicMobs

**Symptoms:**  
MythicMobs can't find imported Divinity items.

**Fix:**
1. Hold the item in your hand.
2. Run: `/mm items import <itemName>`
3. Add the new name to your MythicMobs config under `equipment:` or `drops:`

---

## ❌ Economy Features Not Working

**Symptoms:**  
Selling or pricing items doesn’t work; money is not deducted.

**Fix:**
- Make sure **Vault** is installed and hooked into an economy plugin like EssentialsX Economy or CMI.
- Check `worth.yml` to ensure item values are defined.
- Verify that the `sell` or `repair` modules are enabled in `engine.yml`.

---

## ❌ Items Have No Stats or Appear Blank

**Fix:**
- Confirm the item was created via a module (not just `/give` or `/divinity set`).
- Check the corresponding module’s config files for errors (e.g., missing `material`, `stats`, or `type`).
- Use `/divinity modify` to inspect and fix NBT data manually for testing.

---

## 💡 Still Stuck?

If none of these help, reach out in our [Discord support channel](https://discord.gg/6UzkTe6RvW) and include:
- A paste of your error message (use pastebin or a code block)
- Your server version
- Divinity and Codex version
