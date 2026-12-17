# Open Kit — Library Study Props

Eight world props for a library or scholar's study: a bookcase, a desk, a scroll rack, a lectern, a candelabra, a rolling ladder, a globe stand, and a runner rug. Original CC0 geometry in a warm 3/4 top-down view with clean dark outlines and a soft contact shadow under each prop. Editable SVG + transparent 256×256 PNG pairs under `sprites/`.

## Contents

| Sprite | Function |
|--------|----------|
| `prop-library-bookshelf` | Oak bookcase packed with colourful leather volumes of varied heights and tilt |
| `prop-library-reading-desk` | Walnut study desk with an open folio, a folded parchment sheet, and a wax seal |
| `prop-library-scroll-rack` | Freestanding timber cubby rack holding rolled parchment scrolls tied with crimson ribbon |
| `prop-library-lectern` | Slanted oak reading stand on a carved pedestal holding an open illustrated tome |
| `prop-library-candelabra` | Wrought-iron tall floor candelabra with three beeswax candles and warm glowing flames |
| `prop-library-ladder` | Leaning oak rolling library ladder with brass top hooks, iron wheels, and eight evenly spaced rungs |
| `prop-library-globe-stand` | Brass-ringed terrestrial globe mounted in a dark timber tripod cradle |
| `prop-library-rug-runner` | Woven crimson-and-ochre runner rug with a geometric diamond border and fringed ends |

## Alignment (world sprites)

These are **world props**, not inventory icons.

- Canvas: untrimmed **256×256**, transparent background
- Pivot: floor-contact centre at **(128, 216)**; every prop stands on that line to within a few pixels
- View: 3/4 top-down, light from the upper left, one dark outline colour for every sprite
- The rug is flat on the floor, so it is wide and low on the canvas instead of tall

## Display size (honest)

PNG masters are **256×256 export resolution**. Inspected at 32/48/64/96 on light and dark grounds.

| Sprite | Min recommended | Notes |
|--------|-----------------|-------|
| bookshelf | 48px | Oak frame and three shelf rows read at 32; the coloured spines are clearer at 48 |
| reading-desk | 48px | Sloped top and drawer apron read at 32; the folio and the folded sheet are clearer at 48, the wax seal at 64 |
| scroll-rack | 48px | Cubby frame and pale scroll ends read at 32; the crimson ribbons are clearer at 64 |
| lectern | 48px | Slanted board on a turned pedestal reads at 32; the illustrated page is clearer at 64 |
| candelabra | 48px | Three candles with flames read at 32; the iron arms are thin on dark grounds and clearer at 48 |
| ladder | 48px | Slanted rails and brass hooks read at 32; the individual rungs are clearer at 48 |
| globe-stand | 32px | Round globe, brass ring, and three legs read at 32; the continents are clearer at 48 |
| rug-runner | 64px | Wide red runner with fringe reads at 32; the diamond border and field are clearer at 64 |

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `sprites/` — paired editable SVG + 256×256 RGBA PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — labelled 4×2 contact sheet on a slate backdrop
