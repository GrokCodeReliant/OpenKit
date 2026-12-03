# Honest look — dungeon sewer tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| wet-cobble | Yes | The dark slate cobbles with bright sheen arcs over dark mortar hold at 32. The specular dots and the stone highlights are clearer at 64. This is deliberate: eight courses of rounded cobbles with glossy wet highlights and damp mortar joints. |
| mossy-brick | Yes | The grey-green brick courses with bright moss streaks hold at 32. The moss highlights and the short moss drips are clearer at 64. This is deliberate: ten brick courses with moss streaked along every horizontal joint. |
| damp-puddle | Yes | The dark flagstones with olive-teal puddles hold at 32. The glossy puddle highlights and the tiny droplets are clearer at 64. This is deliberate: four slab courses with fourteen irregular seepage puddles and small water droplets. |
| flagstone-drain | Yes | The heavy slabs with a dark recessed channel through the centre hold at 32. The channel rims and the green water line inside are clearer at 64. This is deliberate: three slab courses above and below one horizontal runoff channel with a wet green glint. |
| canal-water | Yes | The olive-emerald water with dark current lines and pale foam holds at 32. The surface reflections and the foam shadows are clearer at 64. This is deliberate: nine slow current ripples, six foam streak groups, and soft glossy reflections. |
| canal-curb | Yes | The bevel-edged slate lip with dark algae stains and the olive-emerald water below hold at 32 over a transparent top. The block joints and the slime tufts are clearer at 64. This is deliberate: a stone embankment lip with a lit top edge, five blocks, dark algae streaks, and water graded into the canal-water colour at the bottom edge. |
| vault-roof | Yes | The dark chiseled blocks with lit bevels hold at 32. The soot shadows and the chip marks are clearer at 64. This is deliberate: five courses of vault blocks with crisp bevels and soft soot shadows. |
| arch-wall-face | Yes | The grey ashlar courses around the dark riveted pipe band hold at 32. The rivets, the rust blooms, and the moss drips are clearer at 64. This is deliberate: seven courses of ashlar blocks around one horizontal iron pipe band with two rows of rivets and damp moss drips. |
| vault-corner | Partly | The rounded transparent corner with its pale lip holds at 64; at 32 the stone texture merges with the vault-roof tile. This is deliberate: an outer vault corner with a rounded top-left and the same stone as vault-roof on the other sides. |
| iron-grate | Yes | The round riveted iron frame with parallel vertical bars over the dark sump holds at 32 on a slate ground. The rivet highlights and the teal water glints are clearer at 64. This is deliberate: sixteen rivets round the frame and eleven parallel vertical bars over a dark sump. |
| fungus-cluster | Yes | The glowing teal and amber mushrooms on the damp mossy mound hold at 32 on a slate ground. The cap highlights, the spots, and the shelf fungi are clearer at 64. This is deliberate: seven cap mushrooms and stacked shelf fungi with soft glow halos above a mossy stone mound. |
| stone-walkway | Yes | The mossy grey slabs between two rusted-iron rails hold at 32 over a transparent gap. The rivets, the rust blooms, and the moss tufts are clearer at 64. This is deliberate: six parallel slabs between two riveted rust-brown rails with moss along the slab edges. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 0.66× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the cobble layout, the brick courses, the canal ripples, and the wall courses recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the vault-roof tile with maxdiff 0. The canal-curb bottom edge sits within a few colour steps of the canal-water, so the two tiles join smoothly.

