# Honest look — mushroom grotto tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| mycelium-floor | Yes | The pale cyan-cream mycelium threads over dark indigo-plum earth hold at 32 as glowing lines with Y-shaped forks. The thread highlights, the glow halos, and the tip nodules are clearer at 64. |
| spore-loam | Yes | The deep-violet velvet soil with mint and coral spore motes holds at 32. The soil nap strokes and the mote halos are clearer at 64. |
| damp-basalt | Yes | The plum-slate flagstones with dark joints and turquoise hollows hold at 32. The wet sheen highlights and the fine mineral speckles are clearer at 64. |
| lichen-mat | Yes | The teal-cyan and lavender lichen rosettes over dark earth hold at 32 as a dotted carpet. The ruffled lobes and the bright rosette centres are clearer at 64. |
| glow-pool | Yes | The luminous cyan-teal water with mint shimmer motes holds at 32. The ripple highlights and the soft glow pockets are clearer at 64. |
| pool-edge | Yes | The plum-violet fungal bank with tiny glowing teal shelf-caps above the luminous water holds at 32 over a transparent top. The cap highlights and the velvet moss are clearer at 64. |
| fungal-shelf | Yes | The overlapping cream and lavender bracket plates with growth rings hold at 32 as round scales. The concentric ring lines and the plate highlights are clearer at 64. |
| spore-wall | Yes | The dark-violet strata with glowing coral-magenta and cyan bracket shelves hold at 32. The gill ribs, the growth rings on each cap, and the strata lines are clearer at 64. |
| shelf-corner | Partly | The rounded transparent corner with its pale rim holds at 64; at 32 the plate texture merges with the fungal-shelf tile while the rim stays visible. |
| giant-toadstool | Yes | The magenta-coral spotted cap with its cream stipe holds at 32 on a slate ground. The gill ribs, the cap highlight, and the stipe rings are clearer at 64. |
| puffball-cluster | Yes | The three mint-cyan translucent puffballs with rising spore dots hold at 32 on a slate ground. The inner spore dust, the pores, and the glow halos are clearer at 64. |
| cap-bridge | Yes | The pale cream stem planks between two cyan-veined violet rails hold at 32 over a transparent gap. The stem fibres, the glow dots, and the rail growth ribs are clearer at 64. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 1.10× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the lichen rosettes, the basalt plates, the shelf plates, and the strata bands recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the fungal-shelf tile with maxdiff 0. The pool-edge bottom edge sits within a few colour steps of the glow-pool water, so the two tiles join smoothly.

