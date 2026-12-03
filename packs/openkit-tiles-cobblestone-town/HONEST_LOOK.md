# Honest look — cobblestone town tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| cobble-street | Yes | The rounded grey and warm-tan stones with lit rims and dark sandy mortar hold at 32 as a stone mosaic. The wear highlights and the mortar grit are clearer at 64. This is deliberate: river cobbles of many sizes packed tightly, with a gentle top-left light. |
| flagstone-plaza | Yes | The cream slabs in five staggered rows with fine mortar lines hold at 32 as pale brickwork. The corner chips and the faint dressing lines are clearer at 64. This is deliberate: formal ashlar paving, the lightest and calmest ground in the set. |
| dirt-lane | Yes | The ochre-brown ground with two wagon-rut bands and pale gravel flecks holds at 32. The soft horizontal ripples and the pebble highlights are clearer at 64. This is deliberate: packed market-lane dirt with rut bands that run left to right. |
| trimmed-lawn | Yes | The bright emerald grass with alternating mowing stripes and white daisies holds at 32. The clover leaves and the grass blades are clearer at 64. This is deliberate: a tidy park lawn with eight stripes, three-leaf clover, and six-petal daisies. |
| canal-water | Yes | The blue-teal water with pale current ripples and white glints holds at 32. The darker ripple shadows and the sunlit patches are clearer at 64. This is deliberate: clear water with horizontal current ripples and short sunlit glint streaks. |
| quay-edge | Yes | The cream coping slabs, the ochre embankment courses, the iron mooring rings, and the blue water hold at 32 under a transparent top. This is deliberate: a dressed-stone embankment with two iron rings, a wavy waterline, and water that settles to the canal-water base colour at the bottom edge. |
| slate-roof-top | Yes | The slate-blue shingles in eight staggered courses hold at 32 as blue-grey scales. The edge highlights, the weathering streaks, and the pale lichen specks are clearer at 64. This is deliberate: neat horizontal courses with a soft shadow beneath each course. |
| stone-wall-face | Yes | The warm limestone blocks in six staggered courses with recessed mortar hold at 32. The block bevels and the green moss specks gathered near the foot are clearer at 64. This is deliberate: ochre blocks darker than the plaza slabs, with moss thickest along the bottom course. |
| slate-roof-corner | Partly | The rounded transparent corner with its pale ridge cap holds at 64; at 32 the shingle texture merges with the slate-roof-top tile. This is deliberate: an outer roof corner with a rounded top-left and the same shingles as slate-roof-top on the other sides. |
| flower-bed | Yes | The round stone rim, the dark soil, and the crimson, gold, and violet blossom clusters hold at 32 on a slate ground. The petal edges and the leaf shapes are clearer at 64. This is deliberate: seventeen rim stones around a soil disc, with five-petal and six-petal flower heads in three colour clusters. |
| fountain-basin | Yes | The eight-sided cream rim, the blue water, and the tiered central spout hold at 32 on a slate ground. The carved rim panels, the ripple rings, and the curved spray arcs are clearer at 64. This is deliberate: an octagonal limestone basin with eight curved spray arcs falling from a three-tier spout. |
| arch-bridge | Yes | The cobbled deck between two cream stone curbs holds at 32 over a transparent gap. The curb bevels and the cobble highlights are clearer at 64. This is deliberate: three staggered rows of river cobbles with a dressed-stone parapet curb along the top and bottom edges. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 0.73× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the cobble layout, the plaza slab rows, the shingle courses, and the water glints recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the slate-roof-top tile with maxdiff 0. The quay-edge bottom edge carries the canal-water base colour while its ripple pattern differs, so a faint tonal step can show at the join.

