# Piedra Filosofal

> Aplica a Equivalent Legacy 1.1.0+ para Minecraft 1.21.1 (NeoForge).

La Piedra Filosofal es tu primera herramienta de verdad. Transmuta el mundo que te rodea, abre una cuadrícula de crafteo portátil e incluso reescribe a los mobs.

**Cómo conseguirla:** fabrícala con 4 diamantes, 4 de polvo de redstone y 4 de polvo de piedra luminosa (ya sea con el patrón en cruz o su imagen especular).

**Controles (teclas por defecto):**

- **Clic derecho en un bloque** para transmutarlo a él y a una pequeña área a su alrededor.
- **Agacharse + clic derecho en una fuente de fluido** para transmutar el propio fluido.
- **G** rota la forma del área: Cubo, Panel o Línea.
- **V** sube la carga de 0 a 4; a mayor carga, mayor área, que se muestra en la barra del objeto.
- **C** abre una cuadrícula de crafteo portátil de 3x3.
- **R** dispara un orbe aleatorizador: golpea a un mob y se convertirá en otro mob aleatorio, con un coste de 384 EMC.

<!-- page -->

**Habilidades ocultas**

- El área de transmutación crece con la carga: Cubo es un cubo completo, Panel es una capa plana orientada al bloque que golpeas y Línea recorre la dirección a la que miras.
- El orbe aleatorizador cuesta **384 EMC**, que se toman de tu propio EMC (o de una Klein Star que lleves). Funciona tanto con mobs hostiles como pacíficos y es una forma barata de volver a tirar una aparición mala.
- La cuadrícula de crafteo está disponible en cualquier lugar, incluso en el aire, y sirve para fabricar objetos al momento.
- También transmuta bloques que normalmente abren una pantalla al hacer clic, como carteles y cofres, siempre que no estés agachado.

**Ajustes del servidor:** la transmutación del mundo se puede desactivar con `balance.philosophersStone.worldTransmute`, el aleatorizador de mobs con `balance.philosophersStone.mobRandomizer` y el tiempo de los proyectiles con `server.cooldown.player.projectile` (1 segundo por defecto).

Items: equivalent_legacy:philosophers_stone

Recipes: equivalent_legacy:philosophers_stone, equivalent_legacy:philosophers_stone_alt

---
Equivalent Legacy is a fork of [Equivox](https://github.com/Yaskulsky/projecte-26-port) by Yaskulsky, itself based on the MIT-licensed [ProjectE](https://github.com/sinkillerj/ProjectE). Not affiliated with or endorsed by the ProjectE authors.
