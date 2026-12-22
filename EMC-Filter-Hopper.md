# EMC Filter Hopper

> Applies to Equivalent Legacy 1.21.1 (1.5.0), 26.1.2 (0.0.0-beta.12), 26.2 (1.10.0) and 26.3 (0.0.0-beta.39). On 1.21.1 the optional tooltip mod is WTHIT instead of Jade.

The **EMC Filter Hopper** works like a vanilla hopper: same shape, facing, redstone lock, 5 slots, cooldown and transfer speed. The difference is that it **only accepts items with an EMC value**: it pulls them from the container above or from item entities, and pushes them into the container it faces.

Items without EMC are rejected on every insertion path: hoppers, pipes, dispensers and item entities cannot put them in.

**How to get it:** 8 Mobius Fuel around 1 vanilla hopper gives 1 filter hopper. It is mined with a pickaxe.

<!-- page -->

**Uses**

- Above a chest that should only store EMC items.
- Pointing into an [Entropy Sink](Entropy-Sinks), to feed it only with EMC items. Do not place it below the sink to collect items without EMC: that only works with a vanilla hopper.

Items: equivalent_legacy:emc_hopper

Recipes: equivalent_legacy:emc_hopper
