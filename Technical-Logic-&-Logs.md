# ⚙️ Technical Logic & Data Management (v1.1)
<br>

This page explains how the plugin handles item blocking and how data is managed to ensure peak performance.
<br>

### 🛡️ Human Dispenser Logic (New in 1.1)
Trash now uses a **High-Priority Event Interceptor** (`EntityPickupItemEvent`) instead of background tasks. 
<br>
**Mechanism:** When a player attempts to pick up a filtered item, the plugin cancels the event, sets a 40-tick pickup delay, and applies a **Velocity Vector** to the item. 
<br>
**Result:** The item is physically "ejected" away with a dispenser sound, preventing it from ever entering the inventory. This is 100% safer than the old deletion method.
<br>

### 📁 Data Storage & Persistence
Player preferences and filters are stored in individual YAML files using the player's **UUID**.
<br>
**Location:** `plugins/Trash/data/<UUID>.yml`
<br>
**Persistence:** Data is loaded when the player joins and saved whenever they close the filter GUI, leave the server, or use `/trash reload`.
<br>

---

### 📜 Destruction Logs (Lava)
Every item destroyed via the `/lava` command is logged for administrative audit.
<br>
**Location:** `plugins/Trash/logs/<YYYY-MM-DD>.log`
<br>

### 🧹 Automatic Purge
To save disk space, the plugin automatically scans the logs folder on startup. 
<br>
**Rule:** Any log file older than **7 days** is permanently deleted (updated from 5 days).
<br>

### ⚙️ Performance Impact
│➜ **Event-Based:** No more background tasks. The plugin only works when an item is actually touched, ensuring **0.0ms** tick impact when idle.
<br>
│➜ **Safe Layouts:** Slot positions are preserved using integer mapping, preventing inventory "scrambling" during data save/load.
<br>
│➜ **Asynchronous Message Handling:** Complex messages and logs are processed without blocking the main server thread.
<br>

[[Back to Home|Home]]
