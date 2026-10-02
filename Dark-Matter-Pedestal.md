# Dark Matter Pedestal

> Applies to Equivalent Legacy 1.1.0+ for Minecraft 1.21.1 (NeoForge).

The Dark Matter Pedestal runs one item's passive power for you, automatically, in a 4-block radius. Put a ring, amulet or stone on it, switch it on, and it keeps working without you holding it.

**How to get it:** 4 Red Matter and 5 Dark Matter Blocks.

**Using it:**

- Right-click the empty pedestal with an item to place it.
- Right-click with an empty hand to toggle it on and off.
- Hit the pedestal to pop the item back out, or use a redstone pulse to toggle it.
- A redstone comparator reads 15 when the pedestal is active.

<!-- page -->

**What works on it**

- **Archangel's Smite** fires arrows at nearby mobs.
- **Body Stone** feeds nearby players; **Soul Stone** heals them; **Life Stone** does both.
- **Evertide Amulet** starts rain, **Volcanite Amulet** stops it.
- **Harvest Goddess Band** grows and harvests crops.
- **Ignition Ring** sets mobs on fire; **Zero Ring** freezes the area and puts out fires.
- **Repair Talisman** repairs nearby players' items.
- **Swiftwolf's Rending Gale** calls lightning on mobs.
- **Black Hole Band** and **Void Ring** pull in item drops and dump them into adjacent inventories.
- **Mind Stone** absorbs nearby experience orbs.
- **Watch of Flowing Time** speeds up nearby blocks and slows mobs.

<!-- page -->

**Hidden abilities**

- Every effect has its own delay between activations. In this version those delays are doubled, so pedestals are support tools rather than free factories.
- The pedestal itself emits light and is very hard to break.
- Sneak and scroll while looking at a pedestal holding a Watch of Flowing Time to fine-tune its speed bonus.

**Server settings:** each effect's delay is set under `server.cooldown.pedestal.*`; the Watch uses `server.effects.timePedBonus` and `server.effects.timePedMobSlowness`.

Items: equivalent_legacy:dm_pedestal

Recipes: equivalent_legacy:dm_pedestal

---
Equivalent Legacy is a fork of [Equivox](https://github.com/Yaskulsky/projecte-26-port) by Yaskulsky, itself based on the MIT-licensed [ProjectE](https://github.com/sinkillerj/ProjectE). Not affiliated with or endorsed by the ProjectE authors.
