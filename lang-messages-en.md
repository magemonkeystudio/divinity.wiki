# 🌐 language.yml

This file defines all messages used by Divinity, including command descriptions, tooltips, notifications, and error prompts. You can fully customize the text or translate it into other languages.

---

## ⚙️ How Language Files Work

- Divinity loads messages from `language.yml` located in the plugin’s main folder.
- The file is parsed using Codex’s `CommentedLanguageConfig`, which maps YAML keys to message strings.
- Messages can include formatting codes, placeholders (like `%item%` or `%value%`), and optional parameters for advanced effects like action bars or titles.

---

## 🌍 Setting the Active Language File

By default, Divinity uses:
```java
new CommentedLanguageConfig(plugin, "language.yml")
```
To change the active language:
- Replace `language.yml` with `messages_fr.yml`, `messages_cn.yml`, etc. in your config loader if you've implemented multi-language support.
- If you're using multiple profiles or dynamic locale switching, make sure you reload the config at runtime for the correct file.

> 🔒 Do not rename or remove the default `language.yml` unless you’ve set up a replacement in the plugin's source code.

---

## 📘 Message Example (Partial)

```yaml
Command:
  Modify:
    List:
    - '{message: ~prefix: false;}&8&m-----------&8&l[ &aQuantum RPG &7- &aModify &8&l]&8&m-----------'
    - '&2> &a/qrpg modify name <Name> &7- Change display name of the item.'
    - '&2> &a/qrpg modify lore add [text] [line] &7- Add lore line.'
    - '&2> &a/qrpg modify lore del [line] &7- Remove lore line.'
    - '&2> &a/qrpg modify lore clear &7- Clear item lore.'
    - '&2> &a/qrpg modify flag add <flag> &7- Add a flag to item.'
    - '&2> &a/qrpg modify flag del <flag> &7- Remove a flag from the item.'
    - '&2> &a/qrpg modify enchant <enchantment> <level> &7- Enchants/Disenchants the item.'
    - '&2> &a/qrpg modify potion <effect> <level> <duration> [ambient(true/false)] [particles(true/false)] [icon(true/false)] &7- Modify potion effects.'
    - '&2> &a/qrpg modify color <r,g,b> &7- Change the color of leather armor or potion.'
    Desc: Modify an item.
    Done: Done!
```

---

## 💬 Placeholder Notes

Many messages support placeholders such as:
- `%item%`, `%player%`, `%amount%`, `%stat%`, `%time%`, `%level%`
- Special flags like `{message: ~prefix: false;}` suppress the plugin prefix

Use these placeholders to dynamically display values from commands, items, or system feedback.

---

Let me know when you're ready for the full file dump inside YAML or if you want the rest split into sections (like Command, Socketing, Errors, etc.)
