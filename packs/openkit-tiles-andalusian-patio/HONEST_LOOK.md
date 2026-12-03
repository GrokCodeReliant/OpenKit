# Honest look — andalusian patio tiles (256 export, checked at 32 and 64 on slate)

Checked the courtyard contact sheet at export size, a 32/64 scale strip, and the 3×3 courtyard repeat.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| kiln-quarries | Yes | The warm orange slabs with pale joints hold at 32. The fired flashes and the pits are clearer at 64. |
| empedrado-apron | Yes | The cream and ochre speckle holds at 32. The flowing bands of pebbles are clearer at 64. |
| barrel-eaves | Yes | The scalloped orange rows hold at 32. The sunlit highlight stripes and the rounded tails are clearer at 64. |
| honeystone-paseo | Yes | The pale gold blocks hold at 32. The bedding striations are clearer at 64. |
| limewash-revetment | Yes | The white plaster with brick patches holds at 32. The plaster lips and the ochre wash are clearer at 64. |
| acequia-margin | Yes | The orange quarries above a cobalt curb hold at 32 over a clear top. The rosemary sprigs and the glaze highlights are clearer at 64. |
| escalinata-landings | Yes | The gold steps between orange landings hold at 32 as two tiers. The riser shading is clearer at 64. |
| cobalt-acequia | Yes | The bright turquoise holds at 32. The glazed floor and the ripples are clearer at 64. |
| kiln-corner | Partly | The rounded clear corner with its rose border holds at 64; at 32 the quarry pattern merges with the kiln-quarries tile while the border stays visible. |
| alberca-octagon | Yes | The turquoise octagon inside a rose rim holds at 32 on slate. The glaze bands and the ripple rings are clearer at 64. |
| alcorque-surround | Yes | The white ring around dark loam holds at 32 on slate. The olive sprays and the trunk are clearer at 64. |
| honeystone-archway | Yes | The gold deck over turquoise holds at 32. The parapet copings and the piers are clearer at 64. |

## Courtyard repeat

The quarries, pebbles, barrels, and glazed acequia in the 3×3 preview continue through every joint, and half-tile shifted views of each repeating tile match too. The seam check compares each repeat joint with the joints inside the same tile: the strongest repeat joint measures 0.86× the 90th-percentile interior joint. At 256px the quarry layout, the pebble bands, the barrel rows, and the glints recur once per cell; mixing courtyard tiles on a map breaks up the rhythm.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The kiln corner's right and bottom edges equal the kiln-quarries tile with maxdiff 0. The acequia-margin bottom row sits within a few colour steps of the cobalt acequia water, so the two rows meet smoothly.

