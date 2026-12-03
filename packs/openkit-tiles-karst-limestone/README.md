# Open Kit — Karst Limestone Tileset

Twelve top-down tiles for sun-bleached karst levels: limestone clint pavement with a rounded corner, festooned sinter, sedum-tufted fissures, chalk spall, dressed escarpment coursework, a rimstone verge above a turquoise spring, stepped rimstone ledges, a luminous turquoise spring, a sinkhole doline overlay, a tufa cupola overlay, and a lintel overpass. Original CC0 geometry, drawn with solid fills only. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: cream and silver-grey limestone, mineral turquoise and aquamarine, warm ochre-ivory sinter, shaded slate-blue grykes, and pale sage accents.

## Contents

| Tile | Function |
|------|----------|
| `tile-karst-clint-pavement` | Seamless sun-bleached cream and silver-grey limestone clints parted by shaded slate-blue gryke fissures that meet only in three-way junctions, with solution pits and sage flecks |
| `tile-karst-sinter-ripples` | Seamless festooned ivory-ochre sinter deposit with scalloped micro-ridges in gentle terraced bands |
| `tile-karst-sedum-fissures` | Seamless limestone clints with small sage-green sedum tufts tucked into the gryke crevices |
| `tile-karst-chalk-spall` | Seamless pale limestone spalls and chalky fines in a loose angular spread |
| `tile-karst-dressed-escarpment` | Seamless pale limestone escarpment coursework in strict staggered stretcher layout with dissolution flutes and sage flecks |
| `tile-karst-rimstone-verge` | Cream sinter brim with a scalloped rimstone front above bright mineral-turquoise spring, meeting the turquoise-spring colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-karst-rimstone-ledges` | Seamless two-level stepped sinter landings holding a thin turquoise film behind scalloped rimstone lips, over staggered pale limestone risers |
| `tile-karst-turquoise-spring` | Seamless luminous mineral-turquoise karst spring over a pale sinter floor, with soft caustics, gentle ripples, and bright glints |
| `tile-karst-clint-corner` | Rounded transparent top-left outer clint corner with an ochre-ivory trim; the right and bottom edges carry the clint-pavement pattern |
| `tile-karst-sinkhole-doline` | Top-down round collapsed doline funnel ringed by pale clints of varied width, with shaded ledges, loose spalls, and sedum tufts, on a transparent ground; a floor overlay |
| `tile-karst-tufa-cupola` | Top-down porous ochre-ivory tufa cupola in stacked sinter terraces with three trickling rivulets and a small turquoise spring eye at the apex, on a transparent ground; a floor overlay |
| `tile-karst-lintel-overpass` | Weathered limestone lintel overpass above a turquoise spring runnel, edged by low sinter upstands in staggered runs, with cream sinter brims; transparent top and bottom margins; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every caustic, swell, and groove stroke extends past both edges
- Overlay tiles (sinkhole doline, tufa cupola) and the transparent-backed pieces keep their alpha, so they sit on any clint, sinter, sedum, or spall tile
- The rimstone verge carries the turquoise-spring colour along its bottom edge, so a verge run joins the spring cleanly
- The corner tile carries the clint-pavement pattern on its right and bottom sides, so it joins the clint pavement pixel for pixel

| Tile | Tiling |
|------|--------|
| clint-pavement | Wraps on both axes |
| sinter-ripples | Wraps on both axes |
| sedum-fissures | Wraps on both axes |
| chalk-spall | Wraps on both axes |
| dressed-escarpment | Wraps on both axes |
| rimstone-verge | Wraps on the horizontal axis |
| rimstone-ledges | Wraps on both axes |
| turquoise-spring | Wraps on both axes |
| clint-corner | Edge piece; right and bottom edges match the clint-pavement tile pixel for pixel |
| sinkhole-doline | Overlay; place on any clint, sinter, sedum, or spall tile |
| tufa-cupola | Overlay; place on any clint, sinter, sedum, or spall tile |
| lintel-overpass | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of clint-pavement, sinter-ripples, chalk-spall, and turquoise-spring.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the clint pavement reads as pale clints with dark grykes, the sinter ripples as warm ivory, the sedum fissures as clints with green dots, the chalk spall as light speckle, the dressed escarpment as cream coursework, the rimstone ledges as turquoise landings over pale risers, and the turquoise spring as bright turquoise; the sinkhole doline and tufa cupola stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
