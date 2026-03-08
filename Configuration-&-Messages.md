# 🛠️ Plugin Customization (v1.1)
<br>

The plugin automatically generates localization files on the first run.
<br>

### Files Location
│➜ `plugins/Trash/config.yml`
<br>
│➜ `plugins/Trash/messages_pt.yml`
<br>
│➜ `plugins/Trash/messages_en.yml`
<br>

---

### Config.yml
│➜ **language**: Set to 'pt' or 'en' to switch all system GUIs and alerts.
<br>

### Placeholders
│➜ `%item`: Displays the material name of the blocked or destroyed item.
<br>
│➜ `%player`: Displays the name of the player who blocked the item (used in notification messages).
<br>
│➜ `%date`: Displays the timestamp in incineration messages and logs.
<br>

---

### ⚠️ Localization Note
**IMPORTANT:** Version 1.1 introduced new keys for specialized notifications (`blocked-msg-self` and `blocked-msg-others`). If you are upgrading, you must **delete** your old message files to allow the plugin to generate the new ones with full support for these placeholders.

[[Back to Home|Home]]
