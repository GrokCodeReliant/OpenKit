# Open Kit — Bakery & Kitchen Props

Eight world props for a medieval bakery and kitchen: a brick oven, a stack of flour sacks, a kneading table, a bread rack, a butter churn, an iron cauldron, a spice cabinet, and a pie cooling table. Original CC0 geometry in a warm 3/4 top-down view with clean dark outlines and a soft contact shadow under each prop. Editable SVG + transparent 256×256 PNG pairs under `sprites/`.

## Contents

| Sprite | Function |
|--------|----------|
| `prop-bakery-brick-oven` | Domed clay-brick hearth oven on a stout timber-and-stone base with an arched glowing firebox, a warm ember bed, stacked firewood below, and a short chimney flue |
| `prop-bakery-flour-sack-stack` | Clustered pile of three plump cream burlap flour sacks, two tied with twine at the necks and one leaning open to show a pale mound of milled flour and a wooden scoop |
| `prop-bakery-kneading-table` | Sturdy pale-oak baker's worktable dusted with a soft flour patch, a rounded dough boule, a wooden rolling pin resting parallel to the front edge, and a stoneware bowl |
| `prop-bakery-bread-rack` | Tall timber baker's cooling rack with three horizontal shelves holding golden crusty loaves, braided rolls, and round boules |
| `prop-bakery-butter-churn` | Tapered oak-stave dasher churn banded with two iron hoops, a snug wooden lid, and a tall vertical plunger rising from the center, beside a small ceramic crock of butter |
| `prop-bakery-iron-cauldron` | Heavy cast-iron cooking cauldron on three stubby feet over a low stone fire-ring with glowing orange coals, bubbling amber stew inside, and a wooden ladle leaning out |
| `prop-bakery-spice-cabinet` | Standing wooden pantry hutch with open upper shelves holding tinted glass spice jars and stoneware crocks, over a counter and two solid paneled lower doors with brass knobs |
| `prop-bakery-pie-cooling-table` | Low trestle table with a cream linen runner with a colored border stripe holding two golden crimped-crust pies with curved steam wisps and a brass pie server |

## Alignment (world sprites)

These are **world props** placed on the floor of a scene.

- Canvas: untrimmed **256×256**, transparent background
- Pivot: floor-contact centre at **(128, 216)**; every prop stands on that line to within a few pixels
- View: 3/4 top-down, light from the upper left, one dark outline colour for every sprite
- The flour sacks and the cauldron fire-ring are groups: the footing line sits under the front sack and under the stone ring

## Display size (honest)

PNG masters are **256×256 export resolution**. Inspected at 32/48/64/96 on light and dark grounds.

| Sprite | Min recommended | Notes |
|--------|-----------------|-------|
| brick-oven | 32px | Red brick dome, glowing arch, and the stone base with firewood read at 32; the individual bricks are clearer at 48 |
| flour-sack-stack | 48px | Three cream sacks and the pale flour mound read at 32; the twine ties and the scoop are clearer at 48 |
| kneading-table | 48px | Pale table top with the dough and the rolling pin reads at 32; the bowl and the flour patch are clearer at 64 |
| bread-rack | 48px | Tall frame and three shelves of golden loaves read at 32; the scoring marks and the braids are clearer at 64 |
| butter-churn | 48px | Banded churn, tall plunger, and the crock read at 32; the plunger is a thin line at 32 and clearer at 48 |
| iron-cauldron | 32px | Black pot, amber stew, ladle, and glowing coals read at 32; the stone ring is clearer at 48 |
| spice-cabinet | 48px | Hutch shape, two doors, and the colour dots of the jars read at 32; the jars and crocks are clearer at 64 |
| pie-cooling-table | 48px | Low table, linen runner, and two golden pies read at 32; the crimped crusts and the steam are clearer at 64 |

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `sprites/` — paired editable SVG + 256×256 RGBA PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — labelled 4×2 contact sheet on a slate backdrop
