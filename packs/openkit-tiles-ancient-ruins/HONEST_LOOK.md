# Honest look — ancient ruins tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| mossy-flagstone | Yes | The pale-grey flagstones in deep green moss joints hold at 32. The moss tufts over the stone edges and the bevel highlights are clearer at 64. This is deliberate: five courses of rounded flagstones with staggered joints and emerald moss along every joint. |
| cracked-marble | Yes | The ivory and dove-grey slabs with fine fissures hold at 32 as large pale panels. The hairline fissures and the soft veins are clearer at 64. This is deliberate: three courses of large marble slabs, each with two short fissures that stay apart, and soft veining. |
| overgrown-turf | Yes | The deep emerald grass with ivy lines holds at 32. The ivy leaves and the pale stone chips are clearer at 64. This is deliberate: about one hundred and fifty grass tufts, four trailing ivy vines that run side by side, and small sunken stone chips. |
| gravel-rubble | Yes | The pale chiseled chunks on grey dust hold at 32 as a bright speckle. The lit facets on each chunk are clearer at 64. This is deliberate: about eighty faceted marble chunks, fine crushed gravel, and dust. |
| reflecting-pool | Yes | The jade-teal water with pale ripple lines holds at 32. The mosaic glints under the surface and the floating ivy leaves are clearer at 64. This is deliberate: nine gentle ripples, soft sunken mosaic squares, and a few ivy leaves afloat. |
| pool-curb | Yes | The pale limestone coping with moss, the carved face, and the jade-teal water below hold at 32 over a transparent top. The block joints and the moss drips are clearer at 64. This is deliberate: a limestone basin curb with a lit top surface, five carved blocks, moss along the top edge, and water graded into the reflecting-pool teal at the bottom edge. |
| terrace-top | Yes | The pale limestone blocks with ochre lichen dots hold at 32. The chiseled bevels and the lichen clusters are clearer at 64. This is deliberate: five courses of blocks with lit and shaded bevels and pale ochre lichen patches. |
| carved-wall-face | Yes | The warm ashlar courses and the fluted band hold at 32. The scalloped flutes and the ivy leaves are clearer at 64. This is deliberate: seven courses of ashlar blocks around one carved scalloped molding band, with small ivy patches on the stone. |
| terrace-corner | Partly | The rounded transparent corner with its pale lip holds at 64; at 32 the limestone texture merges with the terrace-top tile. This is deliberate: an outer terrace corner with a rounded top-left and the same limestone as terrace-top on the other sides. |
| broken-pillar | Yes | The ivory fluted drum with its broken edge and the surrounding mossy chips hold at 32 on a slate ground. The fluted rim, the centre dowel, and the ivy leaves are clearer at 64. This is deliberate: a fluted column drum with a fractured side, moss, rubble chips, and one curving ivy vine. |
| ivy-urn | Yes | The carved amphora with two handles, the cascading ivy, and the pale blossom hold at 32 on a slate ground. The carved bands, the meander squares, and the six petals are clearer at 64. This is deliberate: a stone amphora with parallel carved bands, trailing ivy vines, and one six-petal blossom. |
| stone-causeway | Yes | The pale marble slabs between two mossy parapet curbs hold at 32 over a transparent gap. The slab veins and the moss tufts are clearer at 64. This is deliberate: six parallel marble slabs between two low carved curbs with moss along their outer edges. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 1.07× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the flagstone layout, the marble slabs, the pool ripples, and the wall courses recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the terrace-top tile with maxdiff 0. The pool-curb bottom edge sits within a few colour steps of the reflecting-pool water, so the two tiles join smoothly.

