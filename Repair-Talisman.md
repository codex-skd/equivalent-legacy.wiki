# Repair Talisman

> Applies to Equivalent Legacy 1.4.0+ (Minecraft 1.21.1), 1.9.0+ (26.2), 0.0.0-beta.4+ (26.1.2) and 0.0.0-beta.34+ (26.3) (NeoForge).

The **Repair Talisman** slowly repairs your gear for free. Craft it from the three covalence dusts, string and paper. It fits the belt curio slot. For a faster version that consumes EMC, see the [Advanced Repair Talisman](Advanced-Repair-Talisman).

**Hidden abilities**
- Every 20 seconds it repairs one durability point on every damaged, repairable item you carry, at no EMC cost.
- **In this version it only works while equipped in the belt curio slot**; it no longer repairs straight from your backpack.
- It does not repair items that have modes, such as the mod's own tools, and it will not repair your attacking weapon while you are swinging.
- It also still repairs items while stored inside an Alchemical Bag or Alchemical Chest, and on a pedestal it repairs nearby players' gear every 4 seconds.
- In older releases the basic talisman used the 10-second, 4-EMC behaviour; that role now belongs to the Advanced Repair Talisman.

**Server settings:** `server.cooldown.player.basicRepair` (default 400 ticks = 20 seconds, maximum 600 ticks = 30 seconds) and `server.cooldown.pedestal.basicRepair` (default 80 ticks = 4 seconds). A value of `-1` disables that mode.

Items: equivalent_legacy:repair_talisman

Recipes: equivalent_legacy:repair_talisman
