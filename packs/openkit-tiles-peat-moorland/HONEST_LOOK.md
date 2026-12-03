# Honest look — peat moorland tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| ling-sward | Yes | The umber sod with plum dots holds at 32. The bell-bloom dots and the bent fans are clearer at 64. |
| cottongrass-sedge | Yes | The khaki sphagnum with white dots holds at 32. The nodding plumes and the sedge fans are clearer at 64. |
| turbary-sods | Yes | The dark brown bands hold at 32. The top skin and the spade marks are clearer at 64. |
| grus-spread | Yes | The grey chips hold at 32 as a speckled spread. The facets and the feldspar flecks are clearer at 64. |
| drystone-dyke | Yes | The grey bands with dark joints hold at 32. The pinners and the crottle flecks are clearer at 64. |
| burn-brae | Yes | The dark brae above tea-brown holds at 32 over a transparent top. The ling fringe and the foam flecks are clearer at 64. |
| hagg-risers | Yes | The umber landings over grey risers hold at 32 as two levels. The ling clumps and the bent fans are clearer at 64. |
| tea-burn | Yes | The tea-brown holds at 32. The current lines and the foam flecks are clearer at 64. |
| ling-corner | Partly | The rounded transparent corner with its rust trim holds at 64; at 32 the ling texture merges with the ling-sward tile while the trim stays visible. |
| mire-flush | Yes | The dark oval inside an khaki girdle holds at 32 on a slate ground. The plumes and the sheen are clearer at 64. |
| tor-clitter | Yes | The pale grey tor inside a dark ling girdle holds at 32 on a slate ground. The bedding joints and the clitter are clearer at 64. |
| clapper-causey | Yes | The grey flags over tea-brown hold at 32. The flag joints and the ling banks are clearer at 64. |

## Tiling

The four tiles in the 3×3 preview show continuous detail through every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 0.94× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the ling clumps, the plumes, the dyke bands, and the foam flecks recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the ling-sward tile with maxdiff 0. The burn-brae bottom edge sits within a few colour steps of the burn, so the two tiles join smoothly.

