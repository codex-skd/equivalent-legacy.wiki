# Talismán de Reparación

> Aplica a Equivalent Legacy 1.4.0+ (Minecraft 1.21.1), 1.9.0+ (26.2), 0.0.0-beta.4+ (26.1.2) y 0.0.0-beta.34+ (26.3) (NeoForge).

El **Talismán de Reparación** repara tu equipo poco a poco y gratis. Fabrícalo con los tres polvos de covalencia, cuerda y papel. Encaja en la ranura de curio de cinturón. Para una versión más rápida que consume EMC, consulta el [Talismán de Reparación Avanzado](es-Advanced-Repair-Talisman).

**Habilidades ocultas**
- Cada 20 segundos repara un punto de durabilidad de cada objeto reparable y dañado que lleves, sin coste de EMC.
- **En esta versión solo funciona mientras está equipado en la ranura de curio de cinturón**; ya no repara directamente desde tu mochila.
- No repara objetos que tengan modos, como las herramientas del propio mod, y no reparará tu arma de ataque mientras estés atacando.
- También sigue reparando objetos mientras están guardados dentro de una Bolsa Alquímica o un Cofre Alquímico, y en un pedestal repara el equipo de los jugadores cercanos cada 4 segundos.
- En versiones anteriores el talismán básico usaba el comportamiento de 10 segundos y 4 EMC; ese papel corresponde ahora al Talismán de Reparación Avanzado.

**Ajustes del servidor:** `server.cooldown.player.basicRepair` (400 ticks = 20 segundos por defecto, máximo 600 ticks = 30 segundos) y `server.cooldown.pedestal.basicRepair` (80 ticks = 4 segundos por defecto). Un valor de `-1` desactiva ese modo.

Items: equivalent_legacy:repair_talisman

Recipes: equivalent_legacy:repair_talisman
