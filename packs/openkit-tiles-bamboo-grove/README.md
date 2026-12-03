# Open Kit — Bamboo Grove Tiles

Twelve top-down tiles for serene bamboo grove and garden levels: velvety moss, raked zen gravel, fallen bamboo leaves, mossy ground with slate stepping stones, deep teal-indigo koi pond water with a mossy pond edge, a blue-slate pavilion roof with a rounded outer corner, a cedar-and-plaster garden wall on a river-cobble base, a bamboo stalk clump overlay, a stone lantern overlay, and a bamboo-pole footbridge. Original CC0 geometry. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: fresh jade green, velvety forest moss, pale warm sand, charcoal slate, deep indigo-teal water with vermilion koi glints, blue-slate roof tiles, and warm cedar and plaster.

## Contents

| Tile | Function |
|------|----------|
| `tile-bamboo-moss-floor` | Seamless velvety deep-jade and bright chartreuse garden moss bed with soft mottled mounds |
| `tile-bamboo-raked-gravel` | Seamless pale warm-ivory zen garden gravel combed into smooth horizontal parallel ridges with fine stone speckles |
| `tile-bamboo-fallen-leaves` | Seamless mossy woodland earth strewn with slender pointed pale-ochre and olive fallen bamboo leaves in a natural side-by-side drift |
| `tile-bamboo-stepping-stones` | Seamless velvety garden moss inlaid with smooth rounded dark-slate stepping stones and tiny moss tufts |
| `tile-bamboo-koi-pond` | Seamless deep indigo-teal garden pond water with gentle horizontal ripples, soft lily-pad reflections, and subtle curving vermilion-orange koi streaks beneath the surface |
| `tile-bamboo-pond-edge` | Mossy rounded river boulders and an emerald moss border that meet the deep indigo-teal koi-pond colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-bamboo-shingle-roof` | Seamless overlapping dark blue-slate curved scalloped pavilion roof tiles with pale ridge highlights |
| `tile-bamboo-garden-wall` | Seamless warm cream-plaster garden wall bands framed by dark cedar timber coping and a base course of fitted grey river cobbles |
| `tile-bamboo-roof-corner` | Rounded transparent top-left outer pavilion roof corner; the right and bottom edges carry the shingle-roof tiles |
| `tile-bamboo-stalk-clump` | Top-down cluster of hollow jade-green bamboo stalk rings surrounded by radial pointed bamboo leaf sprays on a transparent ground; a floor overlay |
| `tile-bamboo-stone-lantern` | Carved pale-granite hexagonal garden lantern roof and firebox with a warm glowing amber window slit and mossy base on a transparent ground; a floor overlay |
| `tile-bamboo-footbridge` | Warm golden-green lashed bamboo pole footbridge laid in parallel vertical poles, edged by parallel horizontal bamboo side rails along the top and bottom over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every ripple, ridge, and course stroke extends past both edges
- Overlay tiles (stalk clump, stone lantern) and the transparent-backed pieces keep their alpha, so they sit on any moss, gravel, leaf, or stone tile
- The pond edge carries the koi-pond indigo-teal along its bottom edge, so an edge strip joins the pond water cleanly
- The corner tile carries the shingle-roof tiles on its right and bottom sides, so it joins the roof pixel for pixel

| Tile | Tiling |
|------|--------|
| moss-floor | Wraps on both axes |
| raked-gravel | Wraps on both axes |
| fallen-leaves | Wraps on both axes |
| stepping-stones | Wraps on both axes |
| koi-pond | Wraps on both axes |
| pond-edge | Wraps on the horizontal axis |
| shingle-roof | Wraps on both axes |
| garden-wall | Wraps on both axes |
| roof-corner | Edge piece; right and bottom edges match the shingle-roof tile pixel for pixel |
| stalk-clump | Overlay; place on any moss, gravel, leaf, or stone tile |
| stone-lantern | Overlay; place on any moss, gravel, leaf, or stone tile |
| footbridge | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of moss-floor, raked-gravel, koi-pond, and shingle-roof.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the moss floor reads as bright green mounds on deep jade, the raked gravel as ivory stripes, the fallen leaves as pale flecks on dark earth, the stepping stones as dark ovals on moss, the koi pond as deep teal with orange streaks, the roof as scalloped blue-slate rows, and the wall as cream bands with cedar lines above grey cobbles; the stalk clump, lantern, and footbridge stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
