# Philosopher's Stone

> Applies to Equivalent Legacy 1.1.0+ for Minecraft 1.21.1 (NeoForge).

The Philosopher's Stone is your first real tool. It transmutes the world around you, opens a portable crafting grid, and even rewrites mobs.

**How to get it:** craft it from 4 diamond, 4 redstone dust and 4 glowstone dust (either the cross pattern or its mirror image).

**Controls (default keys):**

- **Right-click a block** to transmute it and a small area around it.
- **Sneak + right-click a fluid source** to transmute the fluid itself.
- **G** cycles the area shape: Cube, Panel or Line.
- **V** raises the charge from 0 to 4; a higher charge means a bigger area, shown on the item's bar.
- **C** opens a portable 3x3 crafting grid.
- **R** fires a randomizer orb: hit a mob and it becomes a random other mob, costing 384 EMC.

<!-- page -->

**Hidden abilities**

- The transmutation area grows with charge: Cube is a full cube, Panel is a flat slice facing the block you hit, and Line runs along the direction you are facing.
- The randomizer orb costs **384 EMC**, taken from your own EMC (or from a Klein Star you carry). It works on both hostile and peaceful mobs, and is a cheap way to reroll a bad spawn.
- The crafting grid is available anywhere, even in mid-air, and can be used to craft items on the spot.
- It also transmutes blocks that normally open a screen when clicked, such as signs and chests, as long as you are not sneaking.

**Server settings:** world transmutation can be switched off with `balance.philosophersStone.worldTransmute`, the mob randomizer with `balance.philosophersStone.mobRandomizer`, and projectile timing with `server.cooldown.player.projectile` (1 second by default).

Items: equivalent_legacy:philosophers_stone

Recipes: equivalent_legacy:philosophers_stone, equivalent_legacy:philosophers_stone_alt

---
Equivalent Legacy is a fork of [Equivox](https://github.com/Yaskulsky/projecte-26-port) by Yaskulsky, itself based on the MIT-licensed [ProjectE](https://github.com/sinkillerj/ProjectE). Not affiliated with or endorsed by the ProjectE authors.
