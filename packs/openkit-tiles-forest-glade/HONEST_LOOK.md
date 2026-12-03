# Honest look — forest glade tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| grass-lush | Yes | The tufted blades and the lighter clover leaves hold at 32 as a lively green. The individual blades and the clover trefoils are clearer at 64. This is deliberate: a bold, evenly spread meadow with no bare patches, so it works as the base ground. |
| grass-wildflower | Yes | The yellow, white, and violet blooms hold at 32 as bright flecks on the grass. The petals are clearer at 64. This is deliberate: sparse, tiny blooms in three kinds over a calmer grass than the lush tile, so the flowers read as accents. |
| soil-trail | Yes | The warm brown packed earth, the pale pebbles, and the dark twigs hold at 32. The cracks and the earth plates are clearer at 64. This is deliberate: a flat, evenly toned path with no ruts, so it can run in any direction. |
| moss-floor | Yes | The moss mounds and the orange and rust leaves hold at 32. The leaf ribs and the pine needle bundles are clearer at 64. This is deliberate: a dark green floor with warm leaf accents, deeper than the grass tiles. |
| brook-water | Partly | The teal reads as clear water at 32, and the pale streaks read as flow. The pebble hints are faint at 32 and clear at 64. The streak and pebble pattern repeats every 256px, and the repeat is visible in a 3×3 tiling. This is deliberate: gentle horizontal current lines with a few pebbles, calm enough to sit under sprites. |
| brook-bank | Yes | The grass fringe, the brown earthen lip, the white foam dashes, and the teal water hold at 32. This is deliberate: a grassy bank with a ragged top edge over a transparent ground and a narrow earthen lip above the water. |
| canopy-top | Partly | The layered oak leaves and the gold dapple read at 64; at 32 they settle into a dark green texture close to the moss floor in value. This is deliberate: dense overlapping leaves in four greens, darker than every ground tile, so it reads as an impassable wall. |
| cliff-hedge | Yes | The horizontal earth ledges with their green moss lips and the four vertical roots hold at 32. The stones and the rootlets are clearer at 64. This is deliberate: a layered earth face with moss on each ledge and tangled roots running top to bottom. |
| canopy-corner | Partly | The rounded, leaf-scalloped transparent corner and its light rim hold at 64; at 32 the leaf texture merges with the canopy-top tile. This is deliberate: an outer corner with a rounded top-left and the same leaves as canopy-top on the other sides. |
| fern-cluster | Yes | The fanned green fronds and the red toadstool caps with white spots hold at 32. This is deliberate: nine fronds in three greens above a small earth mound, with three toadstools of different sizes, standing on a transparent ground. |
| fallen-log | Yes | The long horizontal trunk, the moss along its top, and the pale cut end hold at 32. The bark ridges and the growth rings are clearer at 64. This is deliberate: a weathered oak trunk lying left to right with a branch stub and a few fallen leaves, on a transparent ground. |
| footbridge | Yes | The vertical planks, the two round beams, and the pale twine wraps hold at 32. The plank grain and the nails are clearer at 64. This is deliberate: warm timber planks resting on two round beams, with a twine wrap at every plank joint, over a transparent gap. |

## Tiling

The four tiles in the 3×3 preview show no joint line, and half-tile shifted views of every seamless tile show none either. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 1.09× the 90th-percentile interior joint. Because each tile is 256px, all repeat patterns are visible when tiled: the clover, the blooms, the canopy leaves, and the brook pebbles recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner's right and bottom edges match canopy-top to within one 8-bit level (a single edge pixel differs by 1). The bank bottom edge matches the brook-water base colour but not its streak pattern, so a faint tonal step can show at the join.
