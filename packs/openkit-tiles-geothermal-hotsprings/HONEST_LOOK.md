# Honest look — geothermal hotsprings tiles (256 export, looked over at 32 and 64 against slate)

Looked over the labeled basin sheet at 256px, a reduced 32/64px strip, and the 3×3 basin tiling.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| ivory-geyserite | Yes | Pale ivory is clear at 32. Pits, ridges, and buff streaks come through at 64. |
| ochre-runoff | Yes | Striped orange bands are clear at 32. The scallop rows and their pale lips come through at 64. |
| rhyolite-cobbles | Yes | Dark dots on taupe are clear at 32. Stone highlights and fine gravel come through at 64. |
| cedarwood-treadway | Yes | Warm brown boards are clear at 32. Grain and nail heads come through at 64. |
| scallop-bulkhead | Yes | Cream blocks with rust lips are clear at 32. Amber bands and scallops come through at 64. |
| mineral-brim | Yes | The cream rim, orange band, and aqua water are clear at 32 beneath the empty upper area. Pitting and ripples come through at 64. |
| opal-cascades | Yes | Cream shelves with blue pools are clear at 32 as two stacked levels. Drip streaks come through at 64. |
| milky-springs | Yes | Milky aqua is clear at 32. Ripple rings and steam wisps come through at 64. |
| geyserite-corner | Partly | At 64 the rounded open notch and its amber rim are distinct; at 32 the crust merges into the ivory-geyserite tile while the rim stays visible. |
| mudpot-caldera | Yes | A clay-brown pot inside a pale ring is clear at 32 on slate. Plate gaps, mud rings, and bubbles come through at 64. |
| sulfur-fumarole | Yes | A yellow collar on a dark mound is clear at 32 on slate. Stones and steam puffs come through at 64. |
| steam-plankway | Yes | A brown board strip over aqua is clear at 32. Stringer beams and steam come through at 64. |

## Basin tiling

In the 3×3 preview the crust pits, runoff scallops, cedar boards, and spring rings carry on smoothly over each tile join, and half-tile shifted copies of every tiling tile agree too. Each tiling joint is scored against that tile's own interior joints; the highest joint scores 1.05 times the interior 90th percentile. The pit scatter, scallop rows, board pattern, and ripple sets repeat once per 256px cell, and alternating basin tiles around a map softens that repeat.

## Additional notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed in full (rerender maxdiff 0). The geyserite corner's right and bottom edges are identical to ivory-geyserite (maxdiff 0). The mineral brim's bottom row sits close to the milky-springs colour, so the brim settles evenly into the spring water.

