# Honest look — savanna grassland tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| tall-grass | Yes | The golden-straw grass with sweeping ochre and amber tufts holds at 32. The individual blade highlights and the dry-earth undertones are clearer at 64. |
| red-earth | Yes | The iron-red laterite with buff pebbles and pale dust streaks holds at 32. The pebble highlights and the fine speckles are clearer at 64. |
| cracked-clay | Yes | The pale-buff clay plates with dark crack lines hold at 32; the plate shapes stay organic polygons with three-way junctions. The bevelled plate rims and the hairline stress cracks are clearer at 64. |
| dry-scrub | Yes | The ochre soil with olive-khaki tussocks and pale-yellow blossom tufts holds at 32 as small green clumps. The individual blades and the blossom glows are clearer at 64. |
| watering-hole | Yes | The olive-teal water with pale-gold reflections holds at 32. The ripple highlights and the sparkle glints are clearer at 64. |
| water-edge | Yes | The muddy red-earth bank with golden reeds above the olive-teal water holds at 32 over a transparent top. The reed blades, the mud sheen, and the pebbles are clearer at 64. |
| kopje-rock | Yes | The buff-and-grey granite plates with orange lichen blotches hold at 32. The plate highlights and the lichen dots are clearer at 64. |
| earth-wall | Yes | The red-clay and sandstone strata with dark crevices hold at 32 as broad horizontal bands. The thin strata lines and the dry grass roots are clearer at 64. |
| kopje-corner | Partly | The rounded transparent corner with its pale rim holds at 64; at 32 the granite plate texture merges with the kopje-rock tile while the rim stays visible. |
| acacia-tree | Yes | The flat-topped olive-and-sage canopy lobes over the slim trunk hold at 32 on a slate ground. The individual lobe highlights and the leaf glints are clearer at 64. |
| termite-mound | Yes | The red-ochre fluted spires on their buttressed base hold at 32 on a slate ground. The flutes and the sunlit ridges are clearer at 64. |
| log-bridge | Yes | The weathered vertical poles between two runner beams hold at 32 over a transparent gap. The grain lines and the knots are clearer at 64. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 0.82× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the grass tufts, the clay plates, the granite plates, and the strata bands recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the kopje-rock tile with maxdiff 0. The water-edge bottom edge sits within a few colour steps of the watering-hole water, so the two tiles join smoothly.

