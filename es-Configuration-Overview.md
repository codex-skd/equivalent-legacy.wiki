# Visión general de la configuración

> Aplica a Equivalent Legacy 1.1.0+ para Minecraft 1.21.1 (NeoForge).

Equivalent Legacy guarda su configuración en cuatro archivos TOML, todos en `config/equivalent_legacy/` de la instancia del juego o del servidor. `server.toml` es una config de tipo **servidor** de NeoForge: la comparten todos los mundos de esa instancia y un servidor multijugador envía sus valores a los jugadores conectados.

Los archivos son:

| Archivo | Tipo | Ubicación |
| --- | --- | --- |
| `server.toml` | SERVER | `config/equivalent_legacy/server.toml` |
| `common.toml` | COMMON | `config/equivalent_legacy/common.toml` |
| `client.toml` | CLIENT | `config/equivalent_legacy/client.toml` |
| `mapping.toml` | SERVER | `config/equivalent_legacy/mapping.toml` |

`server.toml` contiene todo lo que afecta a la jugabilidad: el sistema de balance de supervivencia (`[balance]`), los enfriamientos, la dificultad, los efectos, los objetos y varios ajustes. `common.toml` guarda las opciones de crafting y depuración, `client.toml` las preferencias de tooltips y superposición de cada jugador, y `mapping.toml` controla cómo se calculan los valores de EMC.

<!-- page -->

**Valores por defecto del modpack.** Un modpack puede incluir sus propios valores por defecto para que una instancia nueva empiece con ellos. Coloca una copia del archivo que quieras sembrar en `defaultconfigs/equivalent_legacy/server.toml` dentro de la instancia. Esa copia solo se lee la primera vez que se genera un archivo de configuración.

**Los mundos ya existentes conservan sus valores.** Actualizar el mod nunca reescribe un archivo de configuración que ya existe. Las claves nuevas se añaden con su valor por defecto, pero un valor por defecto que haya cambiado entre versiones *no* sobrescribe el valor ya guardado en tu archivo. Si estás migrando un servidor antiguo, revisa el archivo a mano, sobre todo las claves clásicas que se listan en [Ajustes clásicos](es-Classic-Settings).

<!-- page -->

**Desactivar el sistema de balance.** Pon `balance.enabled = false` en `server.toml` para recuperar el comportamiento clásico de ProjectE. Todas las opciones `balance.*` se ignoran y el mod usa su valor legado, así que obtienes exactamente la jugabilidad anterior al balance. Los ajustes clásicos que están fuera de `[balance]` (dificultad, objetos, enfriamientos, efectos) no se ven afectados y siguen aplicándose.

Para orientarte:

- [Sistema de balance de supervivencia](es-Survival-Balance-System) explica cada clave `balance.*` y el valor legado al que recurre.
- [Ajustes clásicos](es-Classic-Settings) lista las opciones antiguas, anteriores al balance.
- [Presets listos para usar](es-Ready-Made-Presets) ofrece dos configuraciones para copiar y pegar.

---
Equivalent Legacy is a fork of [Equivox](https://github.com/Yaskulsky/projecte-26-port) by Yaskulsky, itself based on the MIT-licensed [ProjectE](https://github.com/sinkillerj/ProjectE). Not affiliated with or endorsed by the ProjectE authors.
