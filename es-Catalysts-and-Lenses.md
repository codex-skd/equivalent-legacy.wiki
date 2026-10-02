# Catalizadores y lentes

> Aplica a Equivalent Legacy 1.1.0+ para Minecraft 1.21.1 (NeoForge).

Esta familia de herramientas excava el terreno. Todas cuestan EMC por bloque destruido y recogen los objetos soltados por ti.

**Catalizador de Destrucción**

- Fabrícalo con 4 Nova Catalizadores, 4 Combustible Mobius y 1 mechero.
- Haz clic derecho en un bloque para destruir una caja profunda en la cara que golpeas.
- Pulsa **V** para subir la carga; la profundidad crece con ella (1 bloque con carga 0, hasta 16 con carga 3).
- Cada bloque cuesta **32 EMC** en esta versión. Cuando se acaba el EMC, se detiene.

<!-- page -->

**Lente Catalítica**

- Fabrícala con Materia Oscura, un Catalizador de Destrucción y una Lente Hipercinética.
- La misma destrucción que el Catalizador, pero con mucha más profundidad: hasta **64** bloques con carga alta.
- Pulsa **R** para disparar un proyectil de lente explosiva (usa la explosión de la Lente Hipercinética).

**Lente Hipercinética**

- Fabrícala con diamante, Materia Oscura y un Nova Catalizador.
- Haz clic derecho, o pulsa **R**, para disparar un proyectil explosivo.
- Pulsa **V** para ajustar la carga. A mayor carga, mayor explosión pero un coste de EMC mucho mayor.

<!-- page -->

**Habilidades ocultas**

- La explosión de la Lente Hipercinética está limitada a un radio de **8** en esta versión, así que es una herramienta de minería más que un borrador de terreno.
- La Lente Catalítica es, en la práctica, un Catalizador de Destrucción y una Lente Hipercinética en un solo objeto.
- Las tres se niegan a romper bloques indestructibles o extremadamente duros.
- Los objetos soltados se recogen juntos en vez de quedar dispersos.

**Ajustes del servidor:** el coste por bloque es `balance.catalysts.emcPerBlock` (32 por defecto) y el límite de explosión de la lente es `balance.lens.maxRadius` (8 por defecto); `server.items.disableAllRadiusMining` desactiva la minería por área.

Items: equivalent_legacy:destruction_catalyst, equivalent_legacy:catalytic_lens, equivalent_legacy:hyperkinetic_lens

Recipes: equivalent_legacy:destruction_catalyst, equivalent_legacy:hyperkinetic_lens, equivalent_legacy:catalytic_lens

---
Equivalent Legacy is a fork of [Equivox](https://github.com/Yaskulsky/projecte-26-port) by Yaskulsky, itself based on the MIT-licensed [ProjectE](https://github.com/sinkillerj/ProjectE). Not affiliated with or endorsed by the ProjectE authors.
