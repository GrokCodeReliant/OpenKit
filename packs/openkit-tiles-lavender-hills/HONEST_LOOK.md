# Honest look — lavender hills tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| lavender-rows | Yes | The parallel rows of violet and lilac bloom tufts between pale-ochre soil strips hold at 32 as purple bands. The individual blossom spikes and the soil furrow lines are clearer at 64. |
| limestone-path | Yes | The cream-ivory cobbles with ochre seams hold at 32. The cobble highlights, the fine speckles, and the thyme sprigs are clearer at 64. |
| thyme-meadow | Yes | The pale sage grass with lilac-pink thyme clusters holds at 32 as soft pink dots. The five-petal blossoms and the grass blades are clearer at 64. |
| sunlit-terracotta | Yes | The hexagonal sienna, apricot, and buff tiles with dark grout hold at 32 as a honeycomb. The bevel highlights and the clay speckles are clearer at 64. |
| mill-stream | Yes | The sky-blue water with silver-white ripples and pale pebbles holds at 32. The pebble highlights and the sparkle glints are clearer at 64. |
| stream-bank | Yes | The sage-and-limestone bank with violet lavender tufts above the sky-blue water holds at 32 over a transparent top. The grass tufts, the limestone chips, and the lavender blossoms are clearer at 64. |
| courtyard-slab | Yes | The cream-and-honey limestone flagstones with lit bevels hold at 32. The fossil spirals and the fine speckles are clearer at 64. |
| dry-stone-wall | Yes | The stacked pale limestone courses with sage moss pockets hold at 32. The stone highlights and the moss pockets are clearer at 64. |
| slab-corner | Partly | The rounded transparent corner with its pale rim holds at 64; at 32 the flagstone texture merges with the courtyard-slab tile while the rim stays visible. |
| olive-tree | Yes | The silvery-sage olive canopy with dark-purple olives and a warm shadow holds at 32 on a slate ground. The individual leaves, the olive highlights, and the branch glimpses are clearer at 64. |
| lavender-bush | Yes | The rounded violet-spiked shrub on its silvery-green mound holds at 32 on a slate ground. The individual blossoms and the lilac highlights are clearer at 64. |
| stone-footbridge | Yes | The cream limestone dressed stones between two low parapet curbs hold at 32 over a transparent gap. The stone chisel marks and the curb joints are clearer at 64. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 1.10× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the lavender rows, the terracotta hexagons, the cobbles, and the wall courses recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the courtyard-slab tile with maxdiff 0. The stream-bank bottom edge sits within a few colour steps of the mill-stream water, so the two tiles join smoothly.

