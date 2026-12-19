# Sumideros de entropía

> Aplica a Equivalent Legacy 1.1.0+ para Minecraft 1.21.1 (NeoForge).

A pesar del nombre, un **Sumidero de Entropía genera EMC**: quema objetos con un valor de EMC y envía el resultado a los bloques vecinos. Es la alternativa automatizada a quemar objetos a mano en una mesa.

**Cómo conseguirlos:**

- Básico: 4 obsidiana, 4 diamante y 1 horno.
- Oscuro: 8 de piedra luminosa, 1 Materia Oscura y 1 Sumidero de Entropía.
- Rojo: 8 de piedra luminosa, 1 Materia Roja y 1 Sumidero de Entropía Oscuro.

**Cómo usarlos:** coloca uno e introduce objetos por cualquier cara. Cada cierto tiempo quema un lote y emite el EMC a lo que lo acepte a su lado.

<!-- page -->

**Niveles**

- **Básico:** quema 1 objeto por segundo, 50,000 de búfer de EMC.
- **Oscuro:** quema 4 objetos cada 0.75 segundos, 200,000 de búfer.
- **Rojo:** quema 16 objetos cada 0.5 segundos, 1,000,000 de búfer.

**Habilidades ocultas**

- Cuanto más rápido quemas, menos eficiente se vuelve: a partir de unos 1,000 EMC por segundo el rendimiento baja hasta un mínimo, así que un solo sumidero no se puede llevar al infinito.
- Se ignoran los objetos con un nombre personalizado, un contenedor con botín o una caja shulker.
- Quemar un objeto también se lo enseña a su dueño si está conectado.
- Nunca acepta EMC de tuberías; es una fuente pura.

**Paso de objetos sin EMC:** si justo debajo del sumidero hay una tolva vanilla, los objetos sin EMC que llegan por automatización (tolvas, tuberías) pasan directamente a esa tolva en vez de rechazarse. Los objetos con EMC se siguen quemando. Sin tolva debajo, o si está llena, se rechazan como antes. La inserción manual por la interfaz no cambia.

**Tolva de filtrado EMC** (`equivalent_legacy:emc_hopper`, solo 26.1.2): funciona como una tolva vanilla con 5 ranuras, pero solo acepta objetos con valor de EMC, vengan de donde vengan, y empuja hacia cualquier contenedor. Receta: una tolva vanilla rodeada de 8 Combustible Mobius.

**Ajustes del servidor:** la generación se escala con `balance.emc.generationMultiplier` y el mínimo de eficiencia con `balance.entropySinks.efficiencyFloor`.

Items: equivalent_legacy:entropy_sink, equivalent_legacy:entropy_sink_dark, equivalent_legacy:entropy_sink_red

Recipes: equivalent_legacy:entropy_sink, equivalent_legacy:entropy_sink_dark, equivalent_legacy:entropy_sink_red
