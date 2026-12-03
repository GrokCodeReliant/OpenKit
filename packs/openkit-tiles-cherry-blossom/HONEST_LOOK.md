# Honest look — cherry blossom tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| petal-moss | Yes | The velvet-emerald moss with blush-pink five-petal blossoms holds at 32 as pink dots on green. The petal notches and the blade tufts are clearer at 64. |
| zen-gravel | Yes | The silver-cream gravel with flowing parallel grooves holds at 32 as soft horizontal ripples. The mica flecks and the groove highlights are clearer at 64. |
| stepping-stones | Yes | The charcoal-slate stones set in velvet moss hold at 32 as dark islands on green. The stone cleavage lines and the drifted petals are clearer at 64. |
| cedar-deck | Yes | The honey-cedar boards in staggered running bond hold at 32 as warm horizontal planks. The grain lines, the knots, and the nail heads are clearer at 64. |
| koi-pond | Yes | The deep jade-teal water with silver ripples and orange-and-white koi holds at 32. The koi fins, the floating blossoms, and the ripple highlights are clearer at 64. |
| pond-bank | Yes | The mossy bank with grey stones and blush petals above the jade water holds at 32 over a transparent top. The moss blades and the stone highlights are clearer at 64. |
| slate-terrace | Yes | The blue-grey slate flagstones with mossy grout hold at 32. The cleavage streaks and the grout moss clumps are clearer at 64. |
| garden-wall | Yes | The cream plaster courses with scalloped dark slate roof-tile bands hold at 32 as broad cream and charcoal stripes. The scallop edges and the plaster mottling are clearer at 64. |
| terrace-corner | Partly | The rounded transparent corner with its pale slate rim holds at 64; at 32 the flagstone texture merges with the slate-terrace tile while the rim stays visible. |
| blossom-tree | Yes | The layered blush, rose, and cream blossom masses hold at 32 on a slate ground as a pink canopy with a soft shadow. The tiny blossom clusters are clearer at 64. |
| azalea-bush | Yes | The clipped emerald shrub with magenta-pink blooms holds at 32 on a slate ground. The petal shading and the leaf textures are clearer at 64. |
| vermilion-bridge | Yes | The cedar planks between twin vermilion rails with brass caps hold at 32 over a transparent gap. The wood grain and the lacquer highlights are clearer at 64. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 1.04× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the petal drifts, the gravel grooves, the water ripples, and the slate flagstones recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the slate-terrace tile with maxdiff 0. The pond-bank bottom edge sits within a few colour steps of the koi-pond water, so the two tiles join smoothly.

