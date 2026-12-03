# Open Kit — Salt Flats Tileset

Twelve top-down tiles for sun-bright salt-pan and evaporation-pan levels: white halite coursing with a rounded corner, raised evaporite crust polygons, a buff alkali flat, a cloud-mirroring brine mirror, a board-coped evaporation dike, a salt ledge brink above rose brine, a stepped evaporation cascade, a halite rosette overlay, a brine sluice overlay, and bleached duckboards. Original CC0 geometry, drawn with solid fills only. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: dazzling chalk-white halite, pale aqua brine, dusty rose-pink, bleached board grey, warm buff, and sparkling white.

## Contents

| Tile | Function |
|------|----------|
| `tile-salina-halite-coursing` | Seamless quarried white and pale-blue halite paving in strict staggered running bond with fine rose-tinted brine mortar and crystalline sparkle |
| `tile-salina-crust-polygons` | Seamless natural salt-pan floor of raised white evaporite crust seams around pale ivory polygons that meet only in three-way vertices |
| `tile-salina-alkali-mudflat` | Seamless pale buff-and-cream alkali flat flecked with sparkling white salt grains and subtle breeze ripples |
| `tile-salina-brine-mirror` | Seamless thin pale-aqua cloud-mirroring brine film with soft wavy shimmer bands and cloud wash |
| `tile-salina-dike-retainer` | Seamless staggered halite coursework of an evaporation dike under sun-bleached board capping with crusty salt bloom on each level |
| `tile-salina-pan-brink` | Crusty white salt ledge with an jut front and small salt drips that meets the rose-brine colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-salina-evap-cascade` | Seamless two-level stepped salt-pan cascade with thin pink treads over staggered halite coursing and pale pink mineral drips |
| `tile-salina-rose-brine` | Seamless dusty rose-pink hypersaline evaporation brine with pale salmon foam rings and shimmering ripples |
| `tile-salina-halite-corner` | Rounded transparent top-left outer halite corner with a rose trim; the right and bottom edges carry the halite-coursing pattern |
| `tile-salina-halite-rosette` | Top-down salt-pan spread holding an evaporite rosette of six translucent halite blades set in a pinwheel around a hub on a transparent ground; a floor overlay |
| `tile-salina-brine-sluice` | Top-down octagonal bleached-board gate surround framing a swirling rose-pink brine well with five wooden pegs on a transparent ground; a floor overlay |
| `tile-salina-dike-duckboards` | Sun-bleached salt-harvest duckboards with parallel vertical boards between twin pegged side stringers over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every ripple, reflection, and groove stroke extends past both edges
- Overlay tiles (halite rosette, brine sluice) and the transparent-backed pieces keep their alpha, so they sit on any halite, crust, alkali, or brine tile
- The pan brink carries the rose-brine pink along its bottom edge, so a brink run joins the brine cleanly
- The corner tile carries the halite-coursing pattern on its right and bottom sides, so it joins the halite coursing pixel for pixel

| Tile | Tiling |
|------|--------|
| halite-coursing | Wraps on both axes |
| crust-polygons | Wraps on both axes |
| alkali-mudflat | Wraps on both axes |
| brine-mirror | Wraps on both axes |
| dike-retainer | Wraps on both axes |
| pan-brink | Wraps on the horizontal axis |
| evap-cascade | Wraps on both axes |
| rose-brine | Wraps on both axes |
| halite-corner | Edge piece; right and bottom edges match the halite-coursing tile pixel for pixel |
| halite-rosette | Overlay; place on any halite, crust, alkali, or brine tile |
| brine-sluice | Overlay; place on any halite, crust, alkali, or brine tile |
| dike-duckboards | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of halite-coursing, crust-polygons, brine-mirror, and rose-brine.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the halite coursing reads as white units with rose lines, the crust polygons as white seams on ivory, the alkali mudflat as warm cream, the brine mirror as pale aqua, the dike retainer as bleached boards over white coursing, the evap cascade as pink treads over white coursing, and the rose brine as dusty rose; the halite rosette, brine sluice, and dike duckboards stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
