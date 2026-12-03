# Open Kit — Lighthouse Station Props

Eight world props for a coastal lighthouse and fog station: a Fresnel lens, a wick trimmer table, a life ring post, a counterweight housing, a tide gauge, a fog vent chimney, a heliograph stand, and a lightning rod. Original CC0 geometry in a warm 3/4 view with clean dark outlines and a soft contact shadow under each prop. Editable SVG + transparent 256×256 PNG pairs under `sprites/`.

## Contents

| Sprite | Function |
|--------|----------|
| `prop-light-fresnel-lens` | Faceted brass and glass Fresnel beacon lens housing with stepped concentric glowing golden aqua glass rings on a cast iron rotation pedestal |
| `prop-light-wick-trimmer-table` | Pine lamp wick trimming table with a drawer holding a brass oil lamp with a glowing glass chimney a spool of cream wick and a brass tin |
| `prop-light-life-ring-post` | Whitewashed timber coastal rescue post with a crimson cap holding a bright orange and white banded lifebuoy ring on a brass hook |
| `prop-light-counterweight-housing` | Heavy cast iron lighthouse counterweight housing with a vertical slot showing a hanging chain and a heavy iron weight under a brass pulley |
| `prop-light-tide-gauge` | Tall weathered timber coastal tide measurement post painted with alternating crimson and white horizontal depth bands on a slate footing |
| `prop-light-fog-vent-chimney` | Squat tapering stone fog house chimney vent in courses of grey slate with an arched barred vent opening and a verdigris copper cap hood |
| `prop-light-heliograph-stand` | Brass heliograph signalling mirror in a yoke on a splayed brass tripod with a sighting rod and a shutter lever |
| `prop-light-lightning-rod` | Tall verdigris copper lightning rod with three pale aqua glass insulator globes a brass spear tip and a copper cable running to a ground plate on a slate plinth |

## Alignment (world sprites)

These are **world props** placed on the floor of a scene.

- Canvas: untrimmed **256×256**, transparent background
- Pivot: floor-contact centre at **(128, 216)**; every prop stands on that line to within a few pixels
- View: 3/4 view, light from the upper left, one dark outline colour for every sprite
- Palette: crisp whitewash and crimson stripes, verdigris copper, weathered slate and pine, pale aqua prism glass, and polished brass
- The lens rings are concentric, the ring bands sit at even angled steps, the depth bands run horizontally, and the rod globes sit in an even vertical row

## Display size (honest)

PNG masters are **256×256 export resolution**. Inspected at 32/48/64/96 on light and dark grounds.

| Sprite | Min recommended | Notes |
|--------|-----------------|-------|
| fresnel-lens | 32px | Golden-aqua bullseye in its brass housing reads at 32; the glass rings and the verdigris dome are clearer at 48 |
| wick-trimmer-table | 48px | Pine table with its glowing lamp reads at 32; the wick spool and the brass tin are clearer at 64 |
| life-ring-post | 32px | Orange and white ring on the whitewashed post reads at 32; the brass hook is clearer at 48 |
| counterweight-housing | 48px | Tall iron case with its brass pulley reads at 32; the slot, the chain, and the weight are clearer at 64 |
| tide-gauge | 32px | Crimson and white banded post reads at 32; the cap and the footing are clearer at 48 |
| fog-vent-chimney | 32px | Slate tower under its verdigris hood reads at 32; the stone courses and the vent bars are clearer at 48 |
| heliograph-stand | 32px | Round aqua mirror on its brass tripod reads at 32; the sighting rod and the lever are clearer at 48 |
| lightning-rod | 48px | Slender verdigris rod with its glass globes reads at 32; the cable and the ground plate are clearer at 64 |

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Layout

- `sprites/` — paired editable SVG + 256×256 RGBA PNG (one copy each)
- `sheet/CONTACT_SHEET.png` — labelled 4×2 contact sheet on a slate backdrop
