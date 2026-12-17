# Open Kit — Geothermal Hotsprings Tileset

A sunlit geothermal basin of mineral terraces and hot springs, drawn as twelve overhead map tiles: ivory geyserite crust and its rounded amber-rimmed corner, a scalloped ochre runoff apron, rhyolite cobbles, a cedarwood treadway, a scalloped travertine bulkhead, a mineral brim at the water's edge, opal rimstone cascades, milky spring water, a bubbling mud pot, a sulfur fumarole, and a cedar steam plankway. The artwork is original CC0 procedural geometry in flat fills; inside `tiles/`, each PNG comes with its editable SVG source. Palette notes: chalky cream and warm ivory travertine, milky turquoise-aqua water, ochre-amber and rust-orange mineral bands, pale sulfur yellow, dark rhyolite, and warm cedar.

## Contents

| Tile | Function |
|------|----------|
| `tile-thermal-ivory-geyserite` | Seamless pale ivory and chalky cream travertine geyserite crust, finely pitted, with low sinter ridges and warm buff mineral streaks |
| `tile-thermal-ochre-runoff` | Seamless overflow apron of scalloped mineral crust banded in ochre, amber, and rust-orange, each scallop row catching a pale sunlit lip |
| `tile-thermal-rhyolite-cobbles` | Seamless dry pale-taupe volcanic gravel scattered with smooth weathered rhyolite stones in warm charcoal and taupe |
| `tile-thermal-cedarwood-treadway` | Seamless warm weathered cedar trail boards of mixed lengths laid brick-fashion in offset rows, each showing grain streaks and nail dots |
| `tile-thermal-scallop-bulkhead` | Seamless tiered travertine shelf blocks in staggered running bond, cream faces striped with amber mineral bands and finished with a scalloped rust drip lip |
| `tile-thermal-mineral-brim` | Chalky travertine rim with buff streaks and pitting, banded amber, ochre, and rust along a scalloped lip above milky turquoise thermal water fading into the milky-springs colour at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-thermal-opal-cascades` | Seamless two-tier travertine rimstone terraces: cream upper shelves holding shallow pale turquoise pools above scalloped lips and ochre riser faces streaked with mineral drips |
| `tile-thermal-milky-springs` | Seamless luminous opalescent turquoise-cyan hot spring water with soft glowing pockets, gentle concentric ripple rings, translucent steam wisps, and glints |
| `tile-thermal-geyserite-corner` | Rounded transparent top-left ivory-geyserite corner with an amber, ochre, and rust stained rim and an ivory bead; the right and bottom edges carry the ivory-geyserite pattern |
| `tile-thermal-mudpot-caldera` | Top-down bubbling geothermal mud pot of warm pale clay with concentric mud rings, framed by staggered plates of cracked ivory sinter, set on alpha; a basin overlay |
| `tile-thermal-sulfur-fumarole` | Top-down rocky rhyolite mound around a dark steam vent collared in pale sulfur-yellow mineral crust, with soft translucent steam puffs rising, set on alpha; a basin overlay |
| `tile-thermal-steam-plankway` | Weathered cedar boardwalk bridge of short boards resting on a pair of cedar stringers over milky turquoise thermal water, between ochre-stained travertine rims, with drifting steam; transparent top and bottom rows; repeats along the horizontal axis |

## Basin map notes

Lay one tile per 256×256 grid cell.

- Geyserite crust, runoff apron, cobbles, treadway, bulkhead, cascades, and spring water tile in every direction; pits, scallops, stones, boards, drip lips, and ripple rings that run off one side come back in on the opposite side
- Treadway boards and bulkhead blocks keep every joint at least 20px from the joints in neighbouring rows, and that holds between the last row and the first as well
- The mineral brim tiles sideways and its bottom row settles into the milky-springs colour, so a brim strip fits straight above open spring water
- The steam plankway tiles sideways over open water, keeping its topmost and bottom pixel rows empty, ready to lay onto any basin row
- The geyserite corner repeats the ivory-geyserite pattern on its right side and its bottom side, joining the crust seamlessly
- The mud pot and the fumarole sit inside empty alpha, ready for any basin ground

| Tile | Tiling |
|------|--------|
| ivory-geyserite | Tiles in every direction |
| ochre-runoff | Tiles in every direction |
| rhyolite-cobbles | Tiles in every direction |
| cedarwood-treadway | Tiles in every direction |
| scallop-bulkhead | Tiles in every direction |
| mineral-brim | Tiles sideways |
| opal-cascades | Tiles in every direction |
| milky-springs | Tiles in every direction |
| geyserite-corner | Hot-spring corner; right and bottom edges are identical to ivory-geyserite |
| mudpot-caldera | Overlay; placed over ivory geyserite, ochre runoff, or rhyolite cobbles |
| sulfur-fumarole | Overlay; placed over ivory geyserite, ochre runoff, or rhyolite cobbles |
| steam-plankway | Tiles sideways |

`sheet/SEAM_PREVIEW.png` repeats ivory-geyserite, ochre-runoff, cedarwood-treadway, and milky-springs in 3×3 blocks.

## Display size (honest)

Masters are **256×256** PNGs; typical in-game display is 32–64px. Looked over at 32 and 64px against slate, every tile is clear at 64px. At 32px the geyserite reads as pale ivory, the runoff as striped orange bands, the cobbles as dark dots on taupe, the treadway as warm brown boards in a brick-like rhythm, the bulkhead as cream blocks with rust lips, the cascades as cream shelves with blue pools, and the spring water as milky aqua; the mud pot and the fumarole keep crisp silhouettes on slate.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Files

- `tiles/` — SVG source and 256×256 PNG for every basin tile
- `sheet/CONTACT_SHEET.png` — labeled overview of all twelve basin tiles at full size
- `sheet/SEAM_PREVIEW.png` — 3×3 basin tiling test
