# Honest look — brass foundry tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| bronze-plating | Yes | The bronze panels in staggered running bond hold at 32. The rivet rows, the brushed grain, and the patina spots are clearer at 64. |
| cast-grating | Yes | The dark plate with rows of radiant orange slots holds at 32 as bright dashes on charcoal. The slot bevels and the small bolts are clearer at 64. |
| copper-strips | Yes | The copper strips in staggered running bond hold at 32. The polished highlight band and the brass rivets are clearer at 64. |
| casting-grit | Yes | The charcoal grit holds at 32 as dark ground with faint ridges. The bronze filings and the clinker lumps are clearer at 64. |
| molten-trough | Yes | The honey-gold metal with yellow ripples holds at 32. The slag flecks and the hot glints are clearer at 64. |
| trough-rim | Yes | The dark riveted rim above the honey-gold metal holds at 32 over a transparent top. The rivets and the warm light line under the rim are clearer at 64. |
| boiler-wall | Yes | The dark panels with copper and verdigris bands hold at 32 as two broad tiers. The rivet rows and the pipe clamps are clearer at 64. |
| gear-pit | Yes | The brass and copper cogs on the dark pan hold at 32. The five spokes, the teeth, and the oily sheen are clearer at 64. |
| plate-corner | Partly | The rounded transparent corner with its brass rim holds at 64; at 32 the plate texture merges with the bronze-plating tile while the rim stays visible. |
| ingot-pyramid | Yes | The gold stepped ingot pyramid holds at 32 on a slate ground as a bright block. The sloped ingot faces and the layer shadows are clearer at 64. |
| valve-dome | Yes | The copper dome with its brass handwheel holds at 32 on a slate ground. The five spokes, the flange bolts, and the pipe stubs are clearer at 64. |
| gantry-catwalk | Yes | The parallel tread bars between copper guardrails hold at 32 over a transparent gap. The stringer rivets and the brass rail studs are clearer at 64. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 0.65× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the bronze panels, the grating slots, the heat ripples, and the copper strips recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the bronze-plating tile with maxdiff 0. The trough-rim bottom edge sits within a few colour steps of the molten metal, so the two tiles join smoothly.

