# Honest look — salt flats tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| halite-coursing | Yes | The white coursing with rose mortar hold at 32. The cleavage facets and the sparkles are clearer at 64. |
| crust-polygons | Yes | The raised white seams around ivory polygons hold at 32. The seam shading and the sparkles are clearer at 64. |
| alkali-mudflat | Yes | The buff flat holds at 32 as warm cream with faint ripples. The salt grains are clearer at 64. |
| brine-mirror | Yes | The pale-aqua film holds at 32 with soft bright bands. The shimmer lines and the sparkles are clearer at 64. |
| dike-retainer | Yes | The bleached boards over white coursing hold at 32 as two levels. The pegs and the salt bloom are clearer at 64. |
| pan-brink | Yes | The white salt ledge above the rose brine holds at 32 over a transparent top. The drips and the crust lumps are clearer at 64. |
| evap-cascade | Yes | The pink treads over white coursing hold at 32 as two levels. The mineral drips and the tread sparkle are clearer at 64. |
| rose-brine | Yes | The dusty rose brine holds at 32. The foam rings and the ripple highlights are clearer at 64. |
| halite-corner | Partly | The rounded transparent corner with its rose trim holds at 64; at 32 the course texture merges with the halite-coursing tile while the trim stays visible. |
| halite-rosette | Yes | The pale pan spread with its bright six-blade rosette holds at 32 on a slate ground. The blade highlights and the hub are clearer at 64. |
| brine-sluice | Yes | The bleached octagon with a rose centre holds at 32 on a slate ground. The swirl and the five pegs are clearer at 64. |
| dike-duckboards | Yes | The parallel bleached boards between pegged stringers hold at 32 over a transparent gap. The grain and the salt crust are clearer at 64. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 0.86× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the halite coursing, the crust seams, the shimmer bands, and the foam rings recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the halite-coursing tile with maxdiff 0. The pan-brink bottom edge sits within a few colour steps of the brine, so the two tiles join smoothly.

