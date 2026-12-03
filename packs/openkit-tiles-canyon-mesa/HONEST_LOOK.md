# Honest look — canyon mesa tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| red-sandstone | Yes | The terracotta slickrock with layered horizontal ripples and pale ochre streaks holds at 32. The ripple highlights and the fine mineral grains are clearer at 64. |
| cracked-clay | Yes | The buff-terracotta mud-crack plates with dark gaps hold at 32; the plate shapes stay organic polygons with three-way junctions. The bevelled plate rims and the hairline stress cracks are clearer at 64. |
| red-gravel | Yes | The rust-red scree chunks and rounded pebbles over ochre dust hold at 32. The chunk facets and the pebble highlights are clearer at 64. |
| sagebrush-dust | Yes | The grey-green sagebrush clumps with gold blooms on terracotta dust hold at 32 as small clumps. The leaf highlights and the individual rabbitbrush blossoms are clearer at 64. |
| river-gorge | Yes | The bright turquoise water with sinuous current lines and white foam streaks holds at 32. The current-line shading and the foam highlights are clearer at 64. |
| gorge-bank | Yes | The stepped terracotta ledge with pebbles above the turquoise water holds at 32 over a transparent top. The step shadows, the foam line, and the pebble highlights are clearer at 64. |
| mesa-cap | Yes | The ochre and sienna flagstones with lit bevels hold at 32. The shallow eroded hollows and the bevel highlights are clearer at 64. |
| cliff-strata | Yes | The rust, ochre, cream, and umber strata bands hold at 32 as broad horizontal stripes. The thin strata lines and the soft weathering streaks are clearer at 64. |
| mesa-corner | Partly | The rounded transparent corner with its pale rim holds at 64; at 32 the flagstone texture merges with the mesa-cap tile while the rim stays visible. |
| prickly-pear | Yes | The emerald-olive pads with coral-orange buds hold at 32 on a slate ground. The golden spine tufts and the pad highlights are clearer at 64. |
| layered-hoodoo | Yes | The banded red and ochre spire with its cap stone holds at 32 on a slate ground. The band edges, the soft flutes, and the fallen talus are clearer at 64. |
| plank-bridge | Yes | The sun-bleached vertical planks between two taut hemp ropes hold at 32 over a transparent gap. The grain lines, the nail heads, and the rope twist ticks are clearer at 64. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 0.99× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the mud-crack plates, the sagebrush bushes, the gravel scatter, and the cliff bands recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the mesa-cap tile with maxdiff 0. The gorge-bank bottom edge sits within a few colour steps of the river-gorge water, so the two tiles join smoothly.

