# Honest look — tropical jungle tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| ferny-floor | Yes | The layered emerald fern fronds over dark humus hold at 32. The leaflet outlines and the humus crumbs are clearer at 64. |
| wet-mud | Yes | The dark terracotta-umber mud with glossy teal-grey puddles holds at 32. The puddle sheen, the ripple rings, and the tiny leaf bits are clearer at 64. |
| moss-pavers | Yes | The pale grey-green pavers with deep emerald moss in the mortar hold at 32. The bevelled paver rims and the moss clump highlights are clearer at 64. |
| fallen-fronds | Yes | The broad curved palm leaves and magenta petals on dark earth hold at 32. The leaf veins and the petal highlights are clearer at 64. |
| lagoon-water | Yes | The teal-emerald water with pale lotus leaves holds at 32. The ripple highlights, the leaf veins, and the small glints are clearer at 64. |
| lagoon-bank | Yes | The mossy earth bank with emerald fern tips and wet stones above the teal water holds at 32 over a transparent top. The fern leaflets, the moss clumps, and the stone highlights are clearer at 64. |
| temple-stone | Yes | The pale warm-grey limestone blocks with lichen and moss speckles hold at 32. The carved bevels and the individual lichen patches are clearer at 64. |
| vine-wall | Yes | The mossy stepped rock with hanging emerald vines and pale blossoms holds at 32 as soft green lines over grey-green stone. The leaf shapes, the blossoms, and the step highlights are clearer at 64. |
| temple-corner | Partly | The rounded transparent corner with its pale rim and moss holds at 64; at 32 the block texture merges with the temple-stone tile while the rim stays visible. |
| hibiscus-bush | Yes | The dark glossy shrub with magenta five-petal blooms holds at 32 on a slate ground. The golden stamens and the leaf highlights are clearer at 64. |
| giant-monstera | Yes | The five split-leaf emerald rosette holds at 32 on a slate ground. The leaf slits, the veins, and the midrib highlights are clearer at 64. |
| log-bridge | Yes | The mossy mahogany round logs between two green-vine rails hold at 32 over a transparent gap. The log end rings, the bark furrows, and the woven vine bands are clearer at 64. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 0.89× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the fern fronds, the mud puddles, the pavers, and the vine columns recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the temple-stone tile with maxdiff 0. The lagoon-bank bottom edge sits within a few colour steps of the lagoon-water water, so the two tiles join smoothly.

