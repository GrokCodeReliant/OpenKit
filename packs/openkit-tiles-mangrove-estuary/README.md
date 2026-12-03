# Open Kit — Mangrove Estuary Tileset

A warm tropical mangrove delta in twelve overhead tiles: glistening fiddler ooze with a rounded sandbar-lipped corner, packed oyster cultch, a crushed-oyster cockle sandbar, silvered driftwood duckboards, a rhizophore bulwark of arching prop-roots, a stilt-root fringe over brackish water, two-tier levee berms, a brackish slough, an ebb pocket, a pneumatophore knoll, and a driftwood stilt jetty. All of it is original CC0 vector work drawn in flat colour, and `tiles/` pairs every PNG with an editable SVG twin. The delta palette: cocoa-grey ooze, olive-emerald mangrove leaves, pale tan prop-roots, seafoam-teal brackish water, buff crushed-oyster sand, silver-brown driftwood, and tawny reeds.

## Contents

| Tile | Function |
|------|----------|
| `tile-estuary-fiddler-ooze` | Seamless glistening cocoa-grey estuarine ooze flat dotted with fiddler-crab burrows and their pellet spoil, thin water-sheen films, and pale shell flecks |
| `tile-estuary-oyster-cultch` | Seamless packed clumps of silvery-slate oysters with layered growth bands and pearly nacre, set in khaki estuarine sand |
| `tile-estuary-cockle-sandbar` | Seamless pale buff crushed-oyster sandbar with gentle ebb ripple ridges and scattered tan cockle fragments |
| `tile-estuary-silvered-duckboard` | Seamless weathered silver-brown driftwood duckboards, long and short, staggered in running-bond rows and showing grain lines and nail heads, laid over dark ooze |
| `tile-estuary-rhizophore-bulwark` | Seamless tiered rhizophore bulwark: staggered blocks of dark root-bank mud, each faced with side-by-side pale tan arching prop-roots under an olive-emerald leaf trim |
| `tile-estuary-stiltroot-fringe` | Olive-emerald mangrove foliage over a cocoa-grey ooze bank, with pale tan stilt-roots arching down into brackish seafoam-teal water that meets the brackish-slough colour at the bottom edge; transparent top edge; repeats along the horizontal axis |
| `tile-estuary-levee-berms` | Seamless two-tier estuary levee: compacted ooze berm tops edged with tawny reed tufts above staggered driftwood revetment boards |
| `tile-estuary-brackish-slough` | Seamless translucent seafoam-teal and olive brackish water with sunlit ripple lines, floating glossy mangrove leaves, and bright glints |
| `tile-estuary-ooze-corner` | Rounded transparent top-left fiddler-ooze corner trimmed with a crushed-oyster sandbar lip and tiny shell bits; the right and bottom edges carry the fiddler-ooze pattern |
| `tile-estuary-ebb-pocket` | Top-down shimmering brackish ebb pocket with soft shimmer lines, ringed by darker wet ooze and pale shell clumps, on a transparent ground; a ground overlay |
| `tile-estuary-pneumatophore-knoll` | Top-down ooze hummock bristling with upright blunt pencil-like pneumatophores standing in parallel, with glossy mangrove leaf sprays, on a transparent ground; a ground overlay |
| `tile-estuary-stilt-jetty` | Weathered driftwood jetty boards laid over two long stringer beams, spanning brackish teal water between cocoa-grey ooze banks, with stilt pilings and ripple halos; transparent top and bottom rows; repeats along the horizontal axis |

## Estuary map notes

One tile covers one 256×256 map square.

- The ooze flat, the oyster cultch, the sandbar, the duckboards, the bulwark, the levee berms, and the slough wrap horizontally and vertically; burrows, oysters, ripple ridges, boards, prop-roots, reeds, and floating leaves that touch one side reappear on the far side
- Duckboards, bulwark blocks, and levee boards stagger their joints by 20px or more from one row to the next, and the last row also staggers against the first
- The stilt-root fringe wraps horizontally and finishes in the brackish-slough colour, so a fringe row lines up above a run of slough water
- The stilt jetty wraps horizontally over open water and leaves its first and last pixel rows empty, ready to drop onto any estuary row
- The ooze corner carries the fiddler-ooze pattern along its right and bottom sides and joins an ooze flat pixel for pixel
- The ebb pocket and the pneumatophore knoll keep empty alpha around their outlines, ready to rest on any estuary ground

| Tile | Wrap |
|------|------|
| fiddler-ooze | Wraps horizontally and vertically |
| oyster-cultch | Wraps horizontally and vertically |
| cockle-sandbar | Wraps horizontally and vertically |
| silvered-duckboard | Wraps horizontally and vertically |
| rhizophore-bulwark | Wraps horizontally and vertically |
| stiltroot-fringe | Wraps horizontally |
| levee-berms | Wraps horizontally and vertically |
| brackish-slough | Wraps horizontally and vertically |
| ooze-corner | Estuary corner; its right and bottom edges equal the fiddler-ooze tile pixel for pixel |
| ebb-pocket | Overlay; rests on fiddler ooze, oyster cultch, or the cockle sandbar |
| pneumatophore-knoll | Overlay; rests on fiddler ooze, oyster cultch, or the cockle sandbar |
| stilt-jetty | Wraps horizontally |

`sheet/SEAM_PREVIEW.png` lays fiddler-ooze, oyster-cultch, silvered-duckboard, and brackish-slough out as 3×3 repeats.

## Display size (honest)

The PNG masters export at **256×256**; in play they usually display at 32–64px. Reviewed at 32 and 64px over a slate backdrop; at 64px each of the twelve reads plainly. At 32px the fiddler ooze reads as speckled cocoa-grey, the oyster cultch as grey clumps on khaki, the cockle sandbar as rippled cream, the duckboards as silver boards in staggered rows, the rhizophore bulwark as tan arches inside dark blocks, the levee berms as brown berm bands over grey boards, and the brackish slough as soft seafoam teal; the ebb pocket and the pneumatophore knoll keep clear outlines on slate.

## License

CC0 1.0 Universal — see `LICENSE`. Credits: see `CREDITS.md`.

## Files

- `tiles/` — editable SVG plus 256×256 PNG for each estuary tile
- `sheet/CONTACT_SHEET.png` — the twelve estuary tiles at full 256px, labeled, four wide and three tall
- `sheet/SEAM_PREVIEW.png` — 3×3 estuary wrap test
