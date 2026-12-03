# Honest look — redwood canopy tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| needle-duff | Yes | The rust needle litter holds at 32 as warm combed texture. The cones, twigs, and single needles are clearer at 64. |
| sorrel-carpet | Yes | The bright green sorrel holds at 32 as a dense carpet. The heart-shaped leaflets and the pink blooms are clearer at 64. |
| swordfern-understory | Yes | The green swordfern sprays over dark humus hold at 32. The pinnae and the needle litter are clearer at 64. |
| cushion-humus | Yes | The sage and emerald cushions on dark humus hold at 32. The stipple texture and the dew dots are clearer at 64. |
| bole-cribbing | Yes | The russet boles under a green pad hold at 32 over a transparent top. The bark ridges and the verdure flecks are clearer at 64. |
| tannin-shoreline | Yes | The duff rise above tea-brown rill holds at 32 over a transparent top. The rootlets and the stony fringe are clearer at 64. |
| root-treads | Yes | The brown treads over russet risers hold at 32 as two levels. The board grain and the needles are clearer at 64. |
| tannin-rill | Yes | The tea-brown rill holds at 32. The stony knobs, the drifting needles, and the glints are clearer at 64. |
| duff-corner | Partly | The rounded transparent corner with its sage trim holds at 64; at 32 the needle texture merges with the needle-duff tile while the trim stays visible. |
| heartwood-rings | Yes | The pale growth rings inside the russet bark hold at 32 on a slate ground. The check and the bark fibres are clearer at 64. |
| fairy-circle | Yes | The seven green sprouts around a soft clearing hold at 32 on a slate ground. The sprout whorls and the duff are clearer at 64. |
| puncheon-footwalk | Yes | The russet slats between rails over tea-brown rill hold at 32. The grain and the pegs are clearer at 64. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 0.94× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the needle drifts, the sorrel spread, the swordfern crowns, and the ripples recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the needle-duff tile with maxdiff 0. The tannin-shoreline bottom edge sits within a few colour steps of the rill, so the two tiles join smoothly.

