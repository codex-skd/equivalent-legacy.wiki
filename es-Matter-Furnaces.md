# Hornos de materia

> Aplica a Equivalent Legacy 1.1.0+ para Minecraft 1.21.1 (NeoForge).

Los Hornos de materia funden mucho más rápido que un horno vanilla e incluso pueden duplicar algunos minerales.

**Cómo conseguirlos:**

- **Horno de Materia Oscura:** 8 Bloques de Materia Oscura alrededor de un horno vanilla.
- **Horno de Materia Roja:** 2 Bloques de Materia Roja alrededor de un Horno de Materia Oscura.

**Cómo usarlos:** funcionan como un horno normal, pero:

- El **Horno de Materia Oscura** funde unas 20 veces más rápido y tiene un 25% de probabilidad de duplicar los minerales.
- El **Horno de Materia Roja** funde unas 66 veces más rápido y ya no duplica minerales por defecto.

<!-- page -->

**Habilidades ocultas**

- Un Horno de materia puede funcionar con **EMC en vez de combustible**. Introduce EMC por tubería y fundirá sin carbón. Drena un poco de EMC en cada tick mientras funciona así.
- La cara superior acepta objetos, la inferior los expulsa, y las caras laterales toman combustible y dan salida. Esto te permite apilar hornos y alimentarlos sin tolvas.
- Si el bloque de arriba no es una tolva, el horno toma objetos de él; si el bloque de abajo no es una tolva, empuja el resultado hacia abajo.
- Sacar objetos de la ranura de salida otorga la experiencia de fundición.

**Ajustes del servidor:** la probabilidad de duplicar minerales es `balance.matterFurnaces.dmDoubleOreChance` (25% por defecto) y `balance.matterFurnaces.rmDoubleOreChance` (0% por defecto).

Items: equivalent_legacy:dm_furnace, equivalent_legacy:rm_furnace

Recipes: equivalent_legacy:dm_furnace, equivalent_legacy:rm_furnace

---
Equivalent Legacy is a fork of [Equivox](https://github.com/Yaskulsky/projecte-26-port) by Yaskulsky, itself based on the MIT-licensed [ProjectE](https://github.com/sinkillerj/ProjectE). Not affiliated with or endorsed by the ProjectE authors.
