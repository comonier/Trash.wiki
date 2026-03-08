# 🛠️ FAQ & Troubleshooting (v1.1)
<br>

Common questions and solutions for Trash plugin users.
<br>

### │➜ Items are still entering my inventory!
**Cause:** You probably have another "Auto-Pickup" or "Teleport Drop to Inv" plugin.
<br>
**Solution:** Trash uses `LOWEST` priority to block items, but some custom "Auto-Loot" systems bypass events. Make sure Trash is the only plugin managing item collection for those specific items.
<br>

### │➜ Why are my notification messages not showing?
**Check 1:** Make sure you have `/to` and `/ta` enabled (they are ON by default).
<br>
**Check 2:** If you just updated to v1.1, you **MUST** delete the `messages_pt.yml` and `messages_en.yml` files. The new system cannot read old v1.0 files.
<br>

### │➜ The items in my filter moved position!
**Cause:** This only happens if you are using an old version (v1.0).
<br>
**Solution:** Upgrade to v1.1. The new data engine saves the exact slot index (0-53) for every item, ensuring your layout stays perfect forever.
<br>

### │➜ Does it work with Hoppers or Chests?
**Answer:** No. Trash is designed exclusively for **Players**. It manages what players pick up from the ground or mob drops. It does not interfere with hoppers, dispensers, or storage systems.
<br>

### │➜ Can I use HEX colors in messages?
**Answer:** Yes! Trash supports standard MiniMessage and Legacy color codes (e.g., `&6` or `§a`).
<br>

[[Back to Home|Home]]
