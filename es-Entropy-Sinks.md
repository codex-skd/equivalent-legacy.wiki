# Sumideros de entropía

> Aplica a Equivalent Legacy 1.21.1 (1.5.0), 26.1.2 (0.0.0-beta.12), 26.2 (1.10.0) y 26.3 (0.0.0-beta.39). En 1.21.1 el mod de tooltip opcional es WTHIT en lugar de Jade.

A pesar del nombre, un **Sumidero de Entropía genera EMC**: quema objetos con un valor de EMC y envía el resultado a los bloques vecinos. Es la alternativa automatizada a quemar objetos a mano en una mesa.

**Cómo conseguirlos:**

- Básico: 4 obsidiana, 4 diamante y 1 horno.
- Oscuro: 8 de piedra luminosa, 1 Materia Oscura y 1 Sumidero de Entropía.
- Rojo: 8 de piedra luminosa, 1 Materia Roja y 1 Sumidero de Entropía Oscuro.

**Cómo usarlos:** coloca uno e introduce objetos por cualquier cara. También puedes mantenerlo abastecido automáticamente con una tolva o con el inyector de objetos de cualquier otro mod. Cada cierto tiempo quema un lote y empuja el EMC a lo que lo acepte a su lado, como una [Tubería de EMC](es-EMC-Pipe) o un relé. Se pica con pico.

**Su interfaz:** al hacer clic derecho se abre un menú con **9 ranuras de objetos** donde solo se aceptan objetos quemables, una barra de EMC con almacenado / máximo, el nivel, el dueño y sus estadísticas de quemado (ritmo, máximo de objetos por quemado e intervalo). Un comparador de redstone a su lado lee el nivel de EMC almacenado, y Jade (WTHIT en 1.21.1), si está instalado, muestra el EMC almacenado.

<!-- page -->

**Niveles**

- **Básico:** quema 1 objeto por segundo, 50,000 de búfer de EMC.
- **Oscuro:** quema 4 objetos cada 0.75 segundos, 200,000 de búfer.
- **Rojo:** quema 16 objetos cada 0.5 segundos, 1,000,000 de búfer.

**Habilidades ocultas**

- Cuanto más rápido quemas, menos eficiente se vuelve: a partir de unos 1,000 EMC por segundo el rendimiento baja hasta un mínimo, así que un solo sumidero no se puede llevar al infinito.
- Se ignoran los objetos con un nombre personalizado, un contenedor con objetos dentro, un contenedor con botín o una caja shulker. Los contenedores vacíos (tolvas, cofres, barriles...) se aceptan.
- Quemar un objeto también se lo enseña a su dueño si está conectado.
- Nunca acepta EMC de tuberías; es una fuente pura.

**Paso de objetos sin EMC:** si justo debajo del sumidero hay una tolva vanilla, los objetos sin EMC que llegan por automatización (tolvas, tuberías) pasan directamente a esa tolva en vez de rechazarse. Los objetos con EMC se siguen quemando. Sin tolva debajo, o si está llena, se rechazan como antes. La inserción manual por la interfaz no cambia.

**[Tolva de filtrado EMC](es-EMC-Filter-Hopper)** (`equivalent_legacy:emc_hopper`): funciona como una tolva vanilla con 5 ranuras, pero solo acepta objetos con valor de EMC, vengan de donde vengan, y empuja hacia cualquier contenedor. Receta: una tolva vanilla rodeada de 8 Combustible Mobius.

**Ajustes del servidor:** la generación se escala con `balance.emc.generationMultiplier` y el mínimo de eficiencia con `balance.entropySinks.efficiencyFloor`.

Items: equivalent_legacy:entropy_sink, equivalent_legacy:entropy_sink_dark, equivalent_legacy:entropy_sink_red

Recipes: equivalent_legacy:entropy_sink, equivalent_legacy:entropy_sink_dark, equivalent_legacy:entropy_sink_red
