# Ojo Mercurial

> Aplica a Equivalent Legacy 1.1.0+ para Minecraft 1.21.1 (NeoForge).

El Ojo Mercurial es la herramienta de construcción más potente del mod. Coloca, extiende y transmuta bloques usando el EMC almacenado en una Klein Star.

**Cómo conseguirlo:** 2 obsidiana, 4 ladrillos, 1 Materia Roja y 1 diamante.

**Configurarlo (la descripción emergente no te lo cuenta):**

- Pulsa **C** para abrir su interfaz. Tiene dos ranuras.
- Pon una **Klein Star** en la primera ranura. Es el combustible.
- Pon el **bloque que quieres colocar** en la segunda ranura.
- Pulsa **G** para cambiar de modo y **V** para cambiar la carga.

<!-- page -->

**Modos**

- **Creación:** coloca un bloque en la cara que estás mirando.
- **Pilar:** rellena los huecos de una columna de 3x3.
- **Extensión / Extensión clásica:** rellena los huecos alrededor del bloque objetivo en un área de 3x3 (la clásica hasta 9x9x1).
- **Transmutación / Transmutación clásica:** sustituye los bloques coincidentes de un área por tu bloque objetivo.

**Cómo cuesta EMC:** toma de la Klein Star la diferencia de valor entre el bloque nuevo y el antiguo. Si el bloque nuevo es más barato, la diferencia se **reembolsa** a la estrella.

<!-- page -->

**Habilidades ocultas**

- Todos los modos están limitados a **32 bloques por operación** en esta versión, así que es un constructor preciso más que un terraformador.
- No puede sustituir bloques que tengan una entidad de bloque o que sean indestructibles.
- Como reembolsa la diferencia, convertir bloques caros en baratos no supone una pérdida.
- La interfaz es la única forma de cargar la estrella y el objetivo; no hay ninguna pista en la descripción emergente.

**Ajustes del servidor:** el límite por operación es `balance.mercurialEye.maxArea` (32 por defecto).

Items: equivalent_legacy:mercurial_eye

Recipes: equivalent_legacy:mercurial_eye

---
Equivalent Legacy is a fork of [Equivox](https://github.com/Yaskulsky/projecte-26-port) by Yaskulsky, itself based on the MIT-licensed [ProjectE](https://github.com/sinkillerj/ProjectE). Not affiliated with or endorsed by the ProjectE authors.
