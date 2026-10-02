# Watch of Flowing Time

> Applies to Equivalent Legacy 1.1.0+ for Minecraft 1.21.1 (NeoForge).

The **Watch of Flowing Time** controls the flow of time. Craft it from Dark Matter, glowstone, obsidian and a clock.

This item is **disabled by default** in this version. A server admin must turn on `server.items.enableTimeWatch` before it does anything; until then it only reports that it is disabled.

**Hidden abilities**
- **Right-click** cycles its time mode: **Off**, **Fast-Forward** or **Rewind**.
- Press **G** to toggle the ring active and **V** to charge it.
- While active it speeds up nearby blocks and slows nearby mobs, costing a small amount of EMC each tick; the higher the charge, the stronger the effect and the higher the cost.
- With Fast-Forward or Rewind selected it also pushes the world's day/night clock forward or backward.
- Despite fitting the belt curio slot, it does not tick while there; keep it in your hotbar or off-hand.
- On a pedestal it accelerates blocks and slows mobs, and its bonus can be adjusted by sneaking and scrolling while looking at the pedestal.

**Server settings:** `server.items.enableTimeWatch`, `server.effects.timePedestal.bonus` and `server.effects.timePedestal.mobSlowness`.

Items: equivalent_legacy:watch_of_flowing_time

Recipes: equivalent_legacy:watch_of_flowing_time

---
Equivalent Legacy is a fork of [Equivox](https://github.com/Yaskulsky/projecte-26-port) by Yaskulsky, itself based on the MIT-licensed [ProjectE](https://github.com/sinkillerj/ProjectE). Not affiliated with or endorsed by the ProjectE authors.
