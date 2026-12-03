# Open Kit — Aquarium Gallery Props

Eight world props for an aquarium gallery and marine museum: a kelp tank, a jellyfish cylinder, a diving suit, a tide pool, a filter sump, a reef display, a sea turtle statue, and a bathysphere pod. Original CC0 geometry in a warm 3/4 view with clean dark outlines and a soft contact shadow under each prop. Editable SVG + transparent 256×256 PNG pairs under `sprites/`.

## Contents

| Sprite | Function |
|--------|----------|
| `prop-aqua-kelp-tank` | Tall brass and slate arched glass aquarium tank glowing teal green with swaying kelp fronds small golden fish and rising bubbles |
| `prop-aqua-jellyfish-cylinder` | Cylindrical backlit sapphire glass column tank on a riveted brass plinth holding three translucent glowing jellyfish |
| `prop-aqua-diving-suit` | Vintage brass helmeted deep sea diving suit with a round glass viewport canvas suit lead boots and an air hose on a wooden display base |
| `prop-aqua-tide-pool` | Low oval cut stone touch pool basin filled with shallow turquoise water holding a pink sea anemone an orange five arm sea star and pebbles |
| `prop-aqua-filter-sump` | Industrial brass and copper marine aeration and filtration unit with a curved sight glass pipe a five spoke valve wheel and a bubbling glass chamber |
| `prop-aqua-reef-display` | Wide rectangular mahogany framed coral reef aquarium on a stand housing branching coral a purple sea fan and a clownfish |
| `prop-aqua-sea-turtle-statue` | Verdigris bronze sea turtle sculpture with a scuted shell and four flippers on a stepped basalt plinth with a plain brass plate |
| `prop-aqua-bathysphere-pod` | Riveted steel spherical deep sea observation bathysphere on a timber cradle with a thick circular brass ringed glass porthole and a top hatch with a lifting ring |

## Alignment (world sprites)

These are **world props** placed on the floor of a scene.

- Canvas: untrimmed **256×256**, transparent background
- Pivot: floor-contact centre at **(128, 216)**; every prop stands on that line to within a few pixels
- View: 3/4 view, light from the upper left, one dark outline colour for every sprite
- Palette: glowing teal and turquoise water, pale aqua glass, polished brass, copper, slate, mahogany, verdigris bronze, and riveted steel
- The kelp fronds, the valve wheel spokes, the sea star arms, and the scute rosette all run in even, ordered sets

## Display size (honest)

PNG masters are **256×256 export resolution**. Inspected at 32/48/64/96 on light and dark grounds.

| Sprite | Min recommended | Notes |
|--------|-----------------|-------|
| kelp-tank | 48px | Arched teal tank on its slate base reads at 32; the kelp fronds and the golden fish are clearer at 64 |
| jellyfish-cylinder | 48px | Blue glass column on its brass plinth reads at 32; the three jellyfish and their tentacles are clearer at 64 |
| diving-suit | 32px | Brass helmet, canvas suit, and boots read at 32; the viewport glint and the hose are clearer at 48 |
| tide-pool | 32px | Low stone basin with turquoise water reads at 32; the anemone and the sea star are clearer at 48 |
| filter-sump | 48px | Copper tank beside a glass chamber reads at 32; the gauge, the sight pipe, and the valve wheel are clearer at 64 |
| reef-display | 48px | Mahogany framed tank with its teal window reads at 32; the coral, the sea fan, and the clownfish are clearer at 64 |
| sea-turtle-statue | 32px | Verdigris turtle on its dark plinth reads at 32; the scutes and the brass plate are clearer at 48 |
| bathysphere-pod | 32px | Steel sphere on its timber cradle reads at 32; the porthole ring and the rivets are clearer at 48 |

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `sprites/` — paired editable SVG + 256×256 RGBA PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — labelled 4×2 contact sheet on a slate backdrop
