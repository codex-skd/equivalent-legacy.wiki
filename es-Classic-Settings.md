# Ajustes clásicos

> Aplica a Equivalent Legacy 1.4.0+ (Minecraft 1.21.1), 1.9.0+ (26.2), 0.0.0-beta.4+ (26.1.2) y 0.0.0-beta.34+ (26.3) (NeoForge).

Estas opciones existían antes del sistema de balance de supervivencia y siguen funcionando por su cuenta. Están en `server.toml` (objetos, dificultad, efectos, enfriamientos y varios), excepto las claves de crafting común, que están en `common.toml`. **No** se ven afectadas por `balance.enabled`.

Un valor por defecto marcado como **(cambiado)** difiere del de versiones anteriores de este mod, así que revísalo si estás migrando un modpack ya existente.

<!-- page -->

**Dificultad.** Estas claves ajustan lo peligroso que se siente el mod. `katarDeathAura` es el daño de la función extra del Katar. `covalenceLoss` es la proporción de EMC que recuperas al quemar un objeto, y `covalenceLossRounding` decide cómo se redondean los valores por debajo de 1 EMC.

| Clave | Defecto | Qué hace |
| --- | --- | --- |
| `difficulty.offensiveAbilities` | `false` | Habilidades ofensivas de la armadura de gema (chispazo del casco, explosión del peto). |
| `difficulty.katarDeathAura` | `12.0` **(cambiado)** | Daño que hace la función extra del [Katar Rojo](es-Red-Katar). |
| `difficulty.covalenceLoss` | `0.5` **(cambiado)** | Proporción de EMC recibida al quemar un objeto; `1.0` devuelve el coste completo. |
| `difficulty.covalenceLossRounding` | `true` | Si está activo, un valor de quemado menor que 1 EMC se redondea a 1; si no, a 0. |

<!-- page -->

**Objetos.** Interruptores de objetos independientes del sistema de balance.

| Clave | Defecto | Qué hace |
| --- | --- | --- |
| `items.pickaxeAoeVeinMining` | `false` | Hace que el pico/estrella de materia oscura o roja minee todos los minerales de una zona a tu alrededor (comportamiento anterior a 1.4.4). |
| `items.harvBandIndirect` | `false` | Permite que la banda de la diosa de la cosecha cultive hierba, flores y musgo de forma indirecta. |
| `items.disableAllRadiusMining` | `false` | Desactiva toda la minería por radio (clic derecho de las herramientas). |
| `items.enableTimeWatch` | `false` **(cambiado)** | Activa el [Reloj del Tiempo Fluido](es-Watch-of-Flowing-Time). |
| `items.opEvertide` | `false` | Permite al [Amuleto Evertide](es-Evertide-Amulet) colocar agua en dimensiones donde se evapora, como el Nether. |

<!-- page -->

**Efectos.** Efectos pasivos del pedestal de materia oscura y de la antorcha de interdicción.

| Clave | Defecto | Qué hace |
| --- | --- | --- |
| `effects.timePedBonus` | `4` | Máximo de ticks de bonus que el Reloj del Tiempo Fluido puede aplicar desde un pedestal (`0`-`15`). |
| `effects.timePedMobSlowness` | `0.5` | Factor en que el Reloj del Tiempo Fluido ralentiza a los mobs en un pedestal; `1.0` es sin ralentización. |
| `effects.interdictionMode` | `true` | Si está activo, la [antorcha de interdicción](es-Interdiction-Torch) solo afecta a mobs hostiles y proyectiles. |

<!-- page -->

**Enfriamientos** *(cambiados)*. Todos los valores están en ticks, así que `20` es un segundo. `-1` desactiva la funcionalidad y `0` permite la acción cada tick, lo que puede perjudicar tus TPS si se usa en funciones automáticas. Los enfriamientos del pedestal se **duplicaron** respecto a versiones anteriores; los del jugador ahora son de diez segundos para el Talismán de Reparación Avanzado, curar y alimentar, mientras que el Talismán de Reparación básico usa su propio enfriamiento más lento.

| Clave de pedestal | Defecto | Qué hace |
| --- | --- | --- |
| `cooldown.pedestal.archangel` | `80` | Retardo entre flechas del Archangel Smite. |
| `cooldown.pedestal.basicRepair` | `80` | Retardo entre intentos del Talismán de Reparación básico. |
| `cooldown.pedestal.body` | `20` | Retardo entre curaciones de la Body Stone. |
| `cooldown.pedestal.evertide` | `40` | Retardo entre intentos del Amuleto Evertide de hacer llover. |
| `cooldown.pedestal.harvest` | `20` | Retardo entre crecimiento y cosecha de la diosa de la cosecha. |
| `cooldown.pedestal.ignition` | `80` | Retardo entre intentos del anillo de ignición de prender fuego a entidades. |
| `cooldown.pedestal.life` | `10` | Retardo entre curaciones de comida y hambre de la Life Stone. |
| `cooldown.pedestal.repair` | `40` | Retardo entre intentos del Talismán de Reparación Avanzado. |
| `cooldown.pedestal.swrg` | `140` | Retardo entre intentos del SWRG de castigar mobs. |
| `cooldown.pedestal.soul` | `20` | Retardo entre curaciones de la Soul Stone. |
| `cooldown.pedestal.volcanite` | `40` | Retardo entre intentos del Amuleto Volcanite de parar la lluvia. |
| `cooldown.pedestal.zero` | `80` | Retardo entre intentos del anillo Zero de apagar entidades y congelar el suelo. |

| Clave de jugador | Defecto | Qué hace |
| --- | --- | --- |
| `cooldown.player.projectile` | `20` | Enfriamiento al disparar proyectiles. |
| `cooldown.player.gemChest` | `0` | Enfriamiento de la explosión del peto de gema. |
| `cooldown.player.repair` | `200` | Retardo entre intentos del Talismán de Reparación Avanzado desde el inventario. |
| `cooldown.player.basicRepair` | `400` | Retardo entre intentos del Talismán de Reparación básico desde el inventario (máximo `600`). |
| `cooldown.player.heal` | `200` | Retardo entre intentos de curación desde el inventario (Soul Stone, Life Stone, casco de gema). |
| `cooldown.player.feed` | `200` | Retardo entre intentos de alimentación desde el inventario (Body Stone, Life Stone, casco de gema). |

<!-- page -->

**Varios y crafting común.** `misc` está en `server.toml`; las claves de crafting están en `common.toml`.

| Clave | Defecto | Qué hace |
| --- | --- | --- |
| `misc.unsafeKeyBinds` | `false` | Si está apagado, tu mano debe estar vacía para preparar o activar las habilidades ofensivas de la armadura de gema. |
| `misc.lookingAtDisplay` | `true` | Muestra el valor de EMC de los bloques que miras en Jade, TOP o WTHIT. |
| `debugLogging` | `false` | Activa un registro de depuración más detallado. |
| `crafting.craftableTome` | `false` | Permite fabricar el Tomo del Conocimiento. |
| `crafting.fullKleinStars` | `true` **(cambiado)** | Exige [Klein Stars](es-Klein-Stars) Omega completas en las recetas del Tomo del Conocimiento y de la armadura de gema, como hacía EE2. |
