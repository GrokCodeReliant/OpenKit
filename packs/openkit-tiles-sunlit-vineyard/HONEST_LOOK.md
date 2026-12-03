# Honest look — sunlit vineyard tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| red-loam | Yes | The red-ochre furrows with pale pebbles hold at 32 as warm striped earth. The herb tufts, the lilac flower dots, and the clods are clearer at 64. |
| travertine-flagstone | Yes | The honey-ochre flagstones in staggered running bond hold at 32. The travertine pits and the bevelled rims are clearer at 64. |
| gravel-lane | Yes | The pale cream crushed stone with soft wheel ruts holds at 32. The individual stones and the silver-green leaves are clearer at 64. |
| sienna-patio | Yes | The burnt-sienna square tiles in staggered running bond hold at 32. The bevelled edges, the sheen, and the clay speckles are clearer at 64. |
| canal-water | Yes | The turquoise water over its stone bed holds at 32 with bright ripple lines. The bed stones and the floating vine leaves are clearer at 64. |
| canal-bank | Yes | The ochre cut-stone lip with green-gold tufts above the turquoise water holds at 32 over a transparent top. The stone pits and the blade tips are clearer at 64. |
| retaining-wall | Yes | The tiered warm stone courses with pale ledges hold at 32 as two broad terraces. The ivy leaves and the stone pits are clearer at 64. |
| trellis-canopy | Yes | The parallel honey-wood slats with green vine leaves and purple grape bunches hold at 32. The leaf veins, the berries, and the tendrils are clearer at 64. |
| patio-corner | Partly | The rounded transparent corner with its pale clay rim holds at 64; at 32 the tile texture merges with the sienna-patio tile while the rim stays visible. |
| grape-arbor | Yes | The lobed vine leaves with purple grape bunches hold at 32 on a slate ground as a round green cluster. The berry highlights and the tendrils are clearer at 64. |
| cypress-tree | Yes | The deep-emerald canopy with its long shadow holds at 32 on a slate ground. The foliage spiral reads clearly at 64. |
| arch-bridge | Yes | The pale paving blocks between two stone parapets hold at 32 over a transparent gap. The arched edge shading and the stone pits are clearer at 64. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 0.99× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the furrows, the flagstones, the water ripples, and the clay tiles recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the sienna-patio tile with maxdiff 0. The canal-bank bottom edge sits within a few colour steps of the canal-water water, so the two tiles join smoothly.

