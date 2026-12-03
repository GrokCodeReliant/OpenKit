# Honest look — volcanic obsidian tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| basalt-floor | Yes | The charcoal plates with dark joints and cool bevelled edges hold at 32. The cooling fractures and the ash grit are clearer at 64. This is deliberate: polygonal basalt plates with warm-grey ash dust, the calmest dark ground in the set. |
| ash-ground | Partly | The charcoal plain with pale pebble flecks reads at 32 as a soft grey. The ripple lines and the tiny pumice pebbles are clearer at 64. This is deliberate: a quiet cinder plain with wind-swept ripple lines, a gentle base for the busier tiles. |
| obsidian-flagstone | Yes | The violet-black slabs in four staggered rows, their pale edge highlights, and the grey ash joints hold at 32. The diagonal sheen strips and the fine fractures are clearer at 64. This is deliberate: glossy slabs with cool specular edges, the brightest-edged paving in the set. |
| lava-flow | Yes | The bright yellow-orange channels, the crimson crust, and the dark slag islands hold at 32 as the brightest tile in the set. The slag cracks and the hot bubbles are clearer at 64. This is deliberate: glowing channels running left to right with dark islands drifting between them. |
| lava-bank | Yes | The grey basalt bank with its ragged top edge, the dark ember crust with its yellow edge, and the orange lava hold at 32. This is deliberate: cooled basalt over a transparent ground, a glowing crust line, and lava that settles to the flow base colour at the bottom edge. |
| basalt-wall-top | Partly | The hexagonal plates with warm soot-brown seams read as a dark honeycomb at 32, close in value to the basalt floor. The facets and the orange seam glints are clearer at 64. This is deliberate: regular columnar basalt tops, darker and more orderly than the floor plates. |
| basalt-wall-face | Yes | The seven vertical columns with lit left edges and dark right edges hold at 32. The ledge lips, the ember glow beneath each ledge, and the dark flute seams are clearer at 64. This is deliberate: fluted columns with staggered ledges, each ledge glowing orange on its underside. |
| basalt-wall-corner | Partly | The rounded transparent corner with its pale lip and ember line holds at 64; at 32 the plate texture merges with the wall-top tile. This is deliberate: an outer corner with a rounded top-left and the same hexagonal plates as wall-top on the other sides. |
| cracked-ember | Yes | The dark crust plates and the glowing orange-amber fissures hold at 32. The white-yellow fissure cores and the heat haze are clearer at 64. This is deliberate: separate glowing fissure segments that meet in Y-shaped joints between dark plates. |
| magma-vent | Yes | The glowing orange core, the ring of dark craggy stones, and the pale grey ash puffs hold at 32. The crust flakes and the stone highlights are clearer at 64. This is deliberate: a top-down fumarole with an eleven-stone rim and a puff cluster drifting up and to the left. |
| obsidian-spire | Yes | The tall central shard, the angled side shards, and the lilac edge highlights hold at 32 on a slate ground. The facet gloss strips are clearer at 64. This is deliberate: seven black-violet shards fanned at uneven angles from dark basalt rubble, standing on a transparent ground with a soft shadow disc. |
| cinder-bridge | Yes | The grey iron plank plates, the two stone bearers, and the dark iron straps hold at 32. The rivets, the rust spots, and the ember glints are clearer at 64. This is deliberate: weathered iron planks with four rivets each, resting on two stone bearers over a transparent gap. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 1.05× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the slag islands, the plate layout, the slab rows, and the pebble scatter recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the wall-top tile with maxdiff 0. The lava-bank bottom edge carries the lava-flow base colour while its channel pattern differs, so a faint tonal step can show at the join.
