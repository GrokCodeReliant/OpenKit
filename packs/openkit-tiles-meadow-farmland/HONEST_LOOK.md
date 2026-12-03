# Honest look — meadow farmland tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| clover-meadow | Yes | The bright green pasture with darker three-leaf clover patches holds at 32. The pale grass blades and the leaf highlights are clearer at 64. This is deliberate: about twenty clover patches of five to eight plants, each with three round leaves, among soft grass tufts. |
| plowed-earth | Yes | The chocolate ridges with dark furrow shading hold at 32 as neat horizontal stripes. The lit ridge crests and the small soil clods are clearer at 64. This is deliberate: eight parallel ridges with damp furrows and scattered clods. |
| wheat-field | Yes | The golden heads over amber ground hold at 32 as a dense warm stipple. The kernel marks and the fine awns are clearer at 64. This is deliberate: eleven horizontal rows of plump grain heads on leaning stalks with fine awns. |
| pasture-path | Yes | The buff-ochre lane with two soft wheel tracks holds at 32. The pale stones and the small grass tufts along the verges are clearer at 64. This is deliberate: two gently curving wheel tracks with lit rims, fine dust lines, and two grass verges. |
| irrigation-brook | Yes | The sky-blue water with pale ripple lines holds at 32. The sandy pebbles under the surface and the white glints are clearer at 64. This is deliberate: nine gentle ripples, soft sandy pebbles beneath, and short sunlit glints. |
| brook-bank | Yes | The clover-green bank, the dark soil lip, and the sky-blue water below hold at 32 over a transparent top. The tiny reeds with brown seed heads and the clover leaves are clearer at 64. This is deliberate: a grassy bank with clover patches, grass tufts, and seven slender reeds, graded into the irrigation-brook blue at the bottom edge. |
| hay-loft-top | Yes | The golden overlapping reed bundles with dark shadow lines hold at 32 as warm horizontal bands. The individual straw strands and the ragged lower edges are clearer at 64. This is deliberate: eight rows of reed bundles with parallel straw strands and soft shadows under each row. |
| stone-fence-face | Yes | The warm grey-tan fieldstones over dark joints hold at 32. The green lichen specks and the stone highlights are clearer at 64. This is deliberate: six courses of rounded drystone blocks with staggered joints and tiny green lichen. |
| hay-loft-corner | Partly | The rounded transparent corner with its golden lip holds at 64; at 32 the thatch texture merges with the hay-loft-top tile. This is deliberate: an outer roof corner with a rounded top-left and the same thatch as hay-loft-top on the other sides. |
| wildflower-tuft | Yes | The crimson poppies, the golden buttercups, and the green leaves hold at 32 on a slate ground. The five poppy petals and the six buttercup petals are clearer at 64. This is deliberate: ten blooms on fanned stems above a leaf rosette and a soft shadow disc. |
| hay-bale-ring | Yes | The round golden bale with two parallel hemp twine bands holds at 32 on a slate ground. The coiled straw spiral and the loose straw wisps are clearer at 64. This is deliberate: a coiled bale, two vertical twine bands, and wisps of loose straw at the base. |
| plank-footbridge | Yes | The pale pine planks between two bark-brown rail logs hold at 32 over a transparent gap. The wood grain and the pine knots are clearer at 64. This is deliberate: eight parallel weathered planks between two side rail logs with bark lines and knots. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 0.96× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the clover patches, the wheat rows, the brook ripples, and the wall stones recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the hay-loft-top tile with maxdiff 0. The brook-bank bottom edge sits within a few colour steps of the irrigation-brook water, so the two tiles join smoothly.

