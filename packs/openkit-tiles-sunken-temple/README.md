# Open Kit — Sunken Temple Tiles

Twelve top-down tiles for flooded ancient shrine levels: turquoise verdigris ashlar with a rounded corner, blue-green silt shoals, emerald jade shallows with a chiselled quayside coping, fish-scale mosaic courts, verdigris relief inlay, tiered shrine coursework trailing kelp, flowing kelp ribbons, a toppled column drum overlay, an offering vessel overlay, and a flooded processional way. Original CC0 geometry, drawn with solid fills only. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: weathered turquoise, dark jade-emerald, pale seafoam aqua, verdigris green, warm patina accents, and emerald kelp.

## Contents

| Tile | Function |
|------|----------|
| `tile-sunken-verdigris-ashlar` | Seamless weathered turquoise-jade chiselled ashlar in strict staggered running bond with T-joints, drafted margins, and soft brine patina |
| `tile-sunken-silt-shoal` | Seamless muted blue-green ochre flooded silt floor with tiny pale seashell chips, small pebbles, and faint current ripples |
| `tile-sunken-jade-shallows` | Seamless dark emerald-jade shallows with shimmering pale-aqua caustic ribbons and darker depth patches |
| `tile-sunken-mosaic-court` | Seamless fish-scale court tesserae in pale turquoise with weathered patina accents, each course overlapping the one above |
| `tile-sunken-patina-inlay` | Seamless verdigris relief paving in strict staggered running bond with stepped border trim and a five-lobed medallion in each unit |
| `tile-sunken-quayside-coping` | Weed-tufted chiselled turquoise quayside coping that meets the jade-shallows colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-sunken-shrine-tiers` | Seamless tiered weathered stepped coursework in staggered courses with chiselled horizontal cornice bands and trailing emerald kelp |
| `tile-sunken-kelp-ribbons` | Seamless low submerged floor with parallel flowing ribbons of emerald kelp and tiny pale bubbles |
| `tile-sunken-ashlar-corner` | Rounded transparent top-left outer ashlar corner with a weed-green trim; the right and bottom edges carry the verdigris-ashlar pattern |
| `tile-sunken-column-drum` | Top-down toppled fluted column drum half-mantled in emerald growth and pale barnacles with a soft shadow on a transparent ground; a floor overlay |
| `tile-sunken-brazier-plinth` | Top-down octagonal verdigris offering vessel holding shimmering aqua shallows with five lobed bosses spaced evenly around the brim on a transparent ground; a floor overlay |
| `tile-sunken-flooded-promenade` | Weathered turquoise processional way with strictly parallel chiselled walk units between two low weed-draped side copings with patina studs over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every ripple, reflection, and groove stroke extends past both edges
- Overlay tiles (column drum, brazier plinth) and the transparent-backed pieces keep their alpha, so they sit on any ashlar, silt, mosaic, or inlay tile
- The quayside coping carries the jade-shallows emerald along its bottom edge, so a coping run joins the shallows cleanly
- The corner tile carries the verdigris-ashlar pattern on its right and bottom sides, so it joins the ashlar courses pixel for pixel

| Tile | Tiling |
|------|--------|
| verdigris-ashlar | Wraps on both axes |
| silt-shoal | Wraps on both axes |
| jade-shallows | Wraps on both axes |
| mosaic-court | Wraps on both axes |
| patina-inlay | Wraps on both axes |
| quayside-coping | Wraps on the horizontal axis |
| shrine-tiers | Wraps on both axes |
| kelp-ribbons | Wraps on both axes |
| ashlar-corner | Edge piece; right and bottom edges match the verdigris-ashlar tile pixel for pixel |
| column-drum | Overlay; place on any ashlar, silt, mosaic, or inlay tile |
| brazier-plinth | Overlay; place on any ashlar, silt, mosaic, or inlay tile |
| flooded-promenade | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of verdigris-ashlar, jade-shallows, mosaic-court, and silt-shoal.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the verdigris ashlar reads as turquoise courses, the silt shoal as soft green-grey, the jade shallows as emerald with pale lines, the mosaic court as pale scallops, the patina inlay as green units with warm centres, the shrine tiers as green tiers with pale bands, and the kelp ribbons as wavy green bands; the column drum, brazier plinth, and flooded promenade stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
