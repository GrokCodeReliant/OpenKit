# Honest look — sunken temple tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| verdigris-ashlar | Yes | The turquoise courses in staggered running bond hold at 32. The drafted margins and the salt patina are clearer at 64. |
| silt-shoal | Yes | The blue-green ochre silt holds at 32 as soft green-grey. The seashell chips and the current ripples are clearer at 64. |
| jade-shallows | Yes | The emerald shallows with pale caustics hold at 32. The ribbon highlights and the depth patches are clearer at 64. |
| mosaic-court | Yes | The fish-scale tesserae hold at 32 as pale turquoise scallops with warm accents. The scale highlights are clearer at 64. |
| patina-inlay | Yes | The verdigris units with warm medallions hold at 32. The stepped border trim and the five lobes are clearer at 64. |
| quayside-coping | Yes | The turquoise coping above the jade shallows holds at 32 over a transparent top. The weed tufts and the trailing strands are clearer at 64. |
| shrine-tiers | Yes | The green courses with pale cornice bands hold at 32 as two broad tiers. The trailing kelp and the cornice studs are clearer at 64. |
| kelp-ribbons | Yes | The emerald ribbons hold at 32 as wavy green bands. The midrib highlights and the bubbles are clearer at 64. |
| ashlar-corner | Partly | The rounded transparent corner with its green trim holds at 64; at 32 the ashlar texture merges with the verdigris-ashlar tile while the trim stays visible. |
| column-drum | Yes | The pale fluted drum with its green mantle holds at 32 on a slate ground. The flutes and the barnacles are clearer at 64. |
| brazier-plinth | Yes | The green octagon with aqua centre holds at 32 on a slate ground. The five bosses and the caustic arcs are clearer at 64. |
| flooded-promenade | Yes | The parallel turquoise walk units between green side copings hold at 32 over a transparent gap. The chiselled grooves and the studs are clearer at 64. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 0.96× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the ashlar courses, the caustic ribbons, the scale tesserae, and the silt ripples recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the verdigris-ashlar tile with maxdiff 0. The quayside-coping bottom edge sits within a few colour steps of the shallows, so the two tiles join smoothly.

