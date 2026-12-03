# Honest look — terracotta courtyard tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| cotto-bond | Yes | The russet flags with sandy grout hold at 32. The firing mottles and the firing pits are clearer at 64. |
| majolica-scales | Yes | The cobalt, cream, and saffron scales hold at 32 as a bright scalloped pattern. The glazed rings and the sheen are clearer at 64. |
| riverstone-walk | Yes | The mixed riverstones hold at 32 as a speckled cream, grey, and ochre walk. The riverstone highlights and the curving lines are clearer at 64. |
| lime-stucco | Yes | The warm white plaster holds at 32 as a soft cream ground. The trowel arcs and the terracotta bloom are clearer at 64. |
| pantile-enclosure | Yes | The ruddy barrel crown over white plaster holds at 32 over a transparent top. The limewash flakes and the block grooves are clearer at 64. |
| cistern-kerb | Yes | The terracotta kerb and cobalt band above the turquoise cistern hold at 32 over a transparent top. The front roundels and the ripples are clearer at 64. |
| stucco-flights | Yes | The white treads over terracotta risers hold at 32 as two levels. The trowel arcs and the nosing highlights are clearer at 64. |
| cistern-ripple | Yes | The turquoise cistern holds at 32. The caustic light, the glazed floor, and the glints are clearer at 64. |
| cotto-corner | Partly | The rounded transparent corner with its lime-white trim holds at 64; at 32 the paver texture merges with the cotto-bond tile while the trim stays visible. |
| majolica-medallion | Yes | The cobalt band and the six saffron petals hold at 32 on a slate ground. The dot border and the glaze sheen are clearer at 64. |
| planter-kerb | Yes | The terracotta octagon with dark humus holds at 32 on a slate ground. The five oleaster sprigs and the olives are clearer at 64. |
| olivewood-footway | Yes | The weathered slats between rails over the turquoise runnel hold at 32. The swirling grain, the knots, and the pegs are clearer at 64. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 0.98× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the cotto bond, the scale colours, the riverstone mix, and the caustic light recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the cotto-bond tile with maxdiff 0. The cistern-kerb bottom edge sits within a few colour steps of the cistern, so the two tiles join smoothly.

