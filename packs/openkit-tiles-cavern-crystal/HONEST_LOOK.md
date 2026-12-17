# Honest look — cavern crystal tiles (256 export, viewed at 32 and 64 on charcoal)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| floor-slate | Yes | The flagstone cells with bevelled joints hold at 32 and 64. The pebbles and fine fractures are clearer at 64. This is deliberate: a dark slate flagstone floor with quiet fractures and small pebbles, not a rubble field or a wet floor. |
| floor-damp | Yes | The glossy puddles with their pale highlight arcs hold at 32; the stone cells go dark behind them. This is deliberate: a basalt floor with a few shallow puddles, kept calm so the highlights are the only bright note. |
| floor-moss | Yes | The green patches hold at 32 against the grey cells. The moss tufts and the green joints are clearer at 64. The brightest patch layer is a clear step greener than the stone; it keeps the patches readable on a busy floor. |
| floor-rubble | Yes | The faceted shards and the dark gaps between them hold at 32; this is the lightest and highest-contrast floor in the set. This is deliberate: faceted scree with sharp edges, clearly rougher than the flagstone floors. |
| water-deep | Partly | The dark teal reads as water at 32; the ripple rings are faint at 32 and clear at 64. The ring clusters repeat every 256px, and the repeat is visible in a 3×3 tiling. This is deliberate: a calm pool with few, soft ripples so it stays quiet under sprites. |
| water-shore | Yes | The stone band, the pale waterline with its foam dashes, and the teal water hold at 32. This is deliberate: a ragged stone ledge over shallow water that darkens toward the bottom edge, with a transparent ground above the stone. |
| wall-top | Partly | The angular boulders with dark crevices read at 64; at 32 they settle into a grey cobble close to the slate floor. This is deliberate: heavy boulders with thick dark gaps and lit upper edges, darker than the floors. |
| wall-face | Yes | The horizontal ledges and their lit lips hold at 32. The crevices and the fine strata lines are clearer at 64. This is deliberate: a layered cliff face with horizontal ledges, used above the cliff cap or below a floor edge. |
| wall-corner | Partly | The rounded transparent corner and its lit rim hold at 64; at 32 the rock texture merges with the cliff cap. This is deliberate: an outer corner with a rounded top-left and the same boulders as the cliff cap on the other sides. |
| crystal-amethyst | Yes | The tall central prism, the angled side crystals, and the violet glow hold at 32. This is deliberate: a rock collar with a cluster of faceted amethyst crystals, standing on a transparent ground. |
| crystal-teal | Yes | The teal prisms against the dark stone base hold at 32. This is deliberate: a luminous teal cluster on a dark stone base with a soft teal glow, a distinct silhouette from the amethyst cluster. |
| bridge-planks | Yes | The vertical planks and the two rope runs hold at 32. The rope twist, the nails, and the grain are clearer at 64. This is deliberate: weathered timber planks lashed by two ropes with knots at every plank joint, over a transparent gap. |

## Tiling

The four tiles in the 3×3 preview show no joint line, and half-tile shifted views of every seamless tile show none either. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 1.08× the 90th-percentile interior joint. Because each tile is 256px, all repeat patterns are visible when tiled: the pebbles, ripple rings, and moss patches recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The shoreline bottom edge matches the deep-water base colour but not the ripple pattern, so a faint tonal step can show at the join.
