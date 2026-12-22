# Automatización y cadenas

> Aplica a Equivalent Legacy 1.21.1 (1.5.0), 26.1.2 (0.0.0-beta.12), 26.2 (1.10.0) y 26.3 (0.0.0-beta.39). En 1.21.1 el mod de tooltip opcional es WTHIT en lugar de Jade.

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

- Un [Sumidero de entropía](es-Entropy-Sinks) convierte los objetos sobrantes en EMC, así que una granja que produce más de lo que necesitas puede alimentar la misma red: mantenlo abastecido con una tolva o con el inyector de objetos de cualquier otro mod. Si llegan objetos sin EMC, pon una tolva vanilla justo debajo y pasarán de largo; una [Tolva de filtrado EMC](es-EMC-Filter-Hopper) antes del sumidero evita que lleguen.
- **Sumidero a relé:** el sumidero solo empuja EMC a bloques contiguos, así que si no puede tocar el relé, únelos con [Tuberías de EMC](es-EMC-Pipe).

**Condensadores estelares**

- Un [Condensador estelar](es-Stellar-Condenser) solo emite EMC a sus vecinos: llévalo a un relé con [Tuberías de EMC](es-EMC-Pipe) y toda la red comparte los ingresos.

**Tuberías de EMC y Llave de EMC**

- Las tuberías amplían tu alcance donde los bloques no pueden tocarse: una línea de [Tuberías de EMC](es-EMC-Pipe) lleva el EMC a través del hueco entre máquinas.
- Con la [Llave de EMC](es-EMC-Wrench) pon una cara en Entrada, Salida o Desactivada para decidir qué lado alimenta una cadena, cuál entrega y mantener una rama aislada de una máquina a la que no quieres alimentar.

**Consejos**

- Mantén la red sencilla: una fuente potente alimentando a un consumidor es más eficiente que muchas fuentes compitiendo por las mismas tuberías.
- Recuerda los valores de equilibrio por defecto: los colectores generan una cuarta parte del ritmo clásico y solo con luz solar, así que cuenta con ingresos más lentos pero más estables.
- Aprovecha las caras de objetos de cada máquina: los colectores toman combustible por los lados y expulsan las mejoras por arriba/abajo; los relés toman objetos por los lados y sueltan estrellas llenas por arriba/abajo.

**Ajustes del servidor:** toda la economía de EMC se controla con las opciones `balance.emc.*`.
