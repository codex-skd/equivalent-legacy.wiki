# Condensador estelar

> Aplica a Equivalent Legacy 1.21.1 (1.5.0), 26.1.2 (0.0.0-beta.12), 26.2 (1.10.0) y 26.3 (0.0.0-beta.39). En 1.21.1 el mod de tooltip opcional es WTHIT en lugar de Jade.

El Condensador Estelar no es un condensador de objetos en absoluto. Cosecha el **eco de muerte** de los mobs: cuando algo muere cerca de él, su fuerza vital se convierte en EMC para el jugador que lo colocó.

**Cómo conseguirlo:** 4 de piedra luminosa, 4 ojos de ender y 1 bloque de diamante.

**Cómo usarlo:** colócalo cerca de donde mueren los mobs, dentro de un radio de **12 bloques**. El dueño se establece al colocar el bloque, y solo ese jugador recibe el EMC. Si el dueño está conectado, el EMC va directamente a su reserva; si no, espera dentro del bloque hasta que vuelva. Se pica con pico.

**Cómo leerlo:** al hacer clic derecho se abre un menú solo informativo, sin ranuras: la barra de EMC, el dueño, el radio de captura y el EMC ganado en el último minuto frente al límite flexible por minuto. Un comparador de redstone a su lado lee el nivel de EMC almacenado, y Jade (WTHIT en 1.21.1), si está instalado, muestra el EMC almacenado.

<!-- page -->

**Habilidades ocultas**

- Los jefes como el Wither y el Dragón del End valen una cantidad enorme, pero solo pagan una vez cada 10 minutos.
- Los mobs comunes valen menos; cuanto más peligroso es el mob, más paga.
- Un solo condensador se queda con cada muerte, así que dos que se solapen no cobran dos veces.
- Hay un límite flexible de cuánto EMC de mobs no jefes se puede ganar por minuto, así que las granjas masivas de mobs dan rendimientos decrecientes.
- Solo *emite* EMC. Puede alimentar relés o [Tuberías de EMC](es-EMC-Pipe) contiguos, pero no aceptará EMC de ellos.

**Ajustes del servidor:** la generación se escala con `balance.emc.generationMultiplier` y el límite por minuto con `balance.stellarCondenser.softCapPerMinute`.

Items: equivalent_legacy:stellar_condenser

Recipes: equivalent_legacy:stellar_condenser
