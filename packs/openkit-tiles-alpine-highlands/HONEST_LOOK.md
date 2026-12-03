# Honest look — alpine highlands tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| heather-moss | Yes | The mauve heather mounds on olive moss hold at 32. The individual bell flowers and the mound highlights are clearer at 64. This is deliberate: thirty-six low heather clumps in four mauve tones on soft olive moss with fine grass tufts. |
| granite-scree | Yes | The pale blue-grey shards on the dark ground hold at 32 as a bright angular speckle. The lit facets and the fine gravel are clearer at 64. This is deliberate: about ninety faceted granite shards in three size groups with fine gravel between them. |
| meadow-grass | Yes | The sage turf with pale-blue and white flower dots holds at 32. The five- and six-petal shapes and the golden centres are clearer at 64. This is deliberate: about fifty small wildflowers, five-petal pale blue and six-petal white, among grass tufts. |
| lichen-boulders | Yes | The rounded grey boulders on green turf hold at 32. The mint and ochre lichen blotches and the stone highlights are clearer at 64. This is deliberate: thirteen rounded granite boulders with lichen blotches and turf tufts in the gaps. |
| tarn-water | Yes | The turquoise water with pale ripple lines holds at 32. The soft sky glints and the tiny sparkles are clearer at 64. This is deliberate: nine gentle ripples and twelve soft sky-glint highlights. |
| tarn-shore | Yes | The mossy bank, the grey pebble row, and the turquoise water below hold at 32 over a transparent top. The pebble highlights and the clover-green moss patches are clearer at 64. This is deliberate: a grassy bank with moss patches, thirty-four rounded shore pebbles, and water graded into the tarn-water turquoise at the bottom edge. |
| cliff-top | Yes | The blue-grey granite slabs with lit bevels hold at 32. The lichen patches and the chiseled edges are clearer at 64. This is deliberate: five courses of plateau slabs with crisp bevels and small mint and ochre lichen patches. |
| cliff-face | Yes | The layered grey strata with pale ledge lips hold at 32. The grass tufts on the ledges and the short fractures are clearer at 64. This is deliberate: seven granite strata with lit horizontal ledges, grain lines, short fractures held inside each stratum, and grass tufts on the ledges. |
| cliff-corner | Partly | The rounded transparent corner with its pale lip holds at 64; at 32 the granite texture merges with the cliff-top tile. This is deliberate: an outer plateau corner with a rounded top-left and the same granite as cliff-top on the other sides. |
| pine-sapling | Yes | The round tiered spruce canopy holds at 32 on a slate ground. The needle strokes and the bright centre bud are clearer at 64. This is deliberate: four scalloped round needle tiers from dark outer green to bright inner green over a soft contact shadow. |
| cairn-stack | Yes | The stack of five flat grey stones with moss holds at 32 on a slate ground. The stone highlights and the moss patches are clearer at 64. This is deliberate: five smooth flat stones narrowing upward with a little moss and a soft contact shadow. |
| trail-steps | Yes | The pale pine boards between two mossy stone curbs hold at 32 over a transparent gap. The wood grain, the nail dots, and the moss tufts are clearer at 64. This is deliberate: eight parallel timber step boards between two low curbs with moss along their outer edges. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 0.89× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the heather clumps, the scree shards, the tarn ripples, and the cliff strata recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the cliff-top tile with maxdiff 0. The tarn-shore bottom edge sits within a few colour steps of the tarn-water, so the two tiles join smoothly.

