# Honest look — coastal beach tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| dry-sand | Yes | The warm cream sand with pale ripple ridges holds at 32 as a soft striped surface. The shell grit flecks and the ridge shadows are clearer at 64. This is deliberate: eleven wind-blown ridges with lit crests and soft shadows, and fine pale shell grit. |
| wet-sand | Yes | The tawny sand with glossy sheen bands holds at 32. The white sheen cores and the tiny polished stones are clearer at 64. This is deliberate: smooth damp sand with seven water-sheen bands and scattered small stones. |
| pebble-shingle | Yes | The grey, cream, and rose-tan rounded pebbles over dark gaps hold at 32 as a multicoloured speckle. The pebble highlights are clearer at 64. This is deliberate: a dense shingle bed of about two hundred smooth pebbles in ten tones. |
| dune-grass | Yes | The sage-green tufts on pale sand hold at 32. The individual curved blades and the faint sand ripples are clearer at 64. This is deliberate: thirteen marram tufts with blades that lean in one wind direction, on cream sand with soft ripples. |
| shallow-surf | Yes | The bright turquoise water with white foam lines and sandy glow patches holds at 32. The lace bubbles along the foam are clearer at 64. This is deliberate: six foam ripples with lacy bubbles above soft sandy glow. |
| deep-ocean | Yes | The cerulean water with lighter swell lines and white glints holds at 32. The swell shadows and the small sparkles are clearer at 64. This is deliberate: seven rolling swell lines with short crisp sunlit glints. |
| sea-cliff-top | Partly | The pale limestone slabs with dark joints read at 32 as cream paving, close in tone to the dune sand. The wind-worn pockets and the thyme tufts are clearer at 64. This is deliberate: nine weathered caprock slabs with fine pockets and sparse green thyme with lilac blooms. |
| sea-cliff-face | Yes | The buff and ochre strata bands with lit ledge lips hold at 32. The shadows under the ledges and the eroded crevices are clearer at 64. This is deliberate: seven sedimentary layers with horizontal ledges and short crevices held inside each band. |
| sea-cliff-corner | Partly | The rounded transparent corner with its sage-green lip holds at 64; at 32 the limestone texture merges with the sea-cliff-top tile. This is deliberate: an outer bluff corner with a rounded top-left and the same limestone as sea-cliff-top on the other sides. |
| shell-cluster | Yes | The pink ribbed scallop, the cream spiral conch, and the five-armed coral starfish hold at 32 on a slate ground. The scallop ribs, the conch ridges, and the starfish beads are clearer at 64. This is deliberate: three shells of different silhouettes over a soft shadow disc. |
| tide-pool | Yes | The ring of grey rocks, the turquoise pool, and the two purple six-petal anemones hold at 32 on a slate ground. The wet pebble highlights and the pool ripple rings are clearer at 64. This is deliberate: fifteen ring rocks around clear water with two anemones and five smooth pebbles. |
| boardwalk-pier | Yes | The silver-tan planks, the two edge stringers, and the iron nail dots hold at 32 over a transparent gap. The grain lines and the nail highlights are clearer at 64. This is deliberate: eight parallel weathered planks between two sturdy stringers with four iron nails on each plank. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 0.97× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the pebble layout, the cliff strata, the dune tufts, and the foam lines recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the sea-cliff-top tile with maxdiff 0. The shallow-surf and deep-ocean tiles differ in value, so a hard tonal step shows where they meet.

