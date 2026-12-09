# Classic Settings

> Applies to Equivalent Legacy 1.4.0+ (Minecraft 1.21.1), 1.9.0+ (26.2), 0.0.0-beta.4+ (26.1.2) and 0.0.0-beta.34+ (26.3) (NeoForge).

These options existed before the survival balance system and still work on their own. They live in `server.toml` (items, difficulty, effects, cooldowns and misc), except the common crafting keys, which live in `common.toml`. They are **not** affected by `balance.enabled`.

A default marked **(changed)** differs from older versions of this mod, so review it if you are migrating an existing pack.

<!-- page -->

**Difficulty.** These keys tune how dangerous the mod feels. `katarDeathAura` is the damage of the Katar extra function. `covalenceLoss` is the ratio of EMC you get back when burning an item, and `covalenceLossRounding` decides how values below 1 EMC are rounded.

| Key | Default | What it does |
| --- | --- | --- |
| `difficulty.offensiveAbilities` | `false` | Gem Armor offensive abilities (helmet zap, chestplate explosion). |
| `difficulty.katarDeathAura` | `12.0` **(changed)** | Damage dealt by the [Red Katar](Red-Katar) extra function. |
| `difficulty.covalenceLoss` | `0.5` **(changed)** | Ratio of EMC received when burning an item; `1.0` returns the full cost. |
| `difficulty.covalenceLossRounding` | `true` | If on, a burn value under 1 EMC rounds up to 1; if off, it rounds down to 0. |

<!-- page -->

**Items.** Item toggles that are independent of the balance system.

| Key | Default | What it does |
| --- | --- | --- |
| `items.pickaxeAoeVeinMining` | `false` | Makes the Dark/Red Matter Pick/Star vein-mine all ores in an area around you (pre-1.4.4 behaviour). |
| `items.harvBandIndirect` | `false` | Lets the Harvest Goddess Band grow grass, flowers and moss indirectly. |
| `items.disableAllRadiusMining` | `false` | Disables all radius-based mining (right click of tools). |
| `items.enableTimeWatch` | `false` **(changed)** | Enables the [Watch of Flowing Time](Watch-of-Flowing-Time). |
| `items.opEvertide` | `false` | Lets the [Evertide Amulet](Evertide-Amulet) place water in dimensions where water evaporates, such as the Nether. |

<!-- page -->

**Effects.** Passive effects of the Dark Matter Pedestal and the Interdiction Torch.

| Key | Default | What it does |
| --- | --- | --- |
| `effects.timePedBonus` | `4` | Maximum bonus ticks the Watch of Flowing Time can apply from a pedestal (`0`-`15`). |
| `effects.timePedMobSlowness` | `0.5` | Factor the Watch of Flowing Time slows mobs by in a pedestal; `1.0` is no slowdown. |
| `effects.interdictionMode` | `true` | If on, the [Interdiction Torch](Interdiction-Torch) only affects hostile mobs and projectiles. |

<!-- page -->

**Cooldowns** *(changed)*. All values are in ticks, so `20` is one second. `-1` disables the functionality and `0` allows the action every tick, which can hurt your TPS if used on automatic features. The pedestal cooldowns were **doubled** compared to older versions; the player cooldowns are now ten seconds for the Advanced Repair Talisman, heal and feed, while the basic Repair Talisman uses its own slower cooldown.

| Pedestal key | Default | What it does |
| --- | --- | --- |
| `cooldown.pedestal.archangel` | `80` | Delay between Archangel Smite arrows. |
| `cooldown.pedestal.basicRepair` | `80` | Delay between basic Repair Talisman attempts. |
| `cooldown.pedestal.body` | `20` | Delay between Body Stone heals. |
| `cooldown.pedestal.evertide` | `40` | Delay between Evertide Amulet attempts to start rain. |
| `cooldown.pedestal.harvest` | `20` | Delay between Harvest Goddess growth and harvest. |
| `cooldown.pedestal.ignition` | `80` | Delay between Ignition Ring attempts to set entities on fire. |
| `cooldown.pedestal.life` | `10` | Delay between Life Stone food and hunger heals. |
| `cooldown.pedestal.repair` | `40` | Delay between Advanced Repair Talisman attempts. |
| `cooldown.pedestal.swrg` | `140` | Delay between SWRG attempts to smite mobs. |
| `cooldown.pedestal.soul` | `20` | Delay between Soul Stone heals. |
| `cooldown.pedestal.volcanite` | `40` | Delay between Volcanite Amulet attempts to stop rain. |
| `cooldown.pedestal.zero` | `80` | Delay between Zero Ring attempts to extinguish entities and freeze ground. |

| Player key | Default | What it does |
| --- | --- | --- |
| `cooldown.player.projectile` | `20` | Cooldown for firing projectiles. |
| `cooldown.player.gemChest` | `0` | Cooldown for the Gem Chestplate explosion. |
| `cooldown.player.repair` | `200` | Delay between Advanced Repair Talisman attempts from the inventory. |
| `cooldown.player.basicRepair` | `400` | Delay between basic Repair Talisman attempts from the inventory (maximum `600`). |
| `cooldown.player.heal` | `200` | Delay between heal attempts from the inventory (Soul Stone, Life Stone, Gem Helmet). |
| `cooldown.player.feed` | `200` | Delay between feed attempts from the inventory (Body Stone, Life Stone, Gem Helmet). |

<!-- page -->

**Misc and common crafting.** `misc` is in `server.toml`; the crafting keys are in `common.toml`.

| Key | Default | What it does |
| --- | --- | --- |
| `misc.unsafeKeyBinds` | `false` | If off, your hand must be empty to ready or trigger Gem Armor offensive abilities. |
| `misc.lookingAtDisplay` | `true` | Shows the EMC value of blocks you look at in Jade, TOP or WTHIT. |
| `debugLogging` | `false` | Enables more verbose debug logging. |
| `crafting.craftableTome` | `false` | Enables crafting the Tome of Knowledge. |
| `crafting.fullKleinStars` | `true` **(changed)** | Requires full Omega [Klein Stars](Klein-Stars) in the Tome of Knowledge and Gem Armor recipes, as EE2 did. |
