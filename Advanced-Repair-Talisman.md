# Advanced Repair Talisman

> Applies to Equivalent Legacy 1.4.0+ (Minecraft 1.21.1), 1.9.0+ (26.2), 0.0.0-beta.4+ (26.1.2) and 0.0.0-beta.34+ (26.3) (NeoForge).

The **Advanced Repair Talisman** is the fast version of the [Repair Talisman](Repair-Talisman). It uses the same model and texture, but glows with an enchantment shimmer.

Its recipe follows the same 3x3 pattern as the basic talisman (low, medium and high covalence dust, string and paper; the pattern also works mirrored), except that **every slot needs 5 items**, for 45 items in total.

**Hidden abilities**
- Every 10 seconds it repairs one durability point on every damaged, repairable item you carry.
- Each point costs a **fixed 4 EMC**, taken from a Klein Star or from collector fuel items (coal, redstone, alchemical coal, Mobius fuel and the other collector fuels) in your inventory or Curios/Regalia slots. If no EMC is available, that item is simply not repaired.
- It fits the same belt curio slot as the basic talisman and has the same restrictions (no mode items, no attacking weapon while swinging).
- It also works inside an Alchemical Bag, charging you for each point. On a pedestal it repairs nearby players' gear every 2 seconds and charges each player's own EMC sources; inside an Alchemical Chest there is no player to pay, so it repairs for free there.
- The fixed 4 EMC cost is not affected by `balance.effectEmcMultiplier`.

**Server settings:** `server.cooldown.player.repair` (default 200 ticks = 10 seconds, maximum 200 ticks) and `server.cooldown.pedestal.repair` (default 40 ticks = 2 seconds). Set `balance.repair.advancedConsumesEmc` to `false` to make it repair for free at full speed.

Items: equivalent_legacy:advanced_repair_talisman

Recipes: equivalent_legacy:advanced_repair_talisman
