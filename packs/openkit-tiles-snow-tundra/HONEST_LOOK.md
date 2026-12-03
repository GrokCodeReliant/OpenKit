# Honest look — snow tundra tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| snow-fresh | Yes | The white wind ripples and the blue drift shadows hold at 32 as a bright, soft ground. The individual ripple lines are clearer at 64. This is deliberate: a bright, low-contrast field so sprites and overlays stand out against it. |
| snow-packed | Partly | The trodden hollows and the dark pebbles with white frost caps hold at 64; at 32 the hollows blur and the tile reads close to the fresh snow, separated mainly by its darker blue tone and the pebbles. This is deliberate: a duller blue-grey snow with icy sheen and frosted pebbles, so a trail reads against the fresh snowfield. |
| permafrost | Yes | The grey-brown ground plates with snow in the joints, the straw sedge tufts, and the rock frost caps hold at 32. The lichen dots are clearer at 64. This is deliberate: patterned frozen ground with pale tufts, the earthiest tile in the set. |
| ice-sheet | Yes | The saturated glacial blue and the dark fracture lines hold at 32. The air bubbles and the diagonal frost reflections are clearer at 64. This is deliberate: a clear, bright blue floor with short fractures and glints, distinct from the snow and the water. |
| water-icy | Partly | The dark navy reads as cold water at 32, and the pale slush streaks read as drift. The small floes and the current lines are faint at 32 and clear at 64. The streak pattern repeats every 256px, and the repeat is visible in a 3×3 tiling. This is deliberate: a dark, calm stream with pale slush so it stays quiet under sprites. |
| ice-shore | Yes | The white snow bank with its lumpy top edge, the pale blue ice rim with its icicles, and the navy water hold at 32. This is deliberate: a snow bank over a transparent ground, an ice edge, and water that deepens toward the bottom edge. |
| cliff-top | Partly | The slate boulders with their white snow caps read at 64; at 32 they settle into a grey cobble with white flecks. This is deliberate: angular slate boulders with thick dark gaps and snow caps set on the lit side, darker than every ground tile, so it reads as an impassable plateau. |
| cliff-face | Yes | The horizontal granite ledges with their white snow lips and the blue icicles hold at 32. The crevices, the granite speckle, and the fine strata lines are clearer at 64. This is deliberate: a layered face with a snow lip and a row of icicles on each ledge. |
| cliff-corner | Partly | The rounded transparent corner and its white snow rim hold at 64; at 32 the boulder texture merges with the cliff-top tile. This is deliberate: an outer corner with a rounded top-left and the same boulders as cliff-top on the other sides. |
| pine-sapling | Yes | The stacked dark green tiers with white snow caps and the central tall pine hold at 32. This is deliberate: five pines of three sizes on one snowdrift, standing on a transparent ground. |
| ice-spire | Yes | The tall central prism, the angled side crystals, and the pale cyan glow hold at 32. This is deliberate: a cluster of faceted ice crystals rising from a white snowdrift, a cool blue counterpart to the pine overlay. |
| timber-bridge | Yes | The vertical grey-brown planks, the two round beams with snow on top, and the dark iron bands hold at 32. The frost flecks, the grain, and the icicles are clearer at 64. This is deliberate: weathered planks resting on two round beams, with snow dust on the plank ends and an iron band at every plank joint, over a transparent gap. |

## Tiling

The four tiles in the 3×3 preview show no joint line, and half-tile shifted views of every seamless tile show none either. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 1.14× the 90th-percentile interior joint. Because each tile is 256px, all repeat patterns are visible when tiled: the pebbles, the drift lenses, the ice fractures, the slush streaks, and the boulders recur every 256px. Mixing tiles in a map hides most of it. The highest joint ratio belongs to snow-fresh, a near-white tile where the wrap joint differs from its neighbours by under 2 grey levels.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The shore bottom edge matches the water-icy base colour but not its slush pattern, so a faint tonal step can show at the join.
