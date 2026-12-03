# Open Kit — Brass Foundry Tiles

Twelve top-down tiles for steampunk metalworking foundry levels: riveted bronze floor panels, a radiant slotted cast grating, burnished copper strips, dark casting grit, a channel of molten bronze with a riveted crucible rim, a tiered boiler bulkhead, a gear pit of five-spoke cogs, a rounded bronze corner, an ingot pyramid overlay, a steam valve dome overlay, and a riveted catwalk. Original CC0 geometry, drawn with solid fills only. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: antique bronze, burnished copper, polished brass, dark cast metal, radiant honey-gold, and verdigris green.

## Contents

| Tile | Function |
|------|----------|
| `tile-foundry-bronze-plating` | Seamless riveted antique-bronze floor panels in staggered running bond with T-joints, brushed grain, and small verdigris patina spots |
| `tile-foundry-cast-grating` | Seamless dark cast-metal floor plate with strictly parallel horizontal ventilation slots lit by warm orange underlight |
| `tile-foundry-copper-strips` | Seamless burnished copper-strip floor in staggered running bond with brass rivets at each strip end |
| `tile-foundry-casting-grit` | Seamless dark charcoal foundry casting grit speckled with tiny warm bronze filings, soft soot ridges, and small clinker lumps |
| `tile-foundry-molten-trough` | Seamless radiant honey-gold liquid bronze with bright yellow heat ripples, hot glints, and dark slag flecks |
| `tile-foundry-trough-rim` | Riveted dark-metal crucible rim that meets the molten-trough colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-foundry-boiler-wall` | Seamless tiered riveted dark-steel boiler bulkhead with copper bands and verdigris pipe runs held by clamps |
| `tile-foundry-gear-pit` | Seamless dark recessed oil-pan floor with interlocking five-spoke brass and copper cogs and faint oily sheen |
| `tile-foundry-plate-corner` | Rounded transparent top-left outer bronze floor corner with a brass rim; the right and bottom edges carry the bronze-plating pattern |
| `tile-foundry-ingot-pyramid` | Top-down stepped pyramid of gleaming trapezoidal cast-bronze ingots with a soft shadow on a transparent ground; a floor overlay |
| `tile-foundry-valve-dome` | Top-down heavy copper steam-manifold dome with a bolted flange, three verdigris pipe stubs, and a five-spoke brass handwheel on a transparent ground; a floor overlay |
| `tile-foundry-gantry-catwalk` | Riveted dark-metal and brass catwalk with strictly parallel tread bars between two riveted stringers and copper guardrails over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every ripple, reflection, and groove stroke extends past both edges
- Overlay tiles (ingot pyramid, valve dome) and the transparent-backed pieces keep their alpha, so they sit on any plate, grating, grit, or strip tile
- The trough rim carries the molten-trough honey-gold along its bottom edge, so a rim strip joins the molten metal cleanly
- The corner tile carries the bronze-plating panels on its right and bottom sides, so it joins the bronze panels pixel for pixel

| Tile | Tiling |
|------|--------|
| bronze-plating | Wraps on both axes |
| cast-grating | Wraps on both axes |
| copper-strips | Wraps on both axes |
| casting-grit | Wraps on both axes |
| molten-trough | Wraps on both axes |
| trough-rim | Wraps on the horizontal axis |
| boiler-wall | Wraps on both axes |
| gear-pit | Wraps on both axes |
| plate-corner | Edge piece; right and bottom edges match the bronze-plating tile pixel for pixel |
| ingot-pyramid | Overlay; place on any plate, grating, grit, or strip tile |
| valve-dome | Overlay; place on any plate, grating, grit, or strip tile |
| gantry-catwalk | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of bronze-plating, cast-grating, molten-trough, and copper-strips.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the bronze plating reads as tan riveted panels, the cast grating as orange dashes on charcoal, the copper strips as orange metal bands, the casting grit as dark speckled ground, the molten trough as radiant gold, the boiler wall as dark tiers with green bands, and the gear pit as gold and copper wheels on black; the ingot pyramid, valve dome, and gantry catwalk stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
