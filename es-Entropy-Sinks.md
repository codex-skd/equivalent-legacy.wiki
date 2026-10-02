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

**Ajustes del servidor:** la generación se escala con `balance.emc.generationMultiplier` y el mínimo de eficiencia con `balance.entropySinks.efficiencyFloor`.

Items: equivalent_legacy:entropy_sink, equivalent_legacy:entropy_sink_dark, equivalent_legacy:entropy_sink_red

Recipes: equivalent_legacy:entropy_sink, equivalent_legacy:entropy_sink_dark, equivalent_legacy:entropy_sink_red

---
Equivalent Legacy is a fork of [Equivox](https://github.com/Yaskulsky/projecte-26-port) by Yaskulsky, itself based on the MIT-licensed [ProjectE](https://github.com/sinkillerj/ProjectE). Not affiliated with or endorsed by the ProjectE authors.
