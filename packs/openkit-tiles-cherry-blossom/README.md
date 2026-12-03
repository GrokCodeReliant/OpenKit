# Open Kit — Cherry Blossom Tiles

Twelve top-down tiles for spring hanami sakura courtyard and koi-pond garden levels: blossom-strewn velvet moss, raked zen gravel, charcoal stepping stones, a honey cedar veranda deck, a jade koi pond with a mossy stone bank, a blue-grey slate terrace with a rounded corner, a cream plaster garden wall with slate roof-tile bands, a blooming sakura tree overlay, a magenta azalea bush overlay, and a vermilion-lacquered garden footbridge. Original CC0 geometry. Editable SVG + PNG pairs under `tiles/`. One palette runs through all twelve: blush-pink and rose petals, velvet garden green, silver-grey gravel, warm honey cedar, deep jade-teal water, and vermilion lacquer.

## Contents

| Tile | Function |
|------|----------|
| `tile-sakura-petal-moss` | Seamless lush velvet-emerald garden moss sprinkled with fallen blush-pink and pale-rose five-petal cherry blossoms |
| `tile-sakura-zen-gravel` | Seamless pale silver-cream raked zen garden gravel in gentle flowing parallel horizontal grooves, speckled with fine mica grains |
| `tile-sakura-stepping-stones` | Seamless irregular flat charcoal-slate garden stepping stones set into velvet moss with tiny drifted pink cherry petals |
| `tile-sakura-cedar-deck` | Seamless warm honey-cedar garden veranda planks laid horizontally in staggered running-bond boards |
| `tile-sakura-koi-pond` | Seamless tranquil deep jade-teal garden pond water with gentle silver ripples, floating pink sakura petals, and warm orange-gold and white koi shapes swimming beneath the surface |
| `tile-sakura-pond-bank` | Mossy grey garden stones and scattered blush-pink petals along a velvet moss bank that meets the koi-pond water colour cleanly at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-sakura-slate-terrace` | Seamless dressed cool blue-grey slate courtyard flagstones in staggered running-bond rows with subtle mossy grout |
| `tile-sakura-garden-wall` | Seamless horizontal cream-plaster courtyard garden wall courses capped by scalloped dark slate roof-tile bands along horizontal ribs |
| `tile-sakura-terrace-corner` | Rounded transparent top-left outer slate courtyard corner; the right and bottom edges carry the slate-terrace flagstones |
| `tile-sakura-blossom-tree` | Full top-down blooming spring sakura tree canopy bursting with layered soft blush-pink, rose, and cream blossom masses, casting a soft shadow on a transparent ground; a floor overlay |
| `tile-sakura-azalea-bush` | Clipped rounded emerald garden shrub dotted with vivid magenta-pink five-petal azalea blooms on a transparent ground; a floor overlay |
| `tile-sakura-vermilion-bridge` | Curved-feel parallel-plank warm cedar garden footbridge flanked by twin glossy vermilion-lacquered parapet rails with brass post caps along the top and bottom over a transparent gap; repeats along the horizontal axis |

## Tiling (world tiles)

These are **world-grid tiles** that sit on a map grid.

- Canvas: untrimmed **256×256**, one tile per grid cell
- Seamless tiles repeat with continuous detail across every joint; geometry wraps, with every shape that touches an edge continuing on the opposite edge, and every ripple, reflection, and groove stroke extends past both edges
- Overlay tiles (blossom tree, azalea bush) and the transparent-backed pieces keep their alpha, so they sit on any moss, gravel, stone, deck, or terrace tile
- The pond bank carries the koi-pond jade along its bottom edge, so a bank strip joins the koi-pond water cleanly
- The corner tile carries the slate-terrace plates on its right and bottom sides, so it joins the slate flagstones pixel for pixel

| Tile | Tiling |
|------|--------|
| petal-moss | Wraps on both axes |
| zen-gravel | Wraps on both axes |
| stepping-stones | Wraps on both axes |
| cedar-deck | Wraps on both axes |
| koi-pond | Wraps on both axes |
| pond-bank | Wraps on the horizontal axis |
| slate-terrace | Wraps on both axes |
| garden-wall | Wraps on both axes |
| terrace-corner | Edge piece; right and bottom edges match the slate-terrace tile pixel for pixel |
| blossom-tree | Overlay; place on any moss, gravel, stone, deck, or terrace tile |
| azalea-bush | Overlay; place on any moss, gravel, stone, deck, or terrace tile |
| vermilion-bridge | Wraps on the horizontal axis |

`sheet/SEAM_PREVIEW.png` shows a 3×3 tiling of petal-moss, zen-gravel, koi-pond, and slate-terrace.

## Display size (honest)

PNG masters are **256×256 export resolution**. Tiles are usually shown at 32–64px in play. Inspected at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the petal moss reads as green with pink dots, the zen gravel as pale grey ripples, the stepping stones as dark stones on moss, the cedar deck as honey planks, the koi pond as jade water with orange koi, the slate terrace as blue-grey flagstones, and the garden wall as cream and charcoal stripes; the blossom tree, azalea bush, and vermilion bridge stay distinct on a slate ground.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `tiles/` — paired editable SVG + 256×256 PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — export-resolution contact sheet, labeled 4×3
- `sheet/SEAM_PREVIEW.png` — 3×3 tiling test
