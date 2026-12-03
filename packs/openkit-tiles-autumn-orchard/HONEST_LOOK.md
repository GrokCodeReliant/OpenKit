# Honest look — autumn orchard tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| fallen-leaves | Yes | The overlapping burnt-orange, crimson, and golden leaves over dark loam hold at 32 as warm confetti. The maple points, the oak lobes, and the leaf veins are clearer at 64. This is deliberate: about three hundred leaves of three shapes in eight autumn colours, with dark loam showing between them. |
| amber-grass | Partly | The golden-olive turf reads at 32 as a soft warm tone with pale streaks. The tufted blades and the amber leaf flecks are clearer at 64. This is deliberate: a calm meadow base with gentle tufts, the quietest tile in the set. |
| soil-furrow | Yes | The dark brown furrows with lighter ridges hold at 32 as horizontal bands. The clods and the tiny pale pebbles are clearer at 64. This is deliberate: eight gently wavy furrows with dark troughs, lit ridge lines, and scattered clods. |
| gravel-path | Yes | The buff and grey rounded pebbles with the red leaves hold at 32 as a speckled path. The pebble highlights and the maple outlines are clearer at 64. This is deliberate: densely packed rounded pebbles over dark grit with a few fallen red leaves. |
| creek-water | Yes | The slate-blue water with pale ripples, white glints, and three small golden leaves holds at 32. The ripple shadows and the leaf rings are clearer at 64. This is deliberate: clear cool water with horizontal ripples, sunlit glint streaks, and tiny floating leaves. |
| creek-bank | Yes | The golden grass tufts, the leafy bank, the dark soil lip, and the slate-blue water hold at 32 under a transparent top. This is deliberate: a leafy grassy bank overhanging the stream, with water that settles to the creek-water base colour at the bottom edge. |
| stone-wall-top | Yes | The warm russet-grey fieldstone slabs with dark joints and amber moss tufts hold at 32. The lit rims and the russet lichen patches are clearer at 64. This is deliberate: twelve polygonal capstones with golden moss tucked into the joints. |
| stone-wall-face | Yes | The stacked fieldstone courses with dark gaps and tucked golden leaves hold at 32. The stone highlights and the leaf outlines are clearer at 64. This is deliberate: six courses of rounded stones in warm weathered tones with leaves caught in the joints. |
| stone-wall-corner | Partly | The rounded transparent corner with its golden moss lip holds at 64; at 32 the stone texture merges with the stone-wall-top tile. This is deliberate: an outer terrace corner with a rounded top-left and the same capstones as stone-wall-top on the other sides. |
| pumpkin-patch | Yes | The three ribbed orange pumpkins, the green vines, and the broad autumn leaves hold at 32 on a slate ground. The rib grooves, the curling stems, and the leaf veins are clearer at 64. This is deliberate: three plump pumpkins in two sizes of orange with separate curling vines and lobed leaves around them. |
| apple-stump | Yes | The cut stump with its ringed top, the crimson and gold apples, and the russet leaves hold at 32 on a slate ground. The growth rings and the bark flutes are clearer at 64. This is deliberate: a weathered stump with seven fallen apples and six curled leaves above a soft shadow disc. |
| wood-bridge | Yes | The warm oak planks, the two timber side rails with square posts, and the blown leaf hold at 32 over a transparent gap. The split-grain lines and the plank ends are clearer at 64. This is deliberate: eight parallel split-oak planks between two warm rails, with four posts on each rail. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 0.95× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the leaf layout, the stone layout, the pebble scatter, and the water glints recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the stone-wall-top tile with maxdiff 0. The creek-bank bottom edge carries the creek-water base colour while its ripple pattern differs, so a faint tonal step can show at the join.

