# EMC Pipe

> Applies to Equivalent Legacy 1.21.1 (1.5.0), 26.1.2 (0.0.0-beta.12), 26.2 (1.10.0) and 26.3 (0.0.0-beta.39). On 1.21.1 the optional tooltip mod is WTHIT instead of Jade.

The **EMC Pipe** is the only pipe in this mod. EMC only ever moves between **adjacent** blocks: directly, or through these pipes. A pipe connects by itself on all 6 faces, both to other pipes and to any block that stores EMC (collector, relay, condenser, entropy sink, stellar condenser), and its model bends and joins automatically: straight, corner, T, cross or vertical.

**How to get it:** 8 iron ingots around 1 redstone dust in the centre, which yields 8 pipes. It is mined with a pickaxe.

<!-- page -->

**How it moves EMC**

- It stores up to **100,000 EMC** and transfers up to **50,000 EMC per tick**.
- It pushes EMC to any neighbour that accepts it, splitting it evenly, and never sends it back through the face it received it from.
- Between two pipes, EMC only flows toward the pipe that is less full, so long chains do not oscillate.
- Other blocks cannot pull EMC out of a pipe; EMC is only pushed.

**Face modes**

By default every face is **Normal** (it receives and delivers). With the [EMC Wrench](EMC-Wrench) you can set each face of a pipe to a different mode:

- **Input:** the face only receives EMC. It shows a **cyan** glowing ring.
- **Output:** the face only delivers EMC. It shows an **orange** glowing ring.
- **Disabled:** the face is cut off: no arm is drawn and no EMC passes through it.

Pipes already placed keep every face in Normal, so existing builds do not change.

<!-- page -->

**Typical setups**

- An [Entropy Sink](Entropy-Sinks) feeding a relay through pipes.
- A collector feeding a [Stellar Condenser](Stellar-Condenser) network.
- A branch kept isolated from a machine you do not want to feed, by disabling the face that touches it.

See [Automation & Chains](Automation-and-Chains) for more patterns.

**Tooltip mods:** Jade (26.x lines) or WTHIT (1.21.1), if installed, show the EMC stored in each pipe and the mode of the face you are looking at.

Items: equivalent_legacy:emc_pipe

Recipes: equivalent_legacy:emc_pipe
