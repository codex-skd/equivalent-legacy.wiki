# Condensadores de energía

> Aplica a Equivalent Legacy 1.1.0+ para Minecraft 1.21.1 (NeoForge).

Un **Condensador de Energía** convierte la chatarra en un objeto concreto. Le dices lo que quieres con un bloqueo, le das cualquier otra cosa y produce lentamente el objeto elegido.

**Cómo conseguirlos:**

- MK1: 4 obsidiana, 4 diamante y 1 Cofre alquímico.
- MK2: 4 Bloques de Materia Roja, 4 Bloques de Materia Oscura y 1 Condensador de Energía MK1.

**Cómo usar un Condensador**

- Ábrelo y coloca el objeto que quieres en la **ranura de bloqueo**, luego haz clic en la ranura de bloqueo para fijarlo.
- Pon cualquier otro objeto con EMC en la zona de entrada. Se consumen y su valor llena el búfer del condensador.
- Cuando el búfer acumula suficiente EMC, se produce un objeto bloqueado en la zona de salida.
- Haz clic otra vez en la ranura de bloqueo para quitar el bloqueo.

<!-- page -->

**MK1 frente a MK2**

- El MK1 tiene 91 ranuras compartidas y procesa un objeto por tick.
- El MK2 tiene zonas de entrada y salida separadas de 42 ranuras y procesa pilas enteras por tick, produciendo varios objetos a la vez. Es la mejora del final del juego.

**Habilidades ocultas**

- Un condensador nunca emite EMC; solo lo consume.
- El EMC necesario es el valor completo del objeto bloqueado, así que los objetos caros tardan mucho.
- Automatización: introduce objetos y saca el objeto bloqueado por la misma cara. El filtro solo acepta objetos que no sean el bloqueado.
- Se necesita un [Cofre Alquímico](es-Alchemical-Chest) para fabricar el MK1, así que construye antes tu almacenamiento.

**Ajustes del servidor:** producir un objeto bloqueado cuesta el doble de su EMC normal por defecto, configurado con `balance.emc.condenserCostMultiplier`, y toda la economía se puede alternar con `balance.emc.enabled`.

Items: equivalent_legacy:condenser_mk1, equivalent_legacy:condenser_mk2

Recipes: equivalent_legacy:condenser_mk1, equivalent_legacy:condenser_mk2

---
Equivalent Legacy is a fork of [Equivox](https://github.com/Yaskulsky/projecte-26-port) by Yaskulsky, itself based on the MIT-licensed [ProjectE](https://github.com/sinkillerj/ProjectE). Not affiliated with or endorsed by the ProjectE authors.
