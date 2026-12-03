# Honest look — desert oasis tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| sand-rippled | Yes | The pale crest lines over golden sand hold at 32 as warm horizontal stripes. The ochre shadow lines under each crest are clearer at 64. This is deliberate: continuous wavy crests running left to right with soft dune swells between them, so the sand has a clear wind direction. |
| sand-cracked | Yes | The dark crack network and the pale plate edges hold at 32. The pebbles and the dust in the cracks are clearer at 64. This is deliberate: a polygonal clay pan with deep cracks and curled plate edges, the roughest sand in the set. |
| flagstone | Yes | The cream slabs in four staggered rows and the golden sand in the joints hold at 32. The wear fractures and the chips are clearer at 64. This is deliberate: pale slabs with wind-drifted sand piled in the joints, lighter and more regular than the cracked clay. |
| oasis-grass | Partly | The warm green ground reads at 32; the pale sedge tufts and the sandy soil patches read as light flecks. The individual blades and the soil pebbles are clearer at 64. This is deliberate: warm green grass with sandy soil showing through and tall pale sedge, so it blends toward the sand tiles at the edge of an oasis. |
| oasis-water | Partly | The turquoise reads as water at 32; the sunlit ring ripples and the glints are faint at 32 and clear at 64. The ring clusters repeat every 256px, and the repeat is visible in a 3×3 tiling. This is deliberate: a bright, clear pool with soft rings so it stays quiet under sprites. |
| oasis-shore | Yes | The sandy bank with its grass patches and sedge fringe, the brown wet-sand lip, and the turquoise water hold at 32. This is deliberate: a golden bank over a transparent ground, a darker wet lip, and water that settles to the pool colour at the bottom edge. |
| mesa-top | Yes | The orange-red plates with their dark cracks and pale scoured edges hold at 32. The fine fissures and the grit are clearer at 64. This is deliberate: large terracotta plates with wind-scoured fissures, redder and with bigger plates than the cracked clay. |
| mesa-face | Yes | The horizontal red-ochre ledges with their pale sand lips hold at 32. The crevices, the carved scoops, and the fine strata lines are clearer at 64. This is deliberate: layered sandstone with a pale lip and a shadow scoop under every ledge. |
| mesa-corner | Partly | The rounded transparent corner and its pale rim hold at 64; at 32 the plate texture merges with the mesa-top tile. This is deliberate: an outer corner with a rounded top-left and the same plates as mesa-top on the other sides. |
| palm-cluster | Yes | The nine emerald fronds fanning from the trunk crown and the golden date clusters hold at 32. The leaflets are clearer at 64. This is deliberate: a top-down date palm with fronds fanned unevenly, standing on a transparent ground with a soft shadow disc beneath. |
| cactus-rocks | Yes | The red faceted boulders, the blue-green prickly-pear pads with pink blooms, and the ribbed barrel cactus with its orange crown hold at 32. The spines and the ribs are clearer at 64. This is deliberate: three boulders and a small stone holding a pad cluster and one barrel cactus, on a transparent ground. |
| plank-walkway | Yes | The pale vertical planks, the two driftwood bearers, and the brown straps at each joint hold at 32. The grain, the nails, and the sand on the plank ends are clearer at 64. This is deliberate: sun-bleached planks resting on two bearers over a transparent gap. |

## Tiling

The four tiles in the 3×3 preview show no joint line, and half-tile shifted views of every seamless tile show none either. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 0.95× the 90th-percentile interior joint. Because each tile is 256px, all repeat patterns are visible when tiled: the pebbles, the sand swells, the ring ripples, and the slab layout recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The shore bottom edge matches the oasis-water base colour but not its ring pattern, so a faint tonal step can show at the join.
