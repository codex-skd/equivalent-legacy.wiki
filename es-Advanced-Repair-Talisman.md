# Talismán de Reparación Avanzado

> Aplica a Equivalent Legacy 1.4.0+ (Minecraft 1.21.1), 1.9.0+ (26.2), 0.0.0-beta.4+ (26.1.2) y 0.0.0-beta.34+ (26.3) (NeoForge).

El **Talismán de Reparación Avanzado** es la versión rápida del [Talismán de Reparación](es-Repair-Talisman). Usa el mismo modelo y la misma textura, pero brilla con un destello de encantamiento.

Su receta sigue el mismo patrón 3x3 que el talismán básico (polvo de covalencia bajo, medio y alto, cuerda y papel; el patrón también funciona en espejo), salvo que **cada ranura necesita 5 objetos**, 45 en total.

**Habilidades ocultas**
- Cada 10 segundos repara un punto de durabilidad de cada objeto reparable y dañado que lleves.
- Cada punto cuesta **4 EMC fijos**, tomados de una Estrella de Klein o de objetos de combustible de colector (carbón, redstone, carbón alquímico, combustible de Mobius y el resto de combustibles de colector) en tu inventario o en las ranuras Curios/Regalia. Si no hay EMC disponible, ese objeto simplemente no se repara.
- Encaja en la misma ranura de curio de cinturón que el talismán básico y tiene las mismas restricciones (nada de objetos con modos ni el arma de ataque mientras atacas).
- También funciona dentro de una Bolsa Alquímica, cobrándote cada punto. En un pedestal repara el equipo de los jugadores cercanos cada 2 segundos y cobra el EMC de cada jugador; dentro de un Cofre Alquímico no hay jugador que pague, así que allí repara gratis.
- El coste fijo de 4 EMC no se ve afectado por `balance.effectEmcMultiplier`.

**Ajustes del servidor:** `server.cooldown.player.repair` (200 ticks = 10 segundos por defecto, máximo 200 ticks) y `server.cooldown.pedestal.repair` (40 ticks = 2 segundos por defecto). Pon `balance.repair.advancedConsumesEmc` en `false` para que repare gratis a toda velocidad.

Items: equivalent_legacy:advanced_repair_talisman

Recipes: equivalent_legacy:advanced_repair_talisman
