# Condensador estelar

> Aplica a Equivalent Legacy 1.1.0+ para Minecraft 1.21.1 (NeoForge).

El Condensador Estelar no es un condensador de objetos en absoluto. Cosecha el **eco de muerte** de los mobs: cuando algo muere cerca de él, su fuerza vital se convierte en EMC para el jugador que lo colocó.

**Cómo conseguirlo:** 4 de piedra luminosa, 4 ojos de ender y 1 bloque de diamante.

**Cómo usarlo:** colócalo cerca de donde mueren los mobs, dentro de un radio de **12 bloques**. El dueño se establece al colocar el bloque, y solo ese jugador recibe el EMC. Si el dueño está conectado, el EMC va directamente a su reserva; si no, espera dentro del bloque hasta que vuelva.

<!-- page -->

**Habilidades ocultas**

- Los jefes como el Wither y el Dragón del End valen una cantidad enorme, pero solo pagan una vez cada 10 minutos.
- Los mobs comunes valen menos; cuanto más peligroso es el mob, más paga.
- Un solo condensador se queda con cada muerte, así que dos que se solapen no cobran dos veces.
- Hay un límite flexible de cuánto EMC de mobs no jefes se puede ganar por minuto, así que las granjas masivas de mobs dan rendimientos decrecientes.
- Solo *emite* EMC. Puede alimentar relés o tuberías contiguos, pero no aceptará EMC de ellos.

**Ajustes del servidor:** la generación se escala con `balance.emc.generationMultiplier` y el límite por minuto con `balance.stellarCondenser.softCapPerMinute`.

Items: equivalent_legacy:stellar_condenser

Recipes: equivalent_legacy:stellar_condenser

---
Equivalent Legacy is a fork of [Equivox](https://github.com/Yaskulsky/projecte-26-port) by Yaskulsky, itself based on the MIT-licensed [ProjectE](https://github.com/sinkillerj/ProjectE). Not affiliated with or endorsed by the ProjectE authors.
