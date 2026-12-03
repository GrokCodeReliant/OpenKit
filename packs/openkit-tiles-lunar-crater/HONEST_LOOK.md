# Honest look — lunar crater tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| regolith-powder | Yes | The cool silver-grey ground holds at 32 as soft speckled grey. The micro-pocks and the tiny pebbles are clearer at 64. |
| mare-flats | Yes | The dark charcoal floor with thin fractures holds at 32. The fracture highlights and the pale pockets are clearer at 64. |
| crater-pocks | Yes | The silver ground with dark crater bowls holds at 32. The sun-bright crests and the small secondary craters are clearer at 64. |
| hull-panels | Yes | The titanium panels in staggered running bond hold at 32. The brushed grain and the corner bolts are clearer at 64. |
| solar-array | Yes | The cobalt cell rows with silver busbars hold at 32 as blue stripes. The finger lines and the sheen are clearer at 64. |
| crater-scarp | Yes | The stepped silver escarpment above the charcoal floor holds at 32 over a transparent top. The sun-bright step edges and the small pebbles are clearer at 64. |
| crater-ridge | Yes | The dark slopes with bright ledge crests hold at 32 as two broad tiers. The slope blotches and the pale spills are clearer at 64. |
| rover-ruts | Yes | The two parallel tracks hold at 32 as darker grey bands. The chevron ribs and the raised track edges are clearer at 64. |
| hull-corner | Partly | The rounded transparent corner with its gold trim holds at 64; at 32 the panel texture merges with the hull-panels tile while the trim stays visible. |
| ejecta-blocks | Yes | The angular dark blocks with silver aprons hold at 32 on a slate ground. The sun-bright slopes and the low-sun shadows are clearer at 64. |
| beacon-pod | Yes | The white octagon with its cobalt annulus holds at 32 on a slate ground. The three feet, the gold trim, and the sensor dots are clearer at 64. |
| airlock-gangway | Yes | The parallel titanium slats between gold edge trims hold at 32 over a transparent gap. The slat ribs and the beam bolts are clearer at 64. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 1.00× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the regolith pocks, the craters, the hull panels, and the cell rows recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the hull-panels tile with maxdiff 0. The crater-scarp bottom edge sits within a few colour steps of the mare floor, so the two tiles join smoothly.

