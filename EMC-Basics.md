# EMC Basics

> Applies to Equivalent Legacy 1.1.0+ for Minecraft 1.21.1 (NeoForge).

**EMC** stands for **Energy-Matter Covalence**. It is the single number behind everything in Equivalent Legacy: every item with a value can be converted into EMC, and EMC can be converted back into any item you have learned.

EMC is calculated automatically from recipes. You never assign values by hand: if an item can be crafted or smelted from things that have a value, it gets a value too.

<!-- page -->

**Earning EMC.** Open a [Transmutation Table](Transmutation-Table-and-Tablet) or Tablet and put items into the consume slot. The item is destroyed and its EMC is added to your personal pool. Items you have never seen are learned at the same time, so they become available in the output list.

**Spending EMC.** Pick a learned item from the output list; its EMC is taken from your pool and the item appears. Anything you can make in a crafting grid, you can eventually make with EMC.

**Burning and Covalence Loss.** Burning an item does not return its full value in this version: you get **50%** back. This is the Covalence Loss, and it stops players from turning items into EMC and back again for a profit.

<!-- page -->

**Klein Stars** act as portable EMC batteries. Keep one on you and your pool is topped up automatically when you spend EMC from tools.

**Reading values.** Hold an item and read its tooltip; the EMC line is shown when tooltips are enabled. Jade, The One Probe and WTHIT can show the EMC of the block you are looking at.

**Hidden abilities**

- Your EMC pool has no practical cap and is stored per player, not inside the table.
- When item values change (for example after a datapack update), knowledge of items that no longer have a value is cleaned up automatically.
- The consume slot also accepts a [Tome of Knowledge](Tome-of-Knowledge), which teaches you everything at once.

**Server settings:** the burn ratio is `server.difficulty.covalenceLoss` (0.5 by default) and the sub-1 rounding is `server.difficulty.covalenceLossRounding`.

---
Equivalent Legacy is a fork of [Equivox](https://github.com/Yaskulsky/projecte-26-port) by Yaskulsky, itself based on the MIT-licensed [ProjectE](https://github.com/sinkillerj/ProjectE). Not affiliated with or endorsed by the ProjectE authors.
