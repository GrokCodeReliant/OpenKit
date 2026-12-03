# Open Kit — Savanna Grassland Tiles

Twelve top-down tiles for sun-drenched East African savanna grassland levels: golden tall grass, red laterite game-trail earth, cracked pan clay, dry scrub, a watering hole with a reedy muddy edge, granite kopje rock with a rounded boulder corner, an eroded earth strata wall, an umbrella acacia tree overlay, a fluted termite mound overlay, and a weathered pole bridge. Original CC0 geometry. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: warm golden-ochre grass, brick-red laterite, pale buff clay, olive-khaki scrub, teal-khaki water, and weathered warm granite.

## Contents

| Tile | Function |
|------|----------|
| `tile-savanna-tall-grass` | Seamless sunlit golden-straw savanna grass filled with sweeping ochre and warm amber grass tufts and subtle dry-earth undertones |
| `tile-savanna-red-earth` | Seamless warm iron-rich red laterite game-trail dirt speckled with small buff pebbles and fine windblown dust streaks |
| `tile-savanna-cracked-clay` | Seamless sun-baked dry pale-buff pan clay fractured into irregular Voronoi polygons with three-way junctions |
| `tile-savanna-dry-scrub` | Seamless dusty ochre savanna soil dotted with low olive-khaki grass tussocks and tiny pale-yellow acacia flower tufts |
| `tile-savanna-watering-hole` | Seamless warm sunlit olive-teal savanna watering hole water with gentle horizontal pale-gold sky reflections and smooth ripples |
| `tile-savanna-water-edge` | Muddy red-earth and golden-reed savanna shoreline that meets the watering-hole water colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-savanna-kopje-rock` | Seamless smooth sun-warmed buff-and-grey granite kopje outcrop surface with broad rounded exfoliation plates and subtle orange lichen blotches |
| `tile-savanna-earth-wall` | Seamless horizontal eroded red-clay and sandstone ridge strata wall with dry grass roots peeking from horizontal crevices |
| `tile-savanna-kopje-corner` | Rounded transparent top-left outer granite kopje boulder corner; the right and bottom edges carry the kopje-rock plates |
| `tile-savanna-acacia-tree` | Iconic wide flat-topped umbrella thorn acacia tree canopy in layered sunlit olive-and-sage foliage lobes casting a soft warm shadow on a transparent ground; a floor overlay |
| `tile-savanna-termite-mound` | Sculpted fluted red-ochre savanna termite mound spire with warm sunlit ridges and soft shadow on a transparent ground; a floor overlay |
| `tile-savanna-log-bridge` | Weathered acacia-wood parallel vertical pole bridge laid between two horizontal side runner beams along the top and bottom over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every ripple, reflection, and strata stroke extends past both edges
- Overlay tiles (acacia tree, termite mound) and the transparent-backed pieces keep their alpha, so they sit on any grass, earth, clay, or scrub tile
- The water edge carries the watering-hole teal along its bottom edge, so a shoreline strip joins the watering-hole water cleanly
- The corner tile carries the kopje-rock plates on its right and bottom sides, so it joins the granite plates pixel for pixel

| Tile | Tiling |
|------|--------|
| tall-grass | Wraps on both axes |
| red-earth | Wraps on both axes |
| cracked-clay | Wraps on both axes |
| dry-scrub | Wraps on both axes |
| watering-hole | Wraps on both axes |
| water-edge | Wraps on the horizontal axis |
| kopje-rock | Wraps on both axes |
| earth-wall | Wraps on both axes |
| kopje-corner | Edge piece; right and bottom edges match the kopje-rock tile pixel for pixel |
| acacia-tree | Overlay; place on any grass, earth, clay, or scrub tile |
| termite-mound | Overlay; place on any grass, earth, clay, or scrub tile |
| log-bridge | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of tall-grass, cracked-clay, watering-hole, and earth-wall.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the tall grass reads as golden straw, the red earth as brick red with pale dots, the cracked clay as buff plates with dark lines, the dry scrub as ochre soil with green clumps, the watering hole as olive-teal water with gold streaks, the kopje rock as buff and grey plates, and the earth wall as red and ochre bands; the acacia tree, termite mound, and log bridge stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
