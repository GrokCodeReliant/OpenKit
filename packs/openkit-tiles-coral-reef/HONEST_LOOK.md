# Honest look — coral reef tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| rippled-sand | Yes | The cream sand ridges with bright aqua light ribbons hold at 32. The lit ridge crests and the fine sand grains are clearer at 64. |
| limestone-bed | Yes | The pale blue-grey rock with dark pits and pink and lavender crust patches holds at 32. The pit highlights and the crust speckles are clearer at 64. |
| seagrass-meadow | Yes | The emerald-teal blades on pale sand hold at 32. The blade highlights and the fine sand grains are clearer at 64. |
| shell-gravel | Yes | The cream rubble chunks with pink fragments over sandy ground hold at 32. The scallop ribs and the shell spirals are clearer at 64. |
| deep-trench | Yes | The sapphire-navy water with lighter current bands and bright motes holds at 32. The mote halos and the band shadows are clearer at 64. |
| trench-drop | Yes | The scalloped pale limestone ledge with pink coral and seagrass over the deep navy water holds at 32 over a transparent top. The coral highlights and the ledge pits are clearer at 64. |
| coral-shelf | Yes | The rose and ivory terraced slabs with lit bevels hold at 32. The small porous hollows and the bevel highlights are clearer at 64. |
| reef-wall | Yes | The pale blue-grey strata with orange and violet table coral shelves hold at 32. The coral growth rings and the strata grain are clearer at 64. |
| shelf-corner | Partly | The rounded transparent corner with its pale rose lip holds at 64; at 32 the slab texture merges with the coral-shelf tile. |
| brain-coral | Yes | The domed tangerine and golden colony with meandering ridges holds at 32 on a slate ground. The ridge highlights and the dome shading are clearer at 64. |
| anemone-cluster | Yes | The pink and lavender anemone rosettes on the grey reef rock hold at 32 on a slate ground. The wavy lobes, the pale tentacle tips, and the dark mouths are clearer at 64. |
| sunken-planks | Yes | The dark waterlogged boards between two dark oak rails hold at 32 over a transparent gap. The pale barnacle dots, the grain lines, and the slime stains are clearer at 64. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 0.72× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the sand ripples, the seagrass tufts, the plankton motes, and the reef strata recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the coral-shelf tile with maxdiff 0. The trench-drop bottom edge sits within a few colour steps of the deep-trench water, so the two tiles join smoothly.

