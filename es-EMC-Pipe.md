# Tubería de EMC

> Aplica a Equivalent Legacy 1.21.1 (1.5.0), 26.1.2 (0.0.0-beta.12), 26.2 (1.10.0) y 26.3 (0.0.0-beta.39). En 1.21.1 el mod de tooltip opcional es WTHIT en lugar de Jade.

La **Tubería de EMC** es la única tubería de este mod. El EMC solo se mueve entre bloques **contiguos**: directamente, o a través de estas tuberías. Una tubería se conecta sola por sus 6 caras, tanto a otras tuberías como a cualquier bloque que almacene EMC (colector, relé, condensador, sumidero de entropía, condensador estelar), y su modelo se une y se dobla automáticamente: recta, esquina, T, cruz o vertical.

**Cómo conseguirla:** 8 lingotes de hierro alrededor de 1 polvo de redstone en el centro, que dan 8 tuberías. Se pica con pico.

<!-- page -->

**Cómo mueve el EMC**

- Almacena hasta **100,000 EMC** y transfiere hasta **50,000 EMC por tick**.
- Empuja el EMC a cualquier vecino que lo acepte, repartiéndolo a partes iguales, y nunca lo devuelve por la cara por la que lo recibió.
- Entre dos tuberías, el EMC solo fluye hacia la menos llena, así que las cadenas largas no oscilan.
- Otros bloques no pueden extraer EMC de una tubería; el EMC solo se empuja.

**Modos de cara**

Por defecto cada cara está en **Normal** (recibe y entrega). Con la [Llave de EMC](es-EMC-Wrench) puedes poner cada cara de una tubería en un modo distinto:

- **Entrada:** la cara solo recibe EMC. Muestra un anillo brillante **cian**.
- **Salida:** la cara solo entrega EMC. Muestra un anillo brillante **naranja**.
- **Desactivada:** la cara queda cortada: no se dibuja el brazo y no pasa EMC por ella.

Las tuberías ya colocadas mantienen todas sus caras en Normal, así que las construcciones existentes no cambian.

<!-- page -->

**Montajes típicos**

- Un [Sumidero de entropía](es-Entropy-Sinks) alimentando un relé mediante tuberías.
- Un colector alimentando una red con [Condensador estelar](es-Stellar-Condenser).
- Una rama aislada de una máquina a la que no quieres alimentar, desactivando la cara que la toca.

Consulta [Automatización y cadenas](es-Automation-and-Chains) para más patrones.

**Mods de tooltip:** Jade (líneas 26.x) o WTHIT (1.21.1), si están instalados, muestran el EMC almacenado en cada tubería y el modo de la cara a la que apuntas.

Items: equivalent_legacy:emc_pipe

Recipes: equivalent_legacy:emc_pipe
