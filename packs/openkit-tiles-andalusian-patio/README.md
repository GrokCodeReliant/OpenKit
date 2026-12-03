# Open Kit — Andalusian Patio Tileset

Twelve top-down tiles for a sunlit Andalusian courtyard: kiln-fired terracotta quarries with a rounded sandstone corner, an empedrado pebble apron, barrel-tile eaves, a honeystone paseo, a limewash revetment over clay brick, an acequia margin with rosemary, sandstone escalinata steps, a cobalt-glazed acequia, an octagonal alberca, a whitewashed olive alcorque, and a honeystone archway over the acequia. Original CC0 geometry in solid fills, with an editable SVG beside each PNG in `tiles/`. The courtyard palette: sienna and apricot terracotta, chalk-white and ochre limewash, dusty rose and honey sandstone, cobalt glaze under turquoise water, and olive and rosemary greens.

## Contents

| Tile | Function |
|------|----------|
| `tile-clayyard-kiln-quarries` | Seamless kiln-baked sienna and apricot terracotta floor quarries of varied length in staggered running bond, each with a fired flash, set in sandy lime mortar |
| `tile-clayyard-empedrado-apron` | Seamless courtyard apron of sun-warmed cream and ochre river pebbles set on edge in flowing bands over a warm sand bed |
| `tile-clayyard-barrel-eaves` | Seamless curved terracotta barrel roof tiles in staggered lapping courses, each with a sunlit highlight stripe and a scalloped rounded tail |
| `tile-clayyard-honeystone-paseo` | Seamless honey-ochre dressed sandstone paseo blocks in staggered running bond with fine bedding striations |
| `tile-clayyard-limewash-revetment` | Seamless warm chalk-white and ochre limewash plaster with flaked windows that reveal staggered clay brick courses |
| `tile-clayyard-acequia-margin` | Terracotta quarries and a dusty rose sandstone coping above a cobalt-glazed curb and clear turquoise water, with rosemary sprigs leaning over the curb, meeting the cobalt-acequia colour at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-clayyard-escalinata-landings` | Seamless two-tier sunlit honey sandstone steps with shaded riser faces between square terracotta landings |
| `tile-clayyard-cobalt-acequia` | Seamless clear turquoise water over a cobalt-glazed channel floor, with gentle sunlit surface ripples and sparkling sun glints |
| `tile-clayyard-kiln-corner` | Rounded transparent top-left kiln-quarries corner with a dusty rose sandstone border and a chalk-white bead; the right and bottom edges carry the kiln-quarries pattern |
| `tile-clayyard-alberca-octagon` | Top-down octagonal dipping basin with a dusty rose sandstone rim, cobalt-glazed walls, and shimmering turquoise water, set in an octagon of terracotta quarries on a transparent ground; a floor overlay |
| `tile-clayyard-alcorque-surround` | Top-down low round whitewashed tree-well of varied blocks filled with dark loam, a gnarled olive trunk, and curved olive sprays, on a transparent ground; a floor overlay |
| `tile-clayyard-honeystone-archway` | Paired honey sandstone archway slabs between rose sandstone parapet copings above the cobalt-glazed acequia, with arch shadows, cutwater piers, and terracotta apron banks; transparent top and bottom margins; repeats along the horizontal axis |

## Courtyard layout notes

Each tile fills one 256×256 cell of a map grid.

- Terracotta quarries, the pebble apron, the barrel eaves, the paseo, the revetment, the escalinata, and the acequia water repeat on both axes; every quarry, pebble, barrel, block, brick, and ripple that meets an edge continues on the opposite edge
- Coursed tiles keep their joints at least 20px apart from course to course, including the bottom-to-top repeat
- The acequia margin runs left to right and ends in the cobalt-acequia water colour, so a margin row sits directly above a run of acequia water
- The honeystone archway runs left to right over open water and keeps clear top and bottom rows, so it lays over any courtyard row
- The kiln corner carries the kiln-quarries pattern on its right and bottom sides, so it joins a quarry floor pixel for pixel
- The alberca octagon and the alcorque surround keep alpha around their edges for placement on any courtyard floor

| Tile | Repeat |
|------|--------|
| kiln-quarries | Repeats on both axes |
| empedrado-apron | Repeats on both axes |
| barrel-eaves | Repeats on both axes |
| honeystone-paseo | Repeats on both axes |
| limewash-revetment | Repeats on both axes |
| acequia-margin | Repeats left to right |
| escalinata-landings | Repeats on both axes |
| cobalt-acequia | Repeats on both axes |
| kiln-corner | Courtyard corner; its right and bottom edges equal the kiln-quarries tile pixel for pixel |
| alberca-octagon | Overlay; sits on kiln quarries, the empedrado apron, or the honeystone paseo |
| alcorque-surround | Overlay; sits on kiln quarries, the empedrado apron, or the honeystone paseo |
| honeystone-archway | Repeats left to right |

`sheet/SEAM_PREVIEW.png` shows a 3×3 repeat of kiln-quarries, empedrado-apron, barrel-eaves, and cobalt-acequia.

## Display size (honest)

PNG masters are **256×256 export resolution**, usually shown at 32–64px in play. Checked at 32 and 64px on a slate ground. All twelve read at 64px. At 32px the kiln quarries read as warm orange slabs with pale joints, the empedrado apron as a cream and ochre speckle, the barrel eaves as scalloped orange rows, the honeystone paseo as pale gold blocks, the limewash revetment as white plaster with brick patches, the escalinata as gold steps between orange landings, and the cobalt acequia as bright turquoise; the alberca octagon and the alcorque surround stand out clearly on slate.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Files

- `tiles/` — editable SVG and 256×256 PNG for each courtyard tile
- `sheet/CONTACT_SHEET.png` — all twelve courtyard tiles at export size, labeled in a 4×3 grid
- `sheet/SEAM_PREVIEW.png` — 3×3 courtyard repeat test
