# Open Kit — Tropical Jungle Tiles

Twelve top-down tiles for lush rainforest and overgrown temple-jungle levels: a fern-carpeted floor, rain-slicked trail mud, mossy temple pavers, palm leaves with fallen petals, a teal lagoon with lotus leaves and a mossy bank, carved temple terrace blocks with a rounded corner, a vine-draped rock wall, a hibiscus bush overlay, a giant monstera overlay, and a mossy log bridge. Original CC0 geometry. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: deep emerald and jade foliage, rich umber mud, pale mossy limestone, coral-magenta and golden accents, and clear teal lagoon water.

## Contents

| Tile | Function |
|------|----------|
| `tile-jungle-ferny-floor` | Seamless lush rainforest ground carpeted with layered tropical emerald fern fronds and dark humus soil peeks |
| `tile-jungle-wet-mud` | Seamless rain-slicked dark terracotta-umber jungle trail mud with glossy shallow puddle reflections and tiny stray leaf bits |
| `tile-jungle-moss-pavers` | Seamless weathered mossy jungle temple stone pavers with deep emerald moss creeping through the mortar gaps |
| `tile-jungle-fallen-fronds` | Seamless dark rainforest earth strewn with broad curved tropical palm leaves and scattered fallen magenta petals |
| `tile-jungle-lagoon-water` | Seamless translucent teal-emerald jungle lagoon water with gentle horizontal ripples and floating pale lotus leaves |
| `tile-jungle-lagoon-bank` | Lush mossy earth bank edged with bright emerald fern tips and smooth wet stones that meets the teal-emerald lagoon-water colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-jungle-temple-stone` | Seamless carved pale warm-grey limestone temple terrace blocks speckled with lichen and tiny moss tufts |
| `tile-jungle-vine-wall` | Seamless mossy stepped jungle rock cliff draped with parallel vertical hanging emerald liana vines and small pale blossoms |
| `tile-jungle-temple-corner` | Rounded transparent top-left outer temple terrace corner; the right and bottom edges carry the temple-stone blocks |
| `tile-jungle-hibiscus-bush` | Dense glossy dark-green tropical shrub studded with five-petal bright coral-magenta hibiscus flowers with golden stamens on a soft shadow over a transparent ground; a floor overlay |
| `tile-jungle-giant-monstera` | Radiating rosette of five large glossy split-leaf emerald monstera leaves casting a soft shadow on a transparent ground; a floor overlay |
| `tile-jungle-log-bridge` | Jungle footbridge of parallel vertical mossy-barked mahogany round logs flanked by parallel woven green-vine side rails along the top and bottom over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every ripple, current, and strata stroke extends past both edges
- Overlay tiles (hibiscus bush, giant monstera) and the transparent-backed pieces keep their alpha, so they sit on any fern, mud, paver, or leaf-litter tile
- The lagoon bank carries the lagoon-water teal along its bottom edge, so a bank strip joins the lagoon water cleanly
- The corner tile carries the temple-stone blocks on its right and bottom sides, so it joins the caprock pixel for pixel

| Tile | Tiling |
|------|--------|
| ferny-floor | Wraps on both axes |
| wet-mud | Wraps on both axes |
| moss-pavers | Wraps on both axes |
| fallen-fronds | Wraps on both axes |
| lagoon-water | Wraps on both axes |
| lagoon-bank | Wraps on the horizontal axis |
| temple-stone | Wraps on both axes |
| vine-wall | Wraps on both axes |
| temple-corner | Edge piece; right and bottom edges match the temple-stone tile pixel for pixel |
| hibiscus-bush | Overlay; place on any fern, mud, paver, or leaf-litter tile |
| giant-monstera | Overlay; place on any fern, mud, paver, or leaf-litter tile |
| log-bridge | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of ferny-floor, wet-mud, lagoon-water, and temple-stone.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the ferny floor reads as emerald fronds on dark soil, the wet mud as umber with glossy puddles, the moss pavers as pale blocks with green joints, the fallen fronds as green leaves with magenta flecks, the lagoon water as teal with pale lotus discs, the temple stone as warm-grey blocks, and the vine wall as soft green lines over grey-green rock; the hibiscus bush, monstera, and log bridge stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
