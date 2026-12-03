# Open Kit — Campsite Wild Props

Eight world props for a wilderness campsite: a canvas tent, a stone firepit, a kettle frame, a bedroll with a rucksack, a log bench, a chopping stump, a supply barrel, and a trail signpost. Original CC0 geometry in a warm 3/4 top-down view with clean dark outlines and a soft contact shadow under each prop. Editable SVG + transparent 256×256 PNG pairs under `sprites/`.

## Contents

| Sprite | Function |
|--------|----------|
| `prop-camp-canvas-tent` | Cozy triangular A-frame canvas traveler's tent with a rolled-back pine-green entrance flap, a warm wooden ridge pole, and side wooden pegs |
| `prop-camp-stone-firepit` | Circular ring of mossy grey river stones cradling warm glowing embers and bright leaping golden-orange flames over a bed of dark ash, with the flames rising from two parallel split logs |
| `prop-camp-tripod-kettle` | Rounded dark cast-iron stew pot hanging from a simple curved iron hook on an arched wooden cooking frame of upright side posts and a horizontal beam over glowing red coals |
| `prop-camp-bedroll-pack` | Neatly rolled forest-green wool bedroll strapped with two parallel leather belts resting beside a plump canvas hiker's rucksack with brass buckles |
| `prop-camp-log-bench` | Rough-hewn split timber campsite log bench resting on two notched wooden saddle blocks with bark texture and pale wood grain on the seat |
| `prop-camp-stump-chopping` | Sturdy wide oak tree stump with a small hand hatchet embedded cleanly at an angle in its pale ringed top face and split firewood pieces stacked beside its base |
| `prop-camp-supply-barrel` | Banded trailside oak water and provision keg resting horizontally on a low wooden cradle chock with a brass spigot on the front head |
| `prop-camp-wood-signpost` | Rustic weathered timber trail signpost with a single pointed wooden direction arrow board pegged to one side of the upright post and a small hanging tin lantern on a curved hook |

## Alignment (world sprites)

These are **world props** placed on the floor of a scene.

- Canvas: untrimmed **256×256**, transparent background
- Pivot: floor-contact centre at **(128, 216)**; every prop stands on that line to within a few pixels
- View: 3/4 top-down, light from the upper left, one dark outline colour for every sprite
- Palette: weathered canvas tan, pine-forest green, ember-orange firelight, river-stone grey, dark cast iron, and warm bark brown
- The firepit holds two parallel split logs, the kettle hangs from an arched beam on two upright posts, the bedroll carries two parallel belts, and the signpost carries one arrow board on one side of the post

## Display size (honest)

PNG masters are **256×256 export resolution**. Inspected at 32/48/64/96 on light and dark grounds.

| Sprite | Min recommended | Notes |
|--------|-----------------|-------|
| canvas-tent | 32px | Tan A-frame with the green rolled flap and the ridge pole reads at 32; the pegs and the canvas seams are clearer at 48 |
| stone-firepit | 32px | Ring of grey stones around bright golden-orange flames reads at 32; the embers, the moss, and the logs are clearer at 48 |
| tripod-kettle | 32px | Arched wooden frame, the dark round pot, and the red coals read at 32; the hook and the small flames are clearer at 48 |
| bedroll-pack | 32px | Green roll beside the tan rucksack reads at 32; the belts and the brass buckles are clearer at 48 |
| log-bench | 32px | Long split log on two saddle blocks reads at 32; the bark texture and the seat grain are clearer at 48 |
| stump-chopping | 48px | Wide stump with the hatchet reads at 32; the rings, the blade, and the firewood pieces are clearer at 64 |
| supply-barrel | 32px | Banded keg on its cradle reads at 32; the brass spigot is small and clearer at 64 |
| wood-signpost | 32px | Tall post, the pointed board, and the glowing lantern read at 32; the pegs and the hook are clearer at 64 |

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `sprites/` — paired editable SVG + 256×256 RGBA PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — labelled 4×2 contact sheet on a slate backdrop
