# Stellar Condenser

> Applies to Equivalent Legacy 1.1.0+ for Minecraft 1.21.1 (NeoForge).

The Stellar Condenser is not an item condenser at all. It harvests the **death echo** of mobs: when something dies near it, its life force is turned into EMC for the player who placed it.

**How to get it:** 4 glowstone, 4 Ender Eyes and 1 diamond block.

**Using it:** place it near where mobs die, within a radius of **12 blocks**. The owner is set when you place the block, and only that player receives the EMC. If the owner is online the EMC is paid straight into their pool; if not, it waits inside the block until they return.

<!-- page -->

**Hidden abilities**

- Bosses such as the Wither and Ender Dragon are worth a large amount, but only pay once every 10 minutes.
- Common mobs are worth less; the more dangerous the mob, the more it pays.
- A single condenser claims each kill, so two overlapping ones do not double-dip.
- There is a soft cap on how much non-boss EMC can be earned per minute, so mass mob farms give diminishing returns.
- It only *outputs* EMC. It can feed relays or pipes next to it, but it will not accept EMC from them.

**Server settings:** generation is scaled by `balance.emc.generationMultiplier` and the per-minute cap by `balance.stellarCondenser.softCapPerMinute`.

Items: equivalent_legacy:stellar_condenser

Recipes: equivalent_legacy:stellar_condenser

---
Equivalent Legacy is a fork of [Equivox](https://github.com/Yaskulsky/projecte-26-port) by Yaskulsky, itself based on the MIT-licensed [ProjectE](https://github.com/sinkillerj/ProjectE). Not affiliated with or endorsed by the ProjectE authors.
