# Honest look — swamp and marsh tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| mud-ground | Yes | The dark peat with soft rippled ridges, the olive sheen puddles, and the damp pebbles hold at 32. The puddle highlights and the pebble glints are clearer at 64. This is deliberate: a wet brown ground with gentle boot-soft ripples, the calmest dark base in the set. |
| moss-turf | Partly | The olive and sage carpet reads at 32 as a speckled green with dark earth dots. The moss clumps and the pale grass blades are clearer at 64. This is deliberate: a lush bog carpet with small damp earth patches and pale marsh grass. |
| flagstone-sunken | Yes | The grey-green stepping stones, the dark mud between them, and the bright emerald moss on the seams hold at 32. The bevels and the mud creeping over the stone rims are clearer at 64. This is deliberate: nine stones half-swallowed by mud, with moss gathering along the seams. |
| bog-water | Yes | The teal-olive water with its ripple rings and pale silt patches holds at 32. The bubbles and the drifting ripple lines are clearer at 64. This is deliberate: murky water with slow concentric rings and submerged brown silt. |
| water-bank | Yes | The reed-gold tufts, the mossy mud bank, the dark wet rim, and the teal water hold at 32 over a transparent top. This is deliberate: reeds on a mossy bank, a glossy dark mud rim, and water that settles to the bog-water base colour at the bottom edge. |
| peat-mound-top | Partly | The dark brown surface with its green moss cushions and branching rootlets reads at 32 as a dark ground with green dots, close in value to the mud ground. The rootlet forks are clearer at 64. This is deliberate: a raised hummock with separate gnarled rootlets and moss cushions. |
| peat-bank-face | Yes | The horizontal peat and clay strata, the root lines, and the hanging moss curtains hold at 32. The dangling rootlets and the strata mottling are clearer at 64. This is deliberate: six strata bands with tangled roots along some boundaries and moss hanging below them. |
| peat-mound-corner | Partly | The rounded transparent corner with its green moss lip holds at 64; at 32 the surface texture merges with the peat-mound-top tile. This is deliberate: an outer corner with a rounded top-left and the same hummock surface on the other sides. |
| duckweed-pool | Yes | The bright lime flecks against dark teal water, with open dark lanes between the clusters, hold at 32. The leaf highlights are clearer at 64. This is deliberate: drifting duckweed clusters in four wavy lanes of open water. |
| lily-pads | Yes | The five notched emerald pads and the two cream-pink blooms hold at 32 on a slate ground. The leaf veins and the petal tips are clearer at 64. This is deliberate: an organic cluster of pads with blooms of two sizes on a transparent ground with faint ripple rings. |
| cypress-roots | Yes | The flared grey-brown stump, the green moss drape, and the ochre shelf mushrooms hold at 32 on a slate ground. The bark flutes and the moss highlights are clearer at 64. This is deliberate: a moss-draped stump with flaring knee roots and three small shelf mushrooms above a soft shadow disc. |
| plank-causeway | Yes | The weathered planks, the two timber runners, and the tan rope lashings hold at 32. The moss spots, the grain lines, and the knots are clearer at 64. This is deliberate: eight moss-spotted planks lashed to two sunken timber runners over a transparent gap. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 0.91× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the sheen puddles, the stone layout, the ripple rings, and the strata bands recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the peat-mound-top tile with maxdiff 0. The water-bank bottom edge carries the bog-water base colour while its ripple pattern differs, so a faint tonal step can show at the join.

