# Honest look — bamboo grove tiles (256 export, viewed at 32 and 64 on slate)

Viewed the contact sheet at export size, a 32/64 scale strip, and the 3×3 seam preview.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| moss-floor | Yes | The bright chartreuse mounds on deep jade moss hold at 32. The soft mound highlights and the fine moss fuzz are clearer at 64. This is deliberate: seventy rounded moss mounds in layered greens with a fine velvety nap. |
| raked-gravel | Yes | The ivory combed ridges hold at 32 as smooth horizontal stripes. The lit crests, the groove shadows, and the fine stone speckles are clearer at 64. This is deliberate: sixteen parallel gravel ridges that follow one gentle curve, with fine stone speckles. |
| fallen-leaves | Yes | The pale-ochre and olive leaves on dark mossy earth hold at 32 as light flecks. The leaf veins and the tiny grass tufts are clearer at 64. This is deliberate: about ninety slender pointed bamboo leaves that drift in one direction and lie side by side. |
| stepping-stones | Yes | The dark slate stones on bright moss hold at 32. The stone highlights and the small moss tufts around each stone are clearer at 64. This is deliberate: nine smooth rounded stepping stones with moss halos on a velvety moss bed. |
| koi-pond | Yes | The deep indigo-teal water with pale ripple lines and vermilion koi streaks holds at 32. The lily-pad reflections and the koi tail fins are clearer at 64. This is deliberate: nine gentle ripples, five curving koi streaks beneath the surface, and seven soft lily-pad reflections. |
| pond-edge | Yes | The emerald moss border, the mossy river boulders, and the indigo-teal water below hold at 32 over a transparent top. The boulder highlights and the moss tufts are clearer at 64. This is deliberate: a moss bank with eleven rounded boulders and water graded into the koi-pond colour at the bottom edge. |
| shingle-roof | Yes | The scalloped blue-slate tile courses with pale ridge highlights hold at 32. The curved tile ribs and the scallop shadows are clearer at 64. This is deliberate: eight overlapping courses of curved roof tiles with a lit rim on each scallop. |
| garden-wall | Yes | The cream plaster bands, the dark cedar timber, and the grey cobble base hold at 32. The plaster mottling, the hairline cracks, and the cobble highlights are clearer at 64. This is deliberate: a cedar coping, a tall plaster band, a cedar rail, a second plaster band, and a base course of fitted river cobbles. |
| roof-corner | Partly | The rounded transparent corner with its pale lip holds at 64; at 32 the tile texture merges with the shingle-roof tile. This is deliberate: an outer pavilion corner with a rounded top-left and the same roof tiles as shingle-roof on the other sides. |
| stalk-clump | Yes | The jade stalk rings with their hollow centres and the surrounding leaf sprays hold at 32 on a slate ground. The ring highlights and the leaf veins are clearer at 64. This is deliberate: seven hollow stalk tops in a cluster surrounded by six radial sprays of five pointed leaves. |
| stone-lantern | Yes | The pale granite lantern with its glowing amber window slit holds at 32 on a slate ground. The roof ridges, the moss on the base, and the finial highlight are clearer at 64. This is deliberate: a hexagonal roof and firebox on a post and slab base with a warm window glow. |
| footbridge | Yes | The golden-green bamboo poles between two bamboo rails hold at 32 over a transparent gap. The pole highlights, the node bands, and the fine grain are clearer at 64. This is deliberate: eight parallel vertical poles between two horizontal bamboo side rails. |

## Tiling

The four tiles in the 3×3 preview show continuous detail across every joint, and half-tile shifted views of every seamless tile show continuous detail too. The seam check compares the wrap joint with the joints inside each tile: the strongest joint in the set measures 0.99× the 90th-percentile interior joint. Each tile is 256px, so repeat patterns are visible when tiled: the moss mounds, the gravel ridges, the pond ripples, and the roof scallops recur every 256px. Mixing tiles in a map hides most of it.

## Other notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates passed (rerender maxdiff 0). The corner tile's right and bottom edges match the shingle-roof tile with maxdiff 0. The pond-edge bottom edge sits within a few colour steps of the koi-pond water, so the two tiles join smoothly.

