# Automatización y cadenas

> Aplica a Equivalent Legacy 1.1.0+ para Minecraft 1.21.1 (NeoForge).

Una vez que tienes unas cuantas máquinas de EMC, el truco está en encadenarlas para que el EMC fluya solo. Estos son los patrones que funcionan en esta versión.

**Cadena clásica: Colector a Relé a Condensador**

- Un colector a cielo abierto genera EMC y lo envía a sus vecinos.
- El relé lo almacena y lo reenvía, ganando un pequeño bono de cada colector adyacente.
- El condensador consume ese EMC y produce el objeto que hayas bloqueado.

Los relés nunca se pasan EMC entre sí, así que pon siempre un colector o un consumidor entre ellos.

<!-- page -->

**Cargar Klein Stars**

- Pon una estrella en la ranura superior de un colector para cargarla al ritmo del colector mientras no esté enviando EMC a otro sitio.
- Pon una estrella en la ranura de carga de un relé para llenarla mucho más rápido, o en la ranura de quema para drenarla de vuelta al relé.

**Mejorar combustible**

- Introduce carbón o un combustible en un colector y deja que mejore el combustible por ti. Expulsa el combustible terminado por la cara superior o inferior.

**Hornos de materia**

- Un [Horno de materia](es-Matter-Furnaces) puede funcionar con EMC en vez de combustible: introduce EMC por tubería y fundirá sin necesitar nunca carbón. Su cara superior es la entrada y la inferior la salida, así que puedes apilar máquinas en vertical.

<!-- page -->

**Sumideros de entropía**

- Un [Sumidero de entropía](es-Entropy-Sinks) convierte los objetos sobrantes en EMC, así que una granja que produce más de lo que necesitas puede alimentar la misma red.

**Consejos**

- Mantén la red sencilla: una fuente potente alimentando a un consumidor es más eficiente que muchas fuentes compitiendo por las mismas tuberías.
- Recuerda los valores de equilibrio por defecto: los colectores generan una cuarta parte del ritmo clásico y solo con luz solar, así que cuenta con ingresos más lentos pero más estables.
- Aprovecha las caras de objetos de cada máquina: los colectores toman combustible por los lados y expulsan las mejoras por arriba/abajo; los relés toman objetos por los lados y sueltan estrellas llenas por arriba/abajo.

**Ajustes del servidor:** toda la economía de EMC se controla con las opciones `balance.emc.*`.

---
Equivalent Legacy is a fork of [Equivox](https://github.com/Yaskulsky/projecte-26-port) by Yaskulsky, itself based on the MIT-licensed [ProjectE](https://github.com/sinkillerj/ProjectE). Not affiliated with or endorsed by the ProjectE authors.
