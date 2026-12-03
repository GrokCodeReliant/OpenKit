# Open Kit — Tavern Inn Props

Eight world props for a tavern or roadside inn: a bar counter, an ale keg on a cradle, a round table, an oak bench, a stone hearth, a hanging signboard, a bottle shelf, and a bar stool. Original CC0 geometry in a warm 3/4 top-down view with clean dark outlines and a soft contact shadow under each prop. Editable SVG + transparent 256×256 PNG pairs under `sprites/`.

## Contents

| Sprite | Function |
|--------|----------|
| `prop-tavern-bar-counter` | Dark oak tavern bar counter with a paneled front, a brass footrail, and two pewter tankards on top |
| `prop-tavern-keg-stand` | Horizontal banded oak ale keg resting on a timber cradle with a brass spigot and a wooden mug beneath |
| `prop-tavern-table-round` | Round planked timber tavern table on four turned legs with a stoneware pitcher and two bowls |
| `prop-tavern-bench-oak` | Long planked oak tavern bench on two solid trestle ends joined by a single lengthwise beam |
| `prop-tavern-hearth-stone` | Cobblestone inn fireplace with a timber mantel, a glowing amber log fire, and an iron kettle on a hook |
| `prop-tavern-hanging-sign` | Wrought-iron bracket with a curved scroll arm on a timber wall post, hanging a painted wooden signboard showing a golden wheat sheaf |
| `prop-tavern-shelf-bottles` | Wall-mounted timber tavern shelves on a plank wall panel, stocked with amber, green, and ruby glass bottles and stoneware jugs |
| `prop-tavern-stool-wood` | Compact three-legged turned timber bar stool with a rounded seat and two horizontal stretcher rings |

## Alignment (world sprites)

These are **world props**, not inventory icons.

- Canvas: untrimmed **256×256**, transparent background
- Pivot: floor-contact centre at **(128, 216)**; every prop stands on that line to within a few pixels
- View: 3/4 top-down, light from the upper left, one dark outline colour for every sprite
- The hanging sign and the bottle shelf each carry a timber wall post or plank panel that runs to the floor, so they share the same footing line
- The hearth, shelf, and sign are wall pieces: place them against a wall; the counter, keg, table, bench, and stool stand free

## Display size (honest)

PNG masters are **256×256 export resolution**. Inspected at 32/48/64/96 on light and dark grounds.

| Sprite | Min recommended | Notes |
|--------|-----------------|-------|
| bar-counter | 48px | Wide paneled front, brass rail, and the pale tankards read at 32; the four panels are clearer at 48 |
| keg-stand | 32px | Banded barrel, cradle, and the brass spigot read at 32; the mug is clearer at 48 |
| table-round | 48px | Round top on four legs reads at 32; the pitcher and bowls are clearer at 48 |
| bench-oak | 32px | Pale plank seat and two trestle ends read at 32; the lengthwise beam is clearer at 48 |
| hearth-stone | 32px | Stone mass, timber mantel, and the dark firebox with fire read at 32; the kettle is clearer at 64 |
| hanging-sign | 48px | Post, scroll arm, and the teal board read at 32; the wheat sheaf is clearer at 48 |
| shelf-bottles | 48px | Plank panel and two shelves read at 32; the individual bottles and jugs are clearer at 48 |
| stool-wood | 32px | Round seat, splayed legs, and the stretcher rings read at 32 |

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `sprites/` — paired editable SVG + 256×256 RGBA PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — labelled 4×2 contact sheet on a slate backdrop
