# Honest look — karst limestone tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| clint-pavement | Yes | The pale clints with dark grykes hold at 32. The solution pits and the runnels are clearer at 64. |
| sinter-ripples | Yes | The warm ivory sinter holds at 32 as soft ochre texture. The scalloped micro-ridges are clearer at 64. |
| sedum-fissures | Yes | The pale clints with green dots in the grykes hold at 32. The sedum stipple is clearer at 64. |
| chalk-spall | Yes | The pale spalls hold at 32 as a light speckled spread. The facets and the fines are clearer at 64. |
| dressed-escarpment | Yes | The cream coursework with grey joints holds at 32. The flutes and the sage flecks are clearer at 64. |
| rimstone-verge | Yes | The cream brim above turquoise holds at 32 over a transparent top. The scalloped front and the ridges are clearer at 64. |
| rimstone-ledges | Yes | The turquoise landings over pale risers hold at 32 as two levels. The rimstone lips and the glints are clearer at 64. |
| turquoise-spring | Yes | The bright turquoise holds at 32. The caustics and the glints are clearer at 64. |
| clint-corner | Partly | The rounded transparent corner with its ochre trim holds at 64; at 32 the clint texture merges with the clint-pavement tile while the trim stays visible. |
| sinkhole-doline | Yes | The pale girdle around a dark funnel holds at 32 on a slate ground. The ledges and the spalls are clearer at 64. |
| tufa-cupola | Yes | The ochre cupola with a turquoise eye holds at 32 on a slate ground. The pores and the rivulets are clearer at 64. |
| lintel-overpass | Yes | The pale lintel over turquoise holds at 32. The upstands and the flutes are clearer at 64. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 0.86× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the clint layout, the scalloped ridges, the spall spread, and the caustics recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the clint-pavement tile with maxdiff 0. The rimstone-verge bottom edge sits within a few colour steps of the spring, so the two tiles join smoothly.

