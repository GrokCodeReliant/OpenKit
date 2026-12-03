# Honest look — glacier icecave tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| sapphire-floe | Yes | The deep sapphire ice with pale cyan veins holds at 32. The sheen spots and the tiny trapped bubbles are clearer at 64. |
| wind-firn | Yes | The white-blue firn with rows of soft ridges holds at 32 as pale striped crust. The ridge shadows and the sparkle grains are clearer at 64. |
| rime-masonry | Yes | The blue-grey blocks with pale rime mortar hold at 32. The frost along each upper edge and the bevelled rims are clearer at 64. |
| crevasse-plates | Yes | The pale-cyan plates with cobalt fissures hold at 32 as bright cells on deep blue. The inner plate shading and the bevels are clearer at 64. |
| meltwater | Yes | The dark-teal water with pale ripples and slush clumps holds at 32. The frost flecks and the ripple highlights are clearer at 64. |
| melt-lip | Yes | The jagged cyan-white ice lip above the teal water holds at 32 over a transparent top. The facet faces and the sparkle dots are clearer at 64. |
| icicle-wall | Yes | The tiered blue ice bands with pale ledges hold at 32 as two broad terraces. The icicle flutes and the band highlights are clearer at 64. |
| rime-setts | Yes | The pale silver-blue setts in staggered running bond hold at 32. The facet sheen and the frost speckle are clearer at 64. |
| sett-corner | Partly | The rounded transparent corner with its pale ice rim holds at 64; at 32 the sett texture merges with the rime-setts tile while the rim stays visible. |
| serac-shards | Yes | The faceted cyan-blue shards hold at 32 on a slate ground as a bright cluster. The facet edges and the apex glints are clearer at 64. |
| frost-drift | Yes | The white mound with its pale blue rim holds at 32 on a slate ground. The wind crescents and the small ice shards are clearer at 64. |
| frozen-span | Yes | The translucent blue treads between two frosted curbs hold at 32 over a transparent gap. The tread highlights and the frost dots are clearer at 64. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 0.88× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the fracture veins, the firn ridges, the water ripples, and the cut-ice setts recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the rime-setts tile with maxdiff 0. The melt-lip bottom edge sits within a few colour steps of the meltwater water, so the two tiles join smoothly.

