# Open Kit — Dungeon Crypt Props

Eight world props for a dungeon and stone crypt: a sarcophagus, a portcullis, a wall torch, a cracked pillar, a bone ossuary, a treasure chest, a lever pedestal, and a spiral obelisk. Original CC0 geometry in a warm 3/4 view with clean dark outlines and a soft contact shadow under each prop. Editable SVG + transparent 256×256 PNG pairs under `sprites/`.

## Contents

| Sprite | Function |
|--------|----------|
| `prop-crypt-stone-sarcophagus` | Carved grey limestone stepped tomb chest with a beveled stone lid and a raised six petal rosette medallion on the front panel turned slightly off axis |
| `prop-crypt-iron-portcullis` | Arched grey dungeon stone doorway frame enclosing parallel vertical iron bars over a deep charcoal archway opening |
| `prop-crypt-wall-torch` | Heavy wrought iron dungeon torch stand holding a wooden torch topped with a bright orange gold flame and a soft warm glow halo |
| `prop-crypt-cracked-pillar` | Weathered fluted dungeon stone column with a riveted dark iron collar band, a mossy base plinth and a broken slanted top edge |
| `prop-crypt-bone-ossuary` | Stylized cartoon pile of smooth ivory bones arranged side by side in parallel beneath a clean stylized dungeon skull resting on a mossy stone slab |
| `prop-crypt-treasure-chest` | Iron banded dark oak dungeon treasure chest with a curved riveted lid slightly ajar, a brass front clasp and gleaming gold coins peeking out |
| `prop-crypt-lever-pedestal` | Chunky bevelled grey stone dungeon mechanism plinth topped with a tilted iron floor lever handle and a small brass side dial |
| `prop-crypt-spiral-obelisk` | Tapered mossy slate dungeon monolith carved with glowing cyan concentric circular rings on the front face |

## Alignment (world sprites)

These are **world props** placed on the floor of a scene.

- Canvas: untrimmed **256×256**, transparent background
- Pivot: floor-contact centre at **(128, 216)**; every prop stands on that line to within a few pixels
- View: 3/4 view, light from the upper left, one dark outline colour for every sprite
- Palette: slate-grey carved limestone, deep charcoal shadow, rusted iron, warm oak, burnished brass and gold, blazing orange torch flame, and glowing cyan arcane stone
- The portcullis carries parallel vertical bars, the ossuary bones lie side by side in parallel, the sarcophagus rosette carries six petals turned off axis, and the obelisk carries concentric cyan circles

## Display size (honest)

PNG masters are **256×256 export resolution**. Inspected at 32/48/64/96 on light and dark grounds.

| Sprite | Min recommended | Notes |
|--------|-----------------|-------|
| stone-sarcophagus | 32px | Stepped stone tomb chest reads at 32; the rosette and the moss are clearer at 48 |
| iron-portcullis | 32px | Stone arch with its dark opening reads at 32; the individual bars are clearer at 48 |
| wall-torch | 32px | Bright flame on its iron stand reads at 32; the stand details are clearer at 48 |
| cracked-pillar | 32px | Broken column on its plinth reads at 32; the flutes and the collar rivets are clearer at 48 |
| bone-ossuary | 48px | Skull above the parallel bones reads at 32; the bone ends and the moss are clearer at 64 |
| treasure-chest | 32px | Dark oak chest with its open lid and gold coins reads at 32; the clasp and the rivets are clearer at 48 |
| lever-pedestal | 32px | Stone plinth with the tilted lever reads at 32; the brass dial is clearer at 48 |
| spiral-obelisk | 32px | Tall slate monolith with the glowing rings reads at 32; the moss and the cracks are clearer at 48 |

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `sprites/` — paired editable SVG + 256×256 RGBA PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — labelled 4×2 contact sheet on a slate backdrop
