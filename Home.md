# Suggestions!

 * Suggestions here too: https://github.com/GTNewHorizons/GT-New-Horizons-Modpack/issues/7916#issuecomment-906871248
 * GT circuits (maybe also include tiers of diodes, resistors, transistors, capacitors, etc.)
   * https://gtnh.miraheze.org/wiki/GT_Circuits
   * Also need to indicate cleanroom / low-gravity recipes
 * GT machine parts (pumps, conveyor belts, robot arms)
 * Multiblocks (maybe just show component blocks? The larger multiblocks probably won't fit into the NEI page)

 * Some way to pre-select other NEI handlers. Like when looking up a plate from the GT material parts diagram, we probably don't want to get the material parts diagram pre-selected again since we were just looking at it. This happens because the custom diagrams get registered early in NEI, so they show up first in the tabs list, but we don't want to move them to the very end either. Seems like it might be tricky to do.