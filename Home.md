# Suggestions!

 * Suggestions here too: https://github.com/GTNewHorizons/GT-New-Horizons-Modpack/issues/7916#issuecomment-906871248
 * GT circuits (maybe also include tiers of diodes, resistors, transistors, capacitors, etc.)
   * https://gtnh.miraheze.org/wiki/GT_Circuits
   * Also need to indicate cleanroom / low-gravity recipes
 * GT machine parts (pumps, conveyor belts, robot arms)
 * Multiblocks (maybe just show component blocks? The larger multiblocks probably won't fit into the NEI page)

 * Tinker's Construct diagrams? One per material:
   * Showing parts of that material
   * Maybe basic material properties in a mouse-over info button? Also show raw material item (ingot)
   * Icons at top for how to craft (parts table, casting, extruder)
   * Show which parts are not craftable (mainly for low-tier parts table materials, some parts cannot be crafted)
 * Also one per tinker's part:
   * Showing that part in all materials. Maybe mouse-over shows the raw material item (ingot), as well as how to craft?
   * Can select which attribute to sort by, and will sort the materials by that attribute

 * Some way to pre-select other NEI handlers. Like when looking up a plate from the GT material parts diagram, we probably don't want to get the material parts diagram pre-selected again since we were just looking at it. This happens because the custom diagrams get registered early in NEI, so they show up first in the tabs list, but we don't want to move them to the very end either. Seems like it might be tricky to do.