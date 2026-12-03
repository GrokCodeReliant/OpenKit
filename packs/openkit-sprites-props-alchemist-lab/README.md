# Open Kit — Alchemist Lab Props

Eight world props for a medieval alchemist and wizard laboratory: an alembic table, a potion rack, a mortar bench, an herb drying frame, a crystal brazier, a reagent chest, a trio of glass carboys, and a scroll lectern. Original CC0 geometry in a warm 3/4 top-down view with clean dark outlines and a soft contact shadow under each prop. Editable SVG + transparent 256×256 PNG pairs under `sprites/`.

## Contents

| Sprite | Function |
|--------|----------|
| `prop-lab-alembic-table` | Sturdy dark-oak alchemist bench topped with a glowing copper-and-glass alembic still over a small brass burner, feeding a curved condenser tube into a round green-liquid receiving flask |
| `prop-lab-potion-rack` | Tall timber apothecary shelving unit with three horizontal shelves holding rows of ruby, emerald, cobalt, and amber glass potion flasks and stoppered phials |
| `prop-lab-mortar-bench` | Compact low wooden worktable holding a heavy pale-granite mortar with a resting pestle angled neatly inside, a small brass scoop, and two fresh green herb sprigs beside a stoneware dish |
| `prop-lab-herb-drying-frame` | Freestanding timber frame with two posts and a top bar strung with four upside-down tied herb bundles in sage, lavender, marigold, and rosemary tones |
| `prop-lab-crystal-brazier` | Carved dark-stone pedestal basin cradled on three curved legs holding a glowing cluster of faceted cyan-violet arcane crystals with soft rising light motes |
| `prop-lab-reagent-chest` | Brass-cornered walnut apothecary travel chest opened to reveal neat upright rows of corked reagent vials and a small leather-bound recipe folio tucked inside the lid |
| `prop-lab-glass-carboys` | Trio of large wicker-wrapped glass demijohn carboys resting on the floor filled with golden-amber, deep teal, and crimson-purple brews with waxed cork stoppers |
| `prop-lab-scroll-lectern` | Tall carved-wood reading stand with a sloped desk holding an unrolled cream parchment diagram scroll of circles and arcs and a small inkpot beside it |

## Alignment (world sprites)

These are **world props** placed on the floor of a scene.

- Canvas: untrimmed **256×256**, transparent background
- Pivot: floor-contact centre at **(128, 216)**; every prop stands on that line to within a few pixels
- View: 3/4 top-down, light from the upper left, one dark outline colour for every sprite
- The carboys form a trio whose floor contact points sit along the footing line; the wicker wraps use horizontal bands with staggered vertical ribs

## Display size (honest)

PNG masters are **256×256 export resolution**. Inspected at 32/48/64/96 on light and dark grounds.

| Sprite | Min recommended | Notes |
|--------|-----------------|-------|
| alembic-table | 32px | Copper still with its glow, the curved tube, and the green flask read at 32; the burner and the drawers are clearer at 48 |
| potion-rack | 48px | Tall frame with three shelves of coloured glass reads at 32; the individual flask and phial shapes are clearer at 64 |
| mortar-bench | 48px | Pale granite mortar with the pestle on a low bench reads at 32; the scoop, the dish, and the herb sprigs are clearer at 64 |
| herb-drying-frame | 32px | Two posts, a top bar, and four coloured hanging bundles read at 32; the leaf tips are clearer at 64 |
| crystal-brazier | 32px | Glowing cyan-violet crystal cluster over a dark basin on three legs reads at 32; the facets and the light motes are clearer at 64 |
| reagent-chest | 48px | Walnut chest with brass corners, the open lid, and the folio read at 32; the vial rows are clearer at 64 |
| glass-carboys | 32px | Three large rounded glass jars in amber, teal, and purple read at 32; the wicker weave and the waxed corks are clearer at 48 |
| scroll-lectern | 48px | Sloped desk on a carved column with a cream scroll reads at 32; the circle-and-arc diagram and the inkpot are clearer at 64 |

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `sprites/` — paired editable SVG + 256×256 RGBA PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — labelled 4×2 contact sheet on a slate backdrop
