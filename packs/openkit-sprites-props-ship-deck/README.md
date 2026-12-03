# Open Kit — Ship Deck Props

Eight world props for the weather deck of a sailing ship: a galley cookstove, a cannon, a rope capstan, a pinrail, a bow rail, a cargo hatch, a binnacle, and a fire bucket with a deck swab. Original CC0 geometry in a warm 3/4 view with clean dark outlines and a soft contact shadow under each prop. Editable SVG + transparent 256×256 PNG pairs under `sprites/`.

## Contents

| Sprite | Function |
|--------|----------|
| `prop-deck-galley-cookstove` | Black iron galley cookstove with a glowing firebox door, a brass kettle on its top plate and a tall chimney pipe |
| `prop-deck-cannon` | Black iron deck cannon on a wooden truck carriage with solid disc wheels and a small stack of three round shot |
| `prop-deck-rope-capstan` | Drum shaped wooden capstan with parallel vertical whelps and a few coils of tarred hemp rope |
| `prop-deck-pinrail` | Short belaying pinrail plank on timber stanchions holding a row of parallel upright turned belaying pins each with a hanging rope coil |
| `prop-deck-bow-rail` | Curved bow rail of turned pine balusters between a teak top rail and a deck sill with two brass capped corner posts |
| `prop-deck-cargo-hatch` | Raised square deck hatch coaming with parallel pine slats and two brass ring pulls |
| `prop-deck-binnacle` | Turned teak binnacle stand with a domed brass compass housing and two round side spheres |
| `prop-deck-fire-bucket` | Navy painted leather fire bucket with an ochre band beside an upright rope deck swab |

## Alignment (world sprites)

These are **world props** placed on the floor of a scene.

- Canvas: untrimmed **256×256**, transparent background
- Pivot: floor-contact centre at **(128, 216)**; every prop stands on that line to within a few pixels
- View: 3/4 view, light from the upper left, one dark outline colour for every sprite
- Palette: weathered teak and pine deck wood, tarred hemp rope, burnished brass, black iron, sailcloth cream, and navy and ochre paint
- The capstan carries parallel vertical whelps, the pinrail carries a row of parallel upright pins, the cargo hatch carries parallel slats, and the bow rail carries parallel balusters

## Display size (honest)

PNG masters are **256×256 export resolution**. Inspected at 32/48/64/96 on light and dark grounds.

| Sprite | Min recommended | Notes |
|--------|-----------------|-------|
| galley-cookstove | 32px | Black stove with its glowing door and tall chimney reads at 32; the grate bars and the kettle are clearer at 48 |
| cannon | 32px | Long iron barrel on its wooden carriage reads at 32; the bands and the round shot are clearer at 48 |
| rope-capstan | 48px | Drum with its rope wraps reads at 32; the whelps and the deck coil are clearer at 64 |
| pinrail | 48px | Plank on its stanchions with a row of pins reads at 32; the hanging rope coils are clearer at 64 |
| bow-rail | 32px | Arched top rail over its balusters reads at 32; the turned swells and the brass caps are clearer at 48 |
| cargo-hatch | 32px | Square coaming with its slatted cover reads at 32; the brass ring pulls are clearer at 48 |
| binnacle | 32px | Teak stand with the brass housing and two spheres reads at 32; the compass window is clearer at 48 |
| fire-bucket | 32px | Navy bucket with its ochre band and the upright swab read at 32; the rope handle and the strands are clearer at 48 |

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `sprites/` — paired editable SVG + 256×256 RGBA PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — labelled 4×2 contact sheet on a slate backdrop
