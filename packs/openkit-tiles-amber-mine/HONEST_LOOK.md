# Honest look — amber mine tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| shale-courses | Yes | The dark courses with bright resin joints hold at 32. The laminations and the small resin flecks are clearer at 64. |
| resin-vein | Yes | The bright resin veins on dark shale hold at 32. The vein highlights and the tiny resin beads are clearer at 64. |
| lignite-chippings | Yes | The dark speckled floor holds at 32 with bright gold flecks. The chip facets and the ochre fines are clearer at 64. |
| honey-banding | Yes | The ochre and honey layers hold at 32 as wavy warm stripes. The resin ripples and the speckle are clearer at 64. |
| gallery-shoring | Yes | The lumber beams over dark courses hold at 32 as two broad levels. The bolts and the resin pockets are clearer at 64. |
| seep-overhang | Yes | The dark ledge above the honey-gold resin holds at 32 over a transparent top. The hanging beads and the chippings are clearer at 64. |
| excavation-benches | Yes | The ochre treads over dark courses hold at 32 as two levels. The oozing resin runs and the tread granules are clearer at 64. |
| sap-mere | Yes | The honey-gold resin holds at 32 as warm orange. The swirling currents and the bubbles are clearer at 64. |
| shale-corner | Partly | The rounded transparent corner with its resin trim holds at 64; at 32 the course texture merges with the shale-courses tile while the trim stays visible. |
| fossil-nodule | Yes | The gold nodule in its dark matrix holds at 32 on a slate ground. The trapped frond and the highlight are clearer at 64. |
| geode-collar | Yes | The dark octagon with a bright five-facet prism holds at 32 on a slate ground. The facet shading and the bolts are clearer at 64. |
| sap-trestle | Yes | The parallel lumber boards between bolted beams hold at 32 over a transparent gap. The lumber grain and the bolts are clearer at 64. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 0.87× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the shale courses, the resin veins, the resin currents, and the sediment layers recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the shale-courses tile with maxdiff 0. The seep-overhang bottom edge sits within a few colour steps of the resin, so the two tiles join smoothly.

