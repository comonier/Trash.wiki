# Technical Logic & Data Management
<br>

This page explains how the plugin handles item blocking and where your server data is stored.
<br>

### 🛡️ Anti-AutoLoot Logic
Trash uses a **High-Performance Background Task** (running every 5 ticks). 
<br>
Unlike standard event-based plugins, this task scans player inventories to remove filtered items that were "forced" inside by mob-kill loot systems or direct-add commands.
<br>

### 📁 Data Storage
Player preferences and filters are stored in individual YAML files using the player's **UUID**.
<br>
**Location:** `plugins/Trash/data/<UUID>.yml`
<br>
**Persistence:** Data is loaded when the player joins and saved whenever they close the filter GUI or leave the server.
<br>

---

### 📜 Destruction Logs (Lava)
Every item destroyed via the `/lava` command is logged for administrative audit.
<br>
**Location:** `plugins/Trash/logs/<DD-MM-YYYY>.log`
<br>

### 🧹 Automatic Purge
To save disk space, the plugin automatically scans the logs folder on startup. 
<br>
**Rule:** Any log file older than **5 days** is permanently deleted.
<br>

### ⚙️ Performance Impact
│➜ **Asynchronous Tasks:** Most data saving operations are handled without blocking the main server thread.
<br>
│➜ **Efficient Sets:** Item filtering uses HashSets for O(1) complexity, ensuring zero lag even with 54 items in the filter.
<br>

[[Back to Home|Home]]
