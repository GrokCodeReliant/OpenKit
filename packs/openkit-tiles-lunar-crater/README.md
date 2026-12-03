# Open Kit — Lunar Crater Tiles

Twelve top-down tiles for sci-fi lunar surface and outpost levels: silver regolith powder, dark mare flats, a crater-pocked plain, titanium hull panels with a rounded corner, a cobalt solar array, a stepped crater escarpment and a tiered crater ridge, parallel rover tracks, an ejecta block overlay, a relay beacon pod overlay, and an airlock gangway. Original CC0 geometry, drawn with solid fills only. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: cool silver-grey regolith, dark charcoal mare, crisp sun-bright white, brushed titanium, dark cobalt, and honey-gold trim.

## Contents

| Tile | Function |
|------|----------|
| `tile-lunar-regolith-powder` | Seamless cool silver-grey lunar regolith powder with gentle micro-pocks and scattered tiny pebbles |
| `tile-lunar-mare-flats` | Seamless dark charcoal lunar mare floor with smooth cooling fractures meeting at three-way junctions and faint pale pockets |
| `tile-lunar-crater-pocks` | Seamless silver regolith dotted with small impact craters, each with a crisp sun-bright outer crest and a sharp dark interior shadow |
| `tile-lunar-hull-panels` | Seamless brushed titanium outpost floor panels in staggered running bond with T-joints and tiny corner bolts |
| `tile-lunar-solar-array` | Seamless dark cobalt photovoltaic cell rows separated by slim silver busbars in strictly parallel horizontal bands |
| `tile-lunar-crater-scarp` | Stepped sun-bright silver-grey crater escarpment that meets the mare-flats colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-lunar-crater-ridge` | Seamless tiered shadowed mare-and-regolith escarpment with sun-bright horizontal ledge crests and pale spills |
| `tile-lunar-rover-ruts` | Seamless silver regolith crossed by a pair of strictly parallel horizontal chevron-ribbed rover tracks |
| `tile-lunar-hull-corner` | Rounded transparent top-left outer titanium floor corner with a gold trim line; the right and bottom edges carry the hull-panels pattern |
| `tile-lunar-ejecta-blocks` | Top-down group of sharp angular dark lunar ejecta blocks with silver powder aprons and crisp low-sun shadows on a transparent ground; a floor overlay |
| `tile-lunar-beacon-pod` | Top-down octagonal white-and-gold lunar relay pod with a recessed cobalt sensor annulus and three stabilizer feet spaced 120 degrees apart on a transparent ground; a floor overlay |
| `tile-lunar-airlock-gangway` | Brushed-titanium outpost gangway with strictly parallel ribbed tread slats between two bolted side beams and honey-gold edge trims over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every ripple, reflection, and groove stroke extends past both edges
- Overlay tiles (ejecta blocks, beacon pod) and the transparent-backed pieces keep their alpha, so they sit on any regolith, mare, crater, or panel tile
- The crater scarp carries the mare-flats charcoal along its bottom edge, so a scarp strip joins the mare floor cleanly
- The corner tile carries the hull-panels pattern on its right and bottom sides, so it joins the titanium panels pixel for pixel

| Tile | Tiling |
|------|--------|
| regolith-powder | Wraps on both axes |
| mare-flats | Wraps on both axes |
| crater-pocks | Wraps on both axes |
| hull-panels | Wraps on both axes |
| solar-array | Wraps on both axes |
| crater-scarp | Wraps on the horizontal axis |
| crater-ridge | Wraps on both axes |
| rover-ruts | Wraps on both axes |
| hull-corner | Edge piece; right and bottom edges match the hull-panels tile pixel for pixel |
| ejecta-blocks | Overlay; place on any regolith, mare, crater, or panel tile |
| beacon-pod | Overlay; place on any regolith, mare, crater, or panel tile |
| airlock-gangway | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of regolith-powder, crater-pocks, hull-panels, and solar-array.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the regolith powder reads as soft silver-grey, the mare flats as dark charcoal with thin lines, the crater pocks as grey with dark bowls, the hull panels as pale metal blocks, the solar array as cobalt stripes, the crater ridge as dark tiers with bright crests, and the rover ruts as grey with two darker bands; the ejecta blocks, beacon pod, and airlock gangway stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
