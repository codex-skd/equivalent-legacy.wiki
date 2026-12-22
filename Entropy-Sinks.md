# Entropy Sinks

> Applies to Equivalent Legacy 1.21.1 (1.5.0), 26.1.2 (0.0.0-beta.12), 26.2 (1.10.0) and 26.3 (0.0.0-beta.39). On 1.21.1 the optional tooltip mod is WTHIT instead of Jade.

Despite the name, an **Entropy Sink generates EMC**: it burns items with an EMC value and sends the result to neighbouring blocks. It is the automated alternative to burning items by hand in a table.

**How to get them:**

- Basic: 4 obsidian, 4 diamond and 1 furnace.
- Dark: 8 glowstone, 1 Dark Matter and 1 Entropy Sink.
- Red: 8 glowstone, 1 Red Matter and 1 Dark Entropy Sink.

**Using them:** place one and feed items in through any side. You can also keep it supplied automatically with a hopper or any other mod's item injector. Every so often it burns a batch and pushes the EMC to whatever accepts it next to it, such as an [EMC Pipe](EMC-Pipe) or a relay. It is mined with a pickaxe.

**Its interface:** right-clicking opens a menu with **9 item slots** where only burnable items are accepted, an EMC bar showing stored / max, the tier, the owner and its burn stats (burn rate, maximum items per burn and burn interval). A redstone comparator next to it reads the stored EMC level, and Jade (WTHIT on 1.21.1), if installed, shows the stored EMC.

<!-- page -->

**Tiers**

- **Basic:** burns 1 item every second, 50,000 EMC buffer.
- **Dark:** burns 4 items every 0.75 seconds, 200,000 buffer.
- **Red:** burns 16 items every 0.5 seconds, 1,000,000 buffer.

**Hidden abilities**

- The faster you burn, the less efficient it becomes: beyond about 1,000 EMC per second the payout drops, down to a floor, so a single sink cannot be pushed to infinity.
- Items with a custom name, a container with items inside, a container of loot, or a shulker box are ignored. Empty containers (hoppers, chests, barrels...) are accepted.
- Burning an item also teaches it to the owner if they are online.
- It never accepts EMC from pipes; it is a pure source.

**Passing non-EMC items on:** if a vanilla hopper sits directly below the sink, items without EMC that arrive by automation (hoppers, pipes) are passed straight down into that hopper instead of being rejected. Items with EMC are still burned. With no hopper below, or if it is full, they are rejected as before. Manual insertion through the GUI is unchanged.

**[EMC Filter Hopper](EMC-Filter-Hopper)** (`equivalent_legacy:emc_hopper`): works like a vanilla hopper with 5 slots, but only accepts items that have an EMC value, from any source, and pushes into any container. Recipe: a vanilla hopper surrounded by 8 Mobius Fuel.

**Server settings:** generation is scaled by `balance.emc.generationMultiplier` and the efficiency floor by `balance.entropySinks.efficiencyFloor`.

Items: equivalent_legacy:entropy_sink, equivalent_legacy:entropy_sink_dark, equivalent_legacy:entropy_sink_red

Recipes: equivalent_legacy:entropy_sink, equivalent_legacy:entropy_sink_dark, equivalent_legacy:entropy_sink_red
