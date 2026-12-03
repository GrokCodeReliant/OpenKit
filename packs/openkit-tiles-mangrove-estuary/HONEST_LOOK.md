# Honest look — mangrove estuary tiles (256 export, reviewed at 32 and 64 over slate)

Reviewed the labeled estuary sheet at full 256px, a downscaled strip at 32px and 64px, and the 3×3 estuary wrap.

## Results

| Tile | Reads at 32? | Notes |
|------|----------------|-------|
| fiddler-ooze | Yes | The speckled cocoa-grey holds at 32. The burrow spoil and the water-sheen films sharpen at 64. |
| oyster-cultch | Yes | The grey clumps on khaki hold at 32. The growth bands and the pearly nacre sharpen at 64. |
| cockle-sandbar | Yes | The rippled cream holds at 32. The tan cockle fragments sharpen at 64. |
| silvered-duckboard | Yes | At 32 the silver boards in staggered rows stay legible. The grain lines and the nail heads sharpen at 64. |
| rhizophore-bulwark | Yes | At 32 the tan arches inside dark blocks stay legible. The leaf trim and the root highlights sharpen at 64. |
| stiltroot-fringe | Yes | At 32 the green foliage band above teal water stays legible under an empty top. The individual stilt-roots sharpen at 64. |
| levee-berms | Yes | At 32 the brown berm bands over grey boards read as a pair of levels. The reed tufts sharpen at 64. |
| brackish-slough | Yes | The soft seafoam teal holds at 32. The floating leaves and the ripple lines sharpen at 64. |
| ooze-corner | Partly | At 64 the curved empty corner and its cream sandbar lip read well; at 32 the ooze pattern blends into the fiddler-ooze tile while the lip stays visible. |
| ebb-pocket | Yes | At 32 the teal pocket inside a dark ooze ring stands out on slate. The shimmer lines and the shell clumps sharpen at 64. |
| pneumatophore-knoll | Partly | At 32 the brown hummock stands out on slate, and the breathing roots read as a fine tan stipple. The upright pencils and the leaf sprays sharpen at 64. |
| stilt-jetty | Yes | At 32 the silver board strip over teal stays legible. The stringer beams and the pilings sharpen at 64. |

## Estuary wrap

Burrows, oysters, duckboards, and slough ripples run on unbroken over each join of the 3×3 preview, and half-tile offset views of each wrapping tile line up as well. The seam measure sets each wrap joint against the joints inside that same tile; the strongest wrap joint comes to 1.05× the interior joint at the 90th percentile. At 256px the burrow scatter, the oyster clumps, the board layout, and the floating leaves recur once per square, so mixing estuary tiles over a map keeps the rhythm loose.

## Further notes

Coverage, alpha, corner, margin, and CairoSVG rerender gates all passed (rerender maxdiff 0). The ooze corner's right and bottom edges equal the fiddler-ooze tile with maxdiff 0. The stilt-root fringe's bottom row lands a hair away from the brackish-slough colour, giving the two rows a soft, even join.

