# Pedestal de materia oscura

> Aplica a Equivalent Legacy 1.4.0+ (Minecraft 1.21.1), 1.9.0+ (26.2), 0.0.0-beta.4+ (26.1.2) y 0.0.0-beta.34+ (26.3) (NeoForge).

El Pedestal de Materia Oscura ejecuta por ti el poder pasivo de un objeto, de forma automática, en un radio de 4 bloques. Ponle un anillo, un amuleto o una piedra, actívalo y seguirá funcionando sin que lo sujetes.

**Cómo conseguirlo:** 4 Materia Roja y 5 Bloques de Materia Oscura.

**Cómo usarlo:**

- Haz clic derecho en el pedestal vacío con un objeto para colocarlo.
- Haz clic derecho con la mano vacía para activarlo y desactivarlo.
- Golpea el pedestal para que el objeto salga de nuevo, o usa un pulso de redstone para alternarlo.
- Un comparador de redstone marca 15 cuando el pedestal está activo.

<!-- page -->

**Qué funciona en él**

- El **Castigo del Arcángel** dispara flechas a los mobs cercanos.
- La **Piedra del Cuerpo** alimenta a los jugadores cercanos; la **Piedra del Alma** los cura; la **Piedra de Vida** hace ambas cosas.
- El **Amuleto Evertide** inicia la lluvia y el **Amuleto Volcanita** la detiene.
- La **Banda de la Diosa de la Cosecha** hace crecer y cosecha los cultivos.
- El **Anillo de Ignición** prende fuego a los mobs; el **Anillo Zero** congela la zona y apaga los fuegos.
- El **Talismán de Reparación** repara gratis los objetos de los jugadores cercanos, un punto cada 4 segundos por defecto.
- El **Talismán de Reparación Avanzado** repara los objetos de los jugadores cercanos cada 2 segundos por defecto, cobrando a cada jugador 4 EMC por punto.
- El **Vendaval Desgarrador de Swiftwolf** invoca rayos sobre los mobs.
- La **Banda de Agujero Negro** y el **Anillo del Vacío** atraen los objetos soltados y los depositan en inventarios adyacentes.
- La **Piedra de la Mente** absorbe los orbes de experiencia cercanos.
- El **Reloj del Tiempo Fluyente** acelera los bloques cercanos y ralentiza a los mobs.

<!-- page -->

**Habilidades ocultas**

- Cada efecto tiene su propio retardo entre activaciones. En esta versión esos retardos se duplican, así que los pedestales son herramientas de apoyo más que fábricas gratis.
- El propio pedestal emite luz y es muy difícil de romper.
- Agáchate y usa la rueda mientras miras un pedestal que tenga un Reloj del Tiempo Fluyente para ajustar con precisión su bono de velocidad.

**Ajustes del servidor:** el retardo de cada efecto se configura en `server.cooldown.pedestal.*`; el Reloj usa `server.effects.timePedBonus` y `server.effects.timePedMobSlowness`.

Items: equivalent_legacy:dm_pedestal

Recipes: equivalent_legacy:dm_pedestal
