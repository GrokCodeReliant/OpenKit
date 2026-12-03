# Honest look — tidepool basalt tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| hex-columns | Yes | The dark hexagons with pale bevels hold at 32. The facets and the glistening sheen are clearer at 64. |
| barnacle-outcrop | Yes | The dark basalt with ivory barnacle clusters holds at 32. The barnacle openings and the limpet rings are clearer at 64. |
| wrack-drape | Yes | The bottle-green straps over dark slate hold at 32. The strap highlights and the ulva edges are clearer at 64. |
| tidepool-shimmer | Yes | The emerald-turquoise tidepool holds at 32. The caustics, the submerged hexagons, and the spume flecks are clearer at 64. |
| seawall-capstones | Yes | The pale capstones over dark layers hold at 32 over a transparent top. The spray speckle and the barnacles are clearer at 64. |
| ledge-plunge | Yes | The dark colonnade above the turquoise tidepool holds at 32 over a transparent top. The bevel facets and the spume fringe are clearer at 64. |
| tidal-stairs | Yes | The glistening treads over dark risers hold at 32 as two levels. The puddles and the barnacled nosings are clearer at 64. |
| actinia-tidepool | Yes | The turquoise tidepool holds at 32 with bright pink dots. The actinia frills and the pebbles are clearer at 64. |
| hex-corner | Partly | The rounded transparent corner with its pale trim holds at 64; at 32 the hexagon texture merges with the hex-columns tile while the trim stays visible. |
| actinia-crown | Yes | The pink six-lobed actinia in a turquoise hollow holds at 32 on a slate ground. The tentacle tips and the circlet of basalt tops are clearer at 64. |
| rockpool-outflow | Yes | The dark frame with five wrought bars holds at 32 on a slate ground. The bolts and the rust flecks are clearer at 64. |
| driftwood-boardway | Yes | The pale slats between beams over turquoise hold at 32. The grain, the knots, and the pegs are clearer at 64. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 0.93× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the hexagon layout, the barnacle clusters, the ribbon sweep, and the caustics recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the hex-columns tile with maxdiff 0. The ledge-plunge bottom edge sits within a few colour steps of the tidepool, so the two tiles join smoothly.

