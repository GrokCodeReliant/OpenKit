# Honest look — cloud citadel tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| cumulus-sea | Yes | The silver-white cumulus billows on periwinkle blue with golden-cream crests hold at 32. The crest glints and the soft belly shading are clearer at 64. |
| marble-floor | Yes | The ivory marble slabs with diagonal pale-gold veins hold at 32; the staggered running bond keeps every joint a three-way meeting. The fine veins and the bevelled slab rims are clearer at 64. |
| alabaster-pebble | Yes | The pearl-white and celadon pebbles in warm ivory grout hold at 32. The inner swirl lines and the glints are clearer at 64. |
| sky-moss | Yes | The celadon-mint turf with golden-white five-petal blossoms holds at 32 as pale stars on soft green. The tiny blades and the petal outlines are clearer at 64. |
| azure-pool | Yes | The sky-cerulean water with pale-gold ripples and soft cloud reflections holds at 32. The ripple highlights and the sparkle glints are clearer at 64. |
| pool-edge | Yes | The ivory marble coping with its celadon moss terrace above the cerulean water holds at 32 over a transparent top. The gold trim lines, the blossoms, and the moss blades are clearer at 64. |
| gilded-terrace | Yes | The cream and champagne hexagonal pavers with gold inlay rings hold at 32. The inlay dots and the bevelled paver rims are clearer at 64. |
| parapet-wall | Yes | The ivory marble courses with gold trim bands hold at 32 as broad horizontal layers. The gold beads, the veins, and the fine grooves are clearer at 64. |
| terrace-corner | Partly | The rounded transparent corner with its ivory and gold rim holds at 64; at 32 the hexagonal paver texture merges with the gilded-terrace tile while the gold rim stays visible. |
| golden-bonsai | Yes | The wind-swept celadon-emerald pads on the curved trunk with a periwinkle shadow hold at 32 on a slate ground. The gold needle tips and the cloud puffs at the base are clearer at 64. |
| lotus-cluster | Yes | The pearl and rose-gold lotus blooms on celadon lily pads hold at 32 on a slate ground. The petal layers, the dew drops, and the pad veins are clearer at 64. |
| sky-bridge | Yes | The ivory marble slabs between twin gold-trimmed rails hold at 32 over a transparent gap. The gold veins, the studs, and the rail joints are clearer at 64. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 1.10× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the cloud billows, the marble slabs, the water ripples, and the hexagonal pavers recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the gilded-terrace tile with maxdiff 0. The pool-edge bottom edge sits within a few colour steps of the azure-pool water, so the two tiles join smoothly.

