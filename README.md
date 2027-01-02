# Terrain

Any image becomes a landscape. Drop an image in, each pixel's luminance
becomes a tile height, rendered as a scrollable isometric terrain — quads
filled with height-banded colour and shaded by a set of lights (plus an
ambient fill), with a sun you can drive manually or by the day cycle.

## What it is

A single self-contained HTML page (`index.html`) — vanilla JS + Canvas 2D,
no dependencies, no server of its own.

Image pipeline:

- Luminosity: Rec. 709 (`0.2126R + 0.7152G + 0.0722B`)
- Image drawn into an (N+1)×(N+1) grid, normalised to [min, max] → [0, 1]
- 2:1 isometric projection, camera centred on the terrain, per-frame
  viewport culling in grid space
- 8 height colour bands (dark teal → straw); quads filled in the band colour
  (submerged bands take a depth-graded blue), boundary stroked straw
- the map is a solid isometric block: the two near edges (i = N, j = N) render
  as cliff walls dropping from the surface to a flat bedrock base at the
  lowest terrain level (the far edges face away and are occluded, not drawn);
  the walls are clipped against the water plane (see **Water**)
- lighting: per-quad normals × a superposition of the ambient and every light
  (see **Lighting**)
- optional per-tile bitmap textures drawn over the shaded fill (see
  **Textures**)

## Interaction

| Input | Action |
|---|---|
| click | place the selected object on the tile under the cursor — or, if the tile already has an object, select it (the erase tool still erases on click) |
| click (inspect tool) | two-stage: on a tile holding an object the first click selects the object, the second click steps down to the tile (an empty tile selects directly); opens the tile dialog (position, height, water, objects on the tile, incoming walkers) — read-only, never places or erases |
| right-click | erase the object on that tile |
| Escape | close the object properties dialog (deselect); while in move mode, cancel the move (restore the object to its pre-pick position); while in tile-select mode ("move to..."), cancel the selection |
| move (from the object dialog) | enter move mode: the object follows the cursor; click to drop it, Esc to cancel |
| move to... (from the object dialog, walkers only) | enter tile-select mode: the next canvas click sets the walker to **toward** locomotion with the clicked tile as target; click again or Esc cancels |
| drag | pan (grab semantics — terrain follows the cursor); with a terrain tool active, drag draws the lasso outline instead; **while an object is tracked, panning is disabled** (the camera stays locked on it) |
| wheel | zoom, anchored on the cursor; while an object is tracked, zoom is scale-only (about the tracked object) |
| two-finger pinch | zoom (scale-only while tracking) |
| arrow keys | pan (disabled while tracking) |
| R / space | reset view |

Images: drag & drop or paste. A procedural demo terrain renders by default,
so the page is never empty.

## Map rotation

The map can be rotated so that any of the four cardinals (N, E, S, W) sits at
the top-right edge, with **north (N) as the default**. Rotation is a rotation
of the *world* before the fixed isometric projection — every piece of data
(the heightmap, biomes, textures, objects, zones, walkers) stays in the fixed
storage frame, and the camera pan keeps operating in that frame. WASD keys are
the exception: they are screen-relative (resolved against the current rotation),
so W/A/S/D keep a fixed screen direction at every orientation (see [Walker
locomotion](#walker-locomotion)). Rotating never mutates the terrain or any
stored position; it only changes how the fixed data is drawn. Because the height offset is applied to
the (un-rotated) vertical axis after the turn, the diamond keeps its shape and
cliffs and slopes stay vertical in every orientation — it reads as a camera
turn, not a screen-space stretch.

The base 2:1 isometric projection maps grid coordinates (i, j) at height h to
screen space. The rotation first re-expresses the world tile (i, j) as a
display tile (di, dj) — a rigid 90° turn of the grid that permutes and flips
the axes:

| rotation | top-right edge | (di, dj) |
|---|---|---|
| 0 (N) | N (j = 0) | (i, j) |
| 1 (E) | E (i = N) | (j, N − i) |
| 2 (S) | S (j = N) | (N − i, N − j) |
| 3 (W) | W (i = 0) | (N − j, i) |

The fixed projection is then applied to the display coordinates, with the
height offset on the vertical axis only (camera at (camX, camY), cell size C):

```
sx = (di − dj) * C − camX
sy = (di + dj) * (C / 2) − h * hs − camY
```

What follows the map on screen: every quad, cliff wall, object (cube, marker,
walker, vegetation, mineral), zone overlay, field gradient/Hessian arrow, and
the selected object/tile outline — each is re-projected at its rotated tile
position
and keeps its isometric appearance, so the whole scene turns as one.

What stays in the storage frame: the heightmap data, biome assignments,
textures, the (i, j) position of every object/zone, walker toward-target
locomotion (grid coordinates), and the camera pan (world frame). WASD keys are
the one exception — they are screen-relative, resolved against the current
rotation, so W/A/S/D keep a fixed screen direction at every orientation (see
[Walker locomotion](#walker-locomotion)). Picking is rotation-aware — `gridPos` inverts the current rotation, so
a click always places on the tile under the cursor regardless of orientation.

The control is the **rotation** select (N / E / S / W) in the **render** dialog
(see [Dialog panels](#dialog-panels)). It is persisted in the scene
(`mapRotation`) and restored on load — older saves that predate it fall back to
north. It is exported as `setMapRotation` (see [Test hooks](#test-hooks)).

The default (north) rendering is byte-identical to the pre-rotation code: at
rotation 0 the projection keeps the original float operation order, so the
existing e2e suites pass unchanged.

## Objects

Five wireframe object types — cube, marker, walker, vegetation, mineral —
placed on tiles via the tool buttons in the **plop** dialog (click to place,
right-click or the erase tool to remove). *Tree* is no longer placeable but
old saves
containing trees still load and render. An object sits on the tile's actual top face (average of
the four corner heights), so it follows the terrain. Picking uses the nearest
top-face centre within an acceptance radius, so it stays accurate on sloped
ground.

**Multi-tile plops**: the size slider (1–8, default 1) sets the object's
footprint in tiles (square). Placing a size-`n` object centres an `n`×`n`
block on the clicked tile (clamped to the map edge) and flattens that block to
the height under the cursor, so the object sits on a flat plateau — it reuses
the flatten tool's machinery, so a plop is reversible with undo. A size-1
object is a single tile and is not flattened (unchanged from before). The
object is drawn at the footprint's centre, scaled by the footprint size.
Erasing (right-click or the erase tool) removes the whole object whose
footprint contains the clicked tile. Objects persist in the scene (see
[Scene persistence](#scene-persistence)); the plop dialog's **clear all** button
(or `clearObjects()`) removes them all. Old saved objects (no size) load as size 1.

**Sub-tile placement**: each tile is divided into a 3×3 subgrid, and plop-able
objects can be centred on any of the 9 sub-tiles. The footprint stays a
grid-aligned size×size block with top-left `(i, j)`, but the position within
the footprint is offset by `(si−1)/3`, `(sj−1)/3` tiles, where `si`, `sj` ∈
{0,1,2} are stored on the object (default 1, the centre sub-tile — old saves
load unchanged). A click places the object on the sub-tile under the cursor,
picked via the height-aware inverse projection (`gridPos`), so a click on a
sub-tile's centre picks that sub-tile even on sloped ground; in move mode the
object follows the cursor at sub-tile resolution, and cancelling restores the
pre-pick `si`/`sj`. The subgrid lines are not drawn by default — the render
dialog's **show subgrid** checkbox toggles them (faint straw lines at the 1/3
and 2/3 positions of each tile, height-aware).

**Point lights**: each plop-able object (cube, marker, walker, vegetation,
mineral) can emit a point
light — toggle it in the object dialog with the **emit light** checkbox, then
set its colour, luminosity (0–2) and range (0–8 tiles) in the rows that appear
while the light is on. The light sits at the object's centre, lifted 0.3 tiles
above the terrain so it reaches its neighbours, and falls off linearly with
distance: `intensity × (1 − d/range) × max(0, n·L)`, superposed on the
directional lights. It lights land and bathymetric water, but not the flat
water surface (which stays one colour). Lights are off by default and persist
with the object.

**Field sources**: each plop-able object (cube, marker, walker, vegetation,
mineral) can be coupled
to a field as a signed source or sink — pick the field in the object dialog
(— none — or the field list), then set the strength (−2 to 2, positive =
source, negative = sink), the range (0 to 16 tiles) and the falloff
(constant / linear / inverse / inverse square) in the rows that appear while
it is coupled. The source position is the object's footprint centre, so the
source moves with the object and is removed when the object is erased; the
fields dialog decides what a field does, never where its sources are. The
coupling persists with the object.

**Type system**: every plop-able object (cube, marker, walker, vegetation)
carries a four-tier type — a required **primary** plus optional
**secondary**, **tertiary** and **quaternary** tiers. The types are
*classification only*: they change nothing about rendering or behavior. The
allowed values at each tier are defined in the separate data file
[`types.json`](types.json), whose structure is a nested tree: each primary node
lists its secondary children, each secondary lists its tertiary children, and
each tertiary lists its quaternary values. The hierarchy is enforced by that
structure — a secondary type is only available under its primary, a tertiary
only under its primary + secondary, and so on, so an object of primary type
*x* can only take secondary types belonging to *x*. Defaults are
**primary = GENERIC**, and **UNDEFINED** for the other three tiers. The file is
loaded with `fetch('types.json')`; if the fetch fails (e.g. the page opened
directly via `file://`) a built-in default identical to the committed file is
used, so the page stays self-contained. Changing a tier in the object dialog
re-validates the tiers below it against the hierarchy — a value that is no
longer available under the new choice is reset to that tier's default (or the
first available value), never to a value that does not exist under its parents.
Old saves whose objects predate the type system (no `types` field) migrate to
the defaults on load. The types persist with the object in the scene. The
object dialog shows the four tiers as cascading selects (shown only for
plop-able objects; the tree is not plop-able so it never shows one).
The non-GENERIC primaries are `LANDSCAPING`, with two secondaries
(`VEGETATION` and `MINERAL`), and `LUDIC`, with one secondary (`MARKER`).
`LUDIC` is the extra-diegetic category: objects that exist in the scene but do
not belong to its fiction — for now just the marker, which is classified
`LUDIC` → `MARKER` → `UNDEFINED` → `UNDEFINED` on placement. Vegetation is classified as `LANDSCAPING` →
`VEGETATION`, and its tertiary is derived from plop size by
`vegetationTertiaryBySize` — size 1 = HERB, sizes 2–5 = SHRUB, sizes 6–8 =
TREE (quaternary is always UNDEFINED). Both the plop path and the biome
auto-placement path use the same mapping, so biome vegetation (scrubland =
size 2 → SHRUB, forest = size 7 → TREE) carries exactly the type a user would
assign by hand at the same size. In the plop dialog the three vegetation
leaves are size presets (herb = 1, shrub = 3, tree = 8); clicking one selects
the vegetation tool and moves the size slider to that tier's canonical size,
and the size slider in turn re-highlights the matching leaf. Mineral is a
plop-able branch: `LANDSCAPING` → `MINERAL` →
`COBBLE`/`BOULDER`/`CAIRN` (each with quaternary UNDEFINED or GENERIC). Its
tertiary is derived from plop size by `mineralTertiaryBySize` — size 1 =
COBBLE, sizes 2–5 = BOULDER, sizes 6–8 = CAIRN (quaternary is always
UNDEFINED). In the plop dialog the three mineral leaves are size presets
(cobble = 1, boulder = 3, cairn = 8); clicking one selects the mineral tool and
moves the size slider to that tier's canonical size, and the size slider in
turn re-highlights the matching leaf. Mineral is hand-placed only (no biome
auto-placement) and carries no per-object shape properties beyond the
size-derived dimensions (see [Mineral](#mineral)).

**Tile context**: the object dialog also reports the tile the object sits in,
read off the tile(s) — water status (wet/land against the water datum), the
texture class(es) across the footprint (or — if none), the field value at the
object's position for each field (or — if there are no fields), the land
colour the anchor tile currently renders, shown as its illumination (a hex
colour and a matching swatch), and the age since it was placed (a `placedAt`
timestamp that persists with the object). Each row is refreshed every frame
while the object is selected, so the dialog stays in step with the terrain as
it changes.

## Fields

A field is a per-cell tensor built from signed **sources** and **sinks**
(modeling flow / aura / air / mana). Each field has a rank:

- **rank 0 — scalar (potential)**: every cell gets the superposition of its
  sources' contributions, each `strength` shaped by the source's falloff and
  cut off at the strict `d < range` bound (d = Euclidean distance in tiles
  from the source centre):
  - `constant` — flat at `strength` out to the range
  - `linear` — `strength × (1 − d/range)` (the original triangle)
  - `inverse` — `strength × (0.5 / d)`, normalised to `strength` at the
    source's own tile (d clamped to 0.5)
  - `inverse-square` — `strength × (0.5 / d)²`, the same normalisation
  - `inverse` is the default (the linear triangle is kept for the old look).
  Positive strength is a source, negative is a sink. Rendered as a per-cell
  tint over the band colour: warm (`[0.95, 0.35, 0.35]`) for positive values,
  cool (`[0.3, 0.45, 0.95]`) for negative, strength scaled by the field's
  maximum absolute value.
- **rank 1 — vector (gradient)**: the central-difference gradient of the
  potential. Rendered as arrows (the gradient projected to the same isometric
  transform as the terrain, length auto-scaled so the strongest arrow is 14
  px) or as level sets (contours at 25 / 50 / 75 % of the range, marching
  squares, drawn in straw).
- **rank 2 — tensor (Hessian)**: the second central differences. Rendered as
  unit squares (each tile's `[[xx, xy], [xy, yy]]` as a linear map on the unit
  square, the largest 16 px) or as level sets, the same way as rank 1.

One set of sources feeds all three ranks. The field overlay is drawn after
the terrain fill and before objects; the default render (no field selected)
is unchanged. The **fields** dialog (opened from the bottom menu bar) lists
the fields and sets the rank and the render mode — it does not hold the
sources: each plop-able object carries its own source (see
[Objects](#objects)), so a field's sources are exactly the objects coupled to
it. Fields and the selected field persist in the scene (see
[Scene persistence](#scene-persistence)) and are restored on load.

## Terrain manipulation

Four terrain tools — **flatten**, **raise**, **lower**, **smooth** — shape the
terrain itself (the **edit** dialog). All four are **lasso-driven**: click and
drag to draw a closed
outline; the enclosed area is the region of effect (there is no brush radius).
Points are captured at ≥0.25 tile spacing and the lasso commits on release
when it has ≥3 points. The affected vertices are the grid vertices strictly
inside the outline (a vertex lying exactly on an edge resolves outside, so the
region is deterministic).

- **flatten** — the target height is captured from the terrain point under the
  cursor at stroke start, then every vertex in the lasso is set to that height
  — a flat plateau.
- **raise** — every vertex in the lasso is raised by the *amount*: `H = min(1, H + amount)`.
- **lower** — every vertex in the lasso is lowered by the *amount*: `H = max(0, H - amount)`.
- **smooth** — one pass of 4-neighbour averaging over a snapshot of the lasso
  vertices (neighbours only, no self term), softening the region.

The **amount** slider (0.05–1, step 0.05, default 0.2) controls raise/lower.
The lasso centre is height-aware: `gridPos` solves the projection by a damped
fixed point with backoff, because the vertical lift (`h * hs`) shifts the
`(i+j)` coordinate by up to `hs/(C/2)` tiles — independent of zoom, since the
screen offset `h * hs * scale` is divided by `(C/2) * scale` in the inverse —
and the map slope `k*dh/ds` can exceed 1 on steep terrain (a plain fixed point
then diverges and undershoots, landing above the cursor). So the outline lands
on the tiles actually under the cursor (on flat ground the two coincide). Each committed lasso pushes one undo
entry; the **undo** button restores the height map (stack of up to 20
snapshots, cleared when the source image or resolution changes). Multi-tile
plops use a rectangular flatten (`flattenRect`): placing a size-`n` object
levels its `n`×`n` footprint to the cursor height (see Objects).

## Heightmap generation

The demo terrain is generated by fractal Brownian motion (fBm) — value noise
summed across octaves. The base is a deterministic value-noise field (a
`mulberry32` PRNG seeded by **seed**), and each octave is scaled by
*persistence* (amplitude decay) with its cell size divided by *lacunarity*
(frequency multiplier); the sum is normalised to [0, 1]. The three fBm
parameters are non-live generation controls in the **terrain** dialog:

- **octaves** (1–8, default 3) — how many noise layers are summed.
- **persistence** (0–1, default 0.5) — the amplitude ratio between consecutive
  octaves.
- **lacunarity** (1–4, step 0.5, default 2) — the frequency multiplier between
  octaves.

**Edge constraints** — each of the four compass edges (N/E/S/W) is set to
*all water*, *all land*, or *freeform* (the default). The constraint is applied
to the normalised [0, 1] heightmap — the same space the water datum lives in: a
*water* edge blends toward 0 with a smooth falloff (smoothstep) from the edge
out to the **edge radius** (a fraction of the map, 0.1–0.75, default 0.35),
using the distance to the edge in tiles (N is `j`, E is `N−i`, S is `N−j`, W is
`i`). A *land* edge only removes water from its region: if no vertex within the
edge radius sits below the datum, the side is passed through untouched; if there
is water, only the submerged vertices within the radius are raised to just
above the datum (the datum plus 0.01 of scaled height), so the side is
guaranteed land while the dry relief is left exactly as the terrain generated it.
*freeform* is untouched. The four edges are applied sequentially N → E → S → W,
with the water-edge blends before the land-edge raises.

**River** — an optional always-wet channel along the straight line between an
**enter** point and an **exit** point, each on one of the four compass edges
(N/E/S/W). Each end sits at an offset along its edge — the **enter offset** and
**exit offset** (fractions 0–1, default 0.5 = the middle of the edge). The bed
is kept just below the water datum so the channel always reads as water (in
normalised space the bed is `water / heightScale − 0.05`), the **width** (in
tiles, 1–20, default 4) sets the channel width, and the **depth** (normalised
units, 0–1, default 0.5) carves the valley. The cross-section is shaped by the
**valley slope** (0–1, default 1): the fall-off from the centreline to the
edge is `fall = (1 − t)^valleySlope` where `t = d / halfW` (0 at the
centreline, 1 at the edge) — 1 is a sharp V (linear walls, `fall = 1 − t`),
0 a flat-bottomed channel (full depth across the whole width). Only the inner
half of the width (fall > 0.5) is clamped to the bed, so a V river leaves its
outer bank to blend into the surrounding terrain while a flat bottom wets the
whole channel. The **slope** (0–1, default 0.25) drops the bed longitudinally
along the channel — the enter end (t = 0) is at the full bed depth and the
exit end (t = 1) at `bed × (1 − slope)` — so the channel reads as a valley
(the exit end deepest, the channel always wet).

The demo-noise pipeline for **new terrain** is: fBm → normalise → edge
constraints → river → height scale → biome assignment. Edge constraints and the
river apply to the demo noise only — an image-based terrain (`resample`) is
untouched by them. All of these parameters are non-live: they record on slider
change and are applied when **new terrain** is pressed. Because the water datum
is an absolute level in the scaled height units, the land edge's water check and
raise are computed against `water / heightScale` in normalised space (the same
value the river uses for its bed), so a *land* edge is guaranteed dry at any
height scale — the raised vertices end up 0.01 above the datum in the scaled
height units.

## Water

A single datum level (the **water** slider, 0–1, step 0.01, default 0.5) is a
flat horizontal plane over the whole surface: each quad is clipped against it,
so whatever part of the terrain sits below the plane renders as water and
whatever part sits above renders as land. That is what makes the waterline cut
straight across coastal quads partway up (Transport Tycoon style) instead of
colouring whole quads by their average height. The water surface itself is
flat: the submerged part is projected at water level, not at terrain height,
so the water never follows the terrain slope and the waterline reads straight
along every map edge — including the far edges, which have no wall to lift.
Land keeps the existing
height-banded colour (dark green → straw); the submerged part gets a
depth-graded blue (deeper bands darker navy, bands near the waterline lighter
teal), blended toward a single flat surface colour by the water opacity
slider (1 = flat, the default). The outer boundary is stroked the same way —
straw where it's land, teal where it's submerged. Moving the slider only
records the level (and updates the label): the datum is fixed at generation,
like the other terrain-dialog sliders, so the water surface, biomes and
habitat follow only when **new terrain** is pressed. The API path
(`setWater`) sets the live datum for habitat and the tile dialog, without a
re-render.

Land quads are stroked in their own colour at line width 2 before the fill
(overdrawing 1 px past every edge): because quads are drawn far-to-near, each
quad's stroke seals the anti-aliased edge of the quad behind it, so with
gridlines off the quads are completely flush — no faint dark line between
them. The overdraw is the quad's own colour, so it is invisible against a
same-colour neighbour and only shifts the map silhouette by ~1 px. Water
polygons (and the submerged part of the cliff walls) are filled *without* the
stroke: drawn after the land, their un-stroked fill edge is what defines the
visible waterline, so the waterline stays exactly on its geometric chord (no
shift) while the land stroke still seals the land/water boundary. `fillPoly`
skips zero-area (degenerate) polygons — a shoelace-area check (`|area| <
1e-3` returns early) — because fully-submerged wall segments have a degenerate
`above` polygon, and stroking it in rock colour at line width 2 would leak a
faint line onto the flat water surface.

When the water is one uniform colour (opacity 1 and no field tint) the
submerged polygons of all tiles are accumulated and filled as **one path**
after the land loop — the union of every submerged tile. A single fill has no
internal edges, so the anti-aliased seams between adjacent per-tile water
fills can no longer show the page background as a faint dark-green grid
between the tiles on a flat surface (visible once zoomed in, 2026-12-28). The
path's outer edge is the waterline and stays un-stroked, so the waterline
keeps its geometric chord exactly as with the per-tile fills. Non-uniform
water (opacity < 1 or a selected field) keeps the per-tile fills, since its
colour varies tile by tile.

The cliff walls are clipped against the same plane: above the waterline they
render as rock in the terrain's band colour, unshaded — the wall borrows the
underlying tile's band colour directly (no normal-based lighting, so the
cliff is dark where the terrain is dark and bright where it is bright);
below the waterline they render as rock blended toward the flat water
surface by the water opacity slider — so at the default opacity the
underwater wall is exactly the flat water colour (51,108,116) and the wall
meets the water surface with no seam. The wall's top edge is lifted to the
water plane wherever the terrain is underwater: segments fully above the
water follow the terrain, segments fully underwater run flat at the water
level, and straddling segments are split at the terrain–water crossing so
only the submerged part is lifted — the flat water surface then meets the
cliff face, and the wall's rock colour keeps tracking the terrain's
elevation (the submerged cliff is the terrain's cliff). The
base is flat: every wall terminates at the global minimum height
(`hBase = min(H)`), so the block has one flat bottom in the usual isometric
style. The waterline on the walls — the intersection of the flat water plane
with each near-edge wall — is drawn as one straight 2px line
(`rgba(110,196,208,0.9)`) per edge, so the water level runs as an unbroken
line along the whole edge: over land it sits on the rock face above the
water, over water it sits at the top of the lifted wall. The outer boundary
stroke itself follows the terrain on both near edges (each segment is stroked
between its two corner heights, so the edge line is jagged with the terrain
rather than flat).

## Biomes

Each tile is assigned a biome at map generation — after the water level is set,
before anything is rendered: **water**, **grassland**, **scrubland**, **forest**.
Water follows the datum: a tile whose average height is below the water level
is water. The land biomes come from a **separate noise layer** — a value-noise
field with its own seed and cell size, independent of the terrain height — so
biome layout does not correlate with elevation. For each land tile, the noise
is averaged over the tile's four corners, and the value is split by the relative
shares of the three land biomes:

```
n = noise at the tile (averaged over its four corners), in [0, 1]
g = grassland share,  s = (grassland + scrubland) share   (shares normalised)
n < g → grassland,  n < s → scrubland,  else → forest
```

The biome layer's own parameters live in the terrain dialog (all non-live —
they take effect when **new terrain** is pressed, like the other generation
knobs):

- **biome seed** — random seed for the biome noise field (with a `rand` button).
- **biome scale** — noise cell size for the biome layer (smaller = finer
  detail), same 2–48 range as the terrain noise scale.
- **grassland / scrubland / forest** — relative shares of the three land
  biomes (0–1 each); only their ratio matters since they are normalised on
  assignment (all-zero falls back to equal shares).

The `biomes` array (N×N, index `j*N + i`) is fixed at generation and persisted
in the scene, along with the biome seed, scale and shares: moving the water
slider records the level but does not reassign biomes (both the water datum
and the biomes are fixed at generation, applied together on **new terrain**).
The tile dialog shows the biome of the selected tile. A scene saved before biomes existed is
assigned biomes on load (fallback `assignBiomes()`), and pre-biome saves keep
the current biome-layer defaults.

Each biome's character is auto-placed vegetation (no editing UI yet):

- **grassland** — bare: no vegetation plops.
- **scrubland** — small vegetation (SHRUB), scattered at p = 0.15 per tile,
  `vegetationDims(2)`.
- **forest** — tall vegetation (TREE), scattered at p = 0.30 per tile,
  `vegetationDims(7)`.

The auto-placed vegetation carries its classification: scrubland shrubs are
`LANDSCAPING`/`VEGETATION`/`SHRUB`/`UNDEFINED`, forest trees
`LANDSCAPING`/`VEGETATION`/`TREE`/`UNDEFINED` — the same mapping a manually
plop'd vegetation uses (see the type system under [Objects](#objects)).

The scatter is seeded (`mulberry32(genSeed * 1000003 + 7)`), so it is
deterministic per map seed, and tiles already holding an object are skipped
(existing objects are never clobbered). The placed vegetation are real
`vegetation` objects in the `objects` array — selectable, movable, erasable,
and persisted like any other object.

Auto-placement happens in `newTerrain()` (after `clearObjects()`) and on the
fresh path of `loadScene()` (after `loadObjects()`); `importScene()` →
`applyScene()` does not re-place vegetation, so imported scenes keep exactly
the objects they carry. A scene saved before biomes existed is assigned biomes
on load (fallback `assignBiomes()`), but its vegetation is not re-placed.

## Textures

Per-tile bitmap textures: pick a texture type, lasso a region, and apply it to
every tile inside. Textures are drawn over the shaded fill at 85% opacity
(`TEXTURE_ALPHA`), land only — the water clip is applied first, so submerged
tiles show water, not texture. The texture is then multiplied by the light
factor of its tile — the shaded land colour divided by the band colour — so
it darkens and brightens with the lights exactly like the fill, while keeping
the texture's own hue (the multiply composite clamps at 1, so the texture
never gets brighter than its own colour; a field tint on the tile also
reaches the texture through the same factor).

The texture is mapped by a **single affine over the whole quad**, not two
triangles. A quad whose four corner heights differ is a general quadrilateral,
and the per-triangle mapping (each triangle exact at its three corners) kinks
at the shared v00–v11 diagonal — a faint 1px seam on textured tiles. The
single affine keeps v00 and v11 exact and shifts v10 and v01 by half the
parallelogram residual `(v11 + v00) − (v10 + v01)`; the corner shift is at most
half the residual (≤ 1.39 px on the demo terrain, whose residual max is 2.78
px), an invisible uniform drift, in exchange for no diagonal kink.

The texture registry (`textureTypes` in `index.html`) supports an arbitrary
number of types. Each type is self-describing in one of two shapes:

- **bitmap** — `{ id, name, bitmap }`, where `bitmap` is a `<Canvas>` or a
  function `(i, j) => <Canvas>` (the function form lets a type vary per tile,
  e.g. a pool of variants selected by tile position).
- **wang** — `{ id, name, state, edge, tiles }`. Each tile is rendered from a
  square Wang tile chosen by its four edge labels. Each label is computed by
  the type's `edge` rule from the states of the tile and its neighbour across
  that edge (`state: (i, j, avgH) => int`, `edge: (sA, sB) => int`). The edge
  rule must be symmetric — both sides of a shared edge agree — so the texture
  is seamless across tile boundaries. Out-of-bounds neighbours use the tile's
  own state (`edge(s, s)`). `tiles` is the full set of edge-label combinations,
  each with a 64×64 bitmap; an O(1) `tileMap` lookup is built at startup.

Two types ship:

- **speckle** — bitmap type: a 64×64 speckled pattern, from a 4-variant pool
  selected by tile position (`(i*73856093 + j*19349663) % 4`) so adjacent tiles
  don't look identically tiled.
- **forest** — Wang type: two states (low height `< 0.5`, high `≥ 0.5`), three
  edge labels (same-state low, mixed, same-state high), all 3⁴ = 81 tiles
  prebuilt as 64×64 canvases with 9px edge strips so the state boundary reads
  as a colour step across the tile.

The **texture** dialog (opened by the **texture** button in the bottom bar)
lists the registry in a select and offers **paint** and **clear** tools. Paint
lassos a region and sets the selected type on every tile inside (it uses the
same region machinery as the terrain tools, but pushes no undo entry and
changes no heights — texture assignments are not undoable in v1). Clear
removes the texture from the region. Texture assignments persist across reload
in the scene (see [Scene persistence](#scene-persistence)) and are reset to
nulls when the source image or resolution changes.

User-defined textures: the dialog also has a **name** field (required), a
**colour** picker, and **add** / **delete** buttons. **add** creates a new
flat-colour texture (a 64×64 canvas filled with the chosen colour, i.e. a
bitmap type with no per-tile variation); the id is derived from the name
(`custom-` + slug, with a `-2`, `-3`, … suffix on collision) and the new type
is auto-selected so it can be painted immediately. **delete** removes the
selected user-defined texture from the registry and clears every tile painted
with it (built-ins cannot be deleted — the button is disabled for them).
User-defined types persist across reload in the scene (see
[Scene persistence](#scene-persistence)), so painted tiles keep their
texture after a reload.

Adding a built-in type is a matter of adding one entry to `textureTypes` — the
dialog select, the renderer, and the persistence layer all pick it up.

## Zones

A **zone** is a named set of tiles, not necessarily contiguous. The **zones**
dialog (opened from the bottom menu bar) manages them: a select of all zones
with **add** (+) and **delete** (−) buttons, a name field (an empty name gets a
default, e.g. *zone 2*), the selected zone's name and tile count, and a
**colour** picker for the selected zone's overlay colour (default purple
`#6B3FA0`). A fresh zone is selected on creation, and deleting the selected
zone clears the selection rather than re-assigning it.

The **lasso add to zone** tool uses the same lasso machinery as the terrain
tools: draw a closed outline, and every tile strictly inside it is added to the
selected zone. A tile may belong to several zones at once, and re-adding a tile
is a no-op (set semantics). Zone changes push no undo entry and change no
heights — zones are not undoable in v1. Every zone is drawn as a translucent
overlay over its tiles in its own colour (after the terrain fill and water,
before objects), so a zone reads on the map even when it contains water;
overlapping zones composite (darker where they meet). The render dialog's
**render zones** checkbox (on by default) shows or hides all zone overlays.

Zones persist across reloads in the scene (see
[Scene persistence](#scene-persistence)) (together with the selected zone and
each zone's colour); the coordinates are
tile indices, so a resolution change never remaps them — tiles outside the new
grid are skipped on load and on render. Old saves without a colour load as the
default purple.

Zones also constrain walkers (see [Walkers](#walkers)): a walker may be
**confined** to one zone (it may only move on that zone's tiles) and/or
**forbidden** from one or more zones (it may never enter them); a forbidden
zone wins over confinement. Deleting a zone clears any walker references to
it, and stale references are dropped on load.

## Walkers

The **walker** is a single-tile object type that moves on its own (alongside
the static cube, marker and vegetation). Click to place one (the size slider is
ignored — a walker is always size 1). Each walker carries its own step clock
and a locomotion state machine. It steps **sub-tile-wise**: each step advances
it one sub-tile (1/3 of a tile) in a cardinal direction, and the clock runs
three times faster than the old tile-step rate, so the overall speed (tiles per
second) is unchanged while the motion is smoother.

- **stationary** — never moves;
- **random** — steps one sub-tile to a random in-bounds, habitat-legal
  neighbour sub-tile;
- **toward** — steps one sub-tile per clock tick towards the target tile
  `(X, Y)` (typed in the dialog), holding its position once it reaches the
  target's centre sub-tile;
- **wasd-control** — holds position until the user presses W/A/S/D, then
  steps one sub-tile in the pressed direction, and keeps stepping one
  sub-tile per clock tick while the key is held (a single tap is one
  sub-tile). The mapping is **screen-relative**: W = up-right, A = up-left,
  S = down-left, D = down-right on screen, regardless of map rotation — the
  grid step is resolved against the current rotation each tick (at north,
  that is W/S on the j-axis and A/D on the i-axis). Habitat rules apply as in
  every other state — an out-of-element walker holds position.

The step clocks all live on the global simulation clock (see **Time**): pause
freezes every walker in place and the global speed scales the whole world at
once.

The **habitat** restricts which tiles the walker may enter, judged against the
current water datum: **terrestrial** only dry tiles, **aquatic** only wet
tiles, **amphibian** both. A blocked step simply waits for the next clock tick
(no pathfinding).

Vegetation restricts entry the same way (see [Vegetation](#vegetation)): the
tile of a blocking vegetation is never entered, and the step waits for the next
clock tick like any other blocked step.

**Out of element** is a derived state, not a stored one: a terrestrial walker
on a wet tile, or an aquatic walker on a dry tile (amphibians never), is "out
of element" — it holds position like a stationary walker, but its stored
locomotion (random or toward) is kept, so the moment the condition clears —
the water datum moves, or it is moved to a legal tile — it resumes. The dialog
shows the effective state ("out of element"), and choosing it from the
locomotion select stores **stationary** (the derived state cannot be stored).
Out-of-element walkers are drawn in muted grey (`#7E8888`), which takes
priority over the toward purple.

**Zones** restrict which tiles the walker may enter, on top of habitat:
**confined** to a zone means the walker may only move on that zone's tiles,
and **forbidden** zones are ones it may never enter — a forbidden zone wins
over confinement, and a tile that belongs to no zone is always allowed.
**Out of zone** is a derived state, not a stored one, exactly like out of
element: a confined walker standing on a tile outside its zone, or a walker
standing on a forbidden zone's tile, holds position but keeps its stored
locomotion, and resumes the moment the condition clears — the tile is lassoed
into its confined zone, a forbidden zone is unchecked or deleted, or the
walker is moved to a legal tile. The dialog shows the effective state
("out of zone"), and choosing it from the locomotion select stores
**stationary** (the derived state cannot be stored). Out-of-zone walkers are
drawn in muted orange (`#E08A4E`), which takes priority over the toward
purple but not over out-of-element grey.

**Speed** is a multiplier on the step interval (1 = baseline 200–500 ms per
sub-tile; slider 0.25–4, step 0.25).

Walkers persist in the scene like the other objects (see
[Scene persistence](#scene-persistence)) — on reload each keeps its position,
locomotion, habitat, speed, target, confined zone and forbidden zones, and
resumes with a fresh step delay. They are drawn in deep royal
purple (`#6B3FA0`) to distinguish them from the static green cube; a walker in
**toward** locomotion is drawn in a brighter purple (`#A67BDC`) with a small
straw cross marking its target tile.

## Vegetation

The **vegetation** is a single-tile object type (size is always 1) drawn as a
green (`#4CAF50`) wireframe **pair of stacked cuboids**: a trunk on the ground
with the foliage box on top. Click to place one. The plop dialog's
**size** slider sets the vegetation's size at plop time (1–8, linear in
between): size 1 is a small herb (height 0.05, base 1/3 of a grid tile) and
size 8 is a big tree (height 0.5, base a whole grid tile). The size also sets
the type's tertiary (see [Type system](#objects) — size 1 = HERB, 2–5 = SHRUB,
6–8 = TREE). Unlike the other
plop-able objects it carries its own shape properties, shown in the object
dialog:

- **base size** — the foliage's footprint as a fraction of the grid tile, 1/3
  to 1 (it is the wider of the two bases when the ratio is ≥ 1); the base is a
  scaled diamond, so vegetation can look like a slim sapling or fill its whole
  tile;
- **height** (0–2) — the total height in heightmap units; the trunk and
  foliage split it, set by the height ratio below;
- **foliage/trunk (height)** (0.25–8, default 1) — the foliage height divided
  by the trunk height. Above 1 the foliage is taller than the trunk (a tree);
  1 makes them equal; below 1 the trunk is taller than the foliage;
- **foliage/trunk (width)** (0.25–8, default 1) — the foliage base width
  divided by the trunk base width. Above 1 the trunk is a thinner pillar than
  the foliage (a tree); 1 makes the trunk and foliage the same width (the
  original single-box look); below 1 the trunk is wider than the foliage;
- **blocks walkers** (checked by default) — when on, no walker may enter the
  vegetation's tile (all locomotion modes, same semantics as habitat: a
  blocked step waits for the next clock tick, no pathfinding); a walker already
  on the tile is not removed.

Like every plop-able object the vegetation carries a point light and a field
source (see [Objects](#objects)) and persists in the scene with its properties
(see [Scene persistence](#scene-persistence)). Retyping a multi-tile object to
vegetation collapses it to a single tile and gives it the current plop size's
dimensions.

## Mineral

The **mineral** is a single-tile object type (size is always 1) drawn as a
stone-coloured (`#A58F73`) wireframe **cuboid**. Click to place one. The plop
dialog's **size** slider sets the mineral's size at plop time (1–8, linear in
between): size 1 is a small cobble (height 0.05, base 1/3 of a grid tile) and
size 8 a big cairn (height 0.5, base a whole grid tile). The size also sets
the type's tertiary (see [Type system](#objects) — size 1 = COBBLE, 2–5 =
BOULDER, 6–8 = CAIRN). The size slider is the single source of the dimensions —
unlike the vegetation there are no per-object shape rows in the object dialog.
The cairn (size 6–8) renders as a stack of two stones: a base cuboid at 60% of
the total height and a smaller one (70% of the base width, 40% of the height)
on top, so it reads as a pile of stones rather than a single block.

Unlike the vegetation, the mineral does not block walkers (like the cube and
marker). It is hand-placed only — the biome auto-placement does not create
minerals. Like every plop-able object the mineral carries a point light and a
field source (see [Objects](#objects)) and persists in the scene with its
properties (see [Scene persistence](#scene-persistence)). Retyping a
multi-tile object to mineral collapses it to a single tile and gives it the
current plop size's dimensions.

## Time

The **time** dialog (toggled by the *time* button in the bottom menu bar)
controls and measures the passage of time — the global simulation clock the
walkers step on. `simTime` (ms) advances at `timeSpeed` × real time while playing, and every
walker's step clock (`o.next`) lives on `simTime`:

- **pause / play** — freezes the simulation clock; walkers stop in place with no
  catch-up on resume;
- **speed** — a global multiplier (0.25–4, the same range as the per-walker
  speed slider) scaling how fast the simulation runs;
- **step** — advances the clock by one deterministic tick (600 ms) and steps
  every walker whose clock is due;
- **clock** — the elapsed simulation time as `mm:ss.cc` (e.g. `00:03.84`);
- **steps** — the total number of sub-tile moves made by all walkers.

Walkers placed, moved or reloaded get their first step scheduled on `simTime`,
so pause/resume and speed affect the whole world at once.

## Lighting

The terrain is filled and lit, not just wired. Every tile quad is shaded with
a flat per-quad normal and the lights' contributions summed (superposition):

```
colour = base × ( ambient.level × ambient.color + Σ intensity × max(0, n·L) × color )
```

where `base` is the quad's height-banded land or water colour (the same
palette the wireframe uses), `n` is the quad's unit normal from the height
gradients, and the sum is over every light. Each light is at infinity and is
described by:

- **azimuth** — a compass bearing in degrees (0 = north, away from the viewer;
  90 = east; 180 = south; 270 = west);
- **altitude** — elevation above the horizon, −90 to 90° (negative = below it,
  i.e. night);
- **colour** — the light's colour (0–1 per channel);
- **intensity** — 0–2.

A light contributes `intensity × max(0, n·L) × colour`, where `L` is the unit
direction toward the light (`lightDir`). For an up-facing normal the dot
product with a sub-horizon light is always ≤ 0, so the sun below the horizon
lights nothing (night is held by the ambient fill). The default light is the
sun: azimuth 45, altitude 45, warm colour `#fff1d6`, intensity 1. The ambient
defaults to level 0.15 with a dim blue colour `#7a82b8`, so shadows are never
pure black.

**Point lights** (from plop-able objects — see [Objects](#objects)): in addition
to the lights at infinity, each object with its light on contributes a point
source at its centre, lifted 0.3 tiles above the terrain, with linear falloff
`w = intensity × (1 − d/range)` multiplied by the face term `max(0, n·L)` — a
tile at or beyond `range` receives nothing. Point lights affect land and
bathymetric water, but not the flat water surface, so the opacity-1 flat
single-colour invariant holds regardless of which objects are emitting.

The **light** dialog (toggled by the *light* button in the bottom menu bar)
edits the active light (altitude/azimuth sliders, colour picker, luminosity
0–2) and
the ambient level and colour. **Add** pushes a second cool light (azimuth 315,
altitude 30, colour (0.6, 0.7, 1), intensity 0.5); **remove** drops the
selected one, and removing the last light restores the default sun — the list
never goes empty. The source select switches between the lights.

**Day cycle** (controls in the **time** dialog): when on, the sun is derived
from the simulation clock instead of the manual sliders (which are disabled).
The day length is explicit — one full day is `dayLength` of sim-time (default
600 s, i.e. ten real minutes at 1× speed), and the time of day is
`((simTime + dayPhase) / dayLength) × 24` hours, so the sun moves with every
tick of the clock (a step advances it one 600 ms tick of the day). The
**time of day** scrubber lets you move anywhere within the cycle: dragging it
sets the phase so the sun sits on that hour no matter where the clock is, and
it advances with the clock while playing. The sun's altitude is
`seasonAlt × cos(π × (t − 12) / 12)` and its azimuth `seasonAz + 15° × (t − 12)`,
so it rises a quarter turn before noon, crosses the sky at `seasonAz` (south by
default), and sets a quarter turn after. The **seasonal altitude** slider
(0–90°, default 45° — the peak at noon) and the **seasonal azimuth** slider
(0–360°, default 180° — the bearing at noon) make the season explicit (the
defaults reproduce the old mid-season position). Turning the day cycle off
captures the current sun position into the manual light, so there is no jump.
While the day cycle is on and playing, the sun follows `simTime` and the scene
re-renders every frame; a manual step moves the sun too.

## Selection & properties dialog

Every placed object can be selected: **left-clicking a tile that holds an
object selects it** (with the erase tool active, that same click erases the
object — the erase tool keeps its destructive behaviour). A dialog card
appears bottom-left (house style) showing the object's type (as the card
head), position `(i, j)`, size (`n×n`), and the terrain height under its
footprint (average of the footprint's corner vertices). The **erase** button
removes the object; **×** or **Escape** closes the dialog (which deselects).
All dialogs are movable (see the bottom menu bar section).

The **track camera** checkbox makes the selected object the *tracked object* —
there is only ever one. While tracking, the camera locks onto the object:
every frame it is re-centred on the object's position, so whenever the object
moves (a walker stepping, a drop in move mode, …) the camera follows in
lockstep and the object stays in the middle of the screen. The camera target is
the inverse of the same projection that draws the object (`displayAt` of the
object's position plus the mean footprint-corner height), so the object lands
exactly on screen centre at any zoom and any map rotation. **Zoom (wheel) and
map rotation stay free while tracking** — they never move the object off
centre. **Panning (drag / arrow keys) is disabled while tracking** so the two
camera systems cannot fight. Unchecking the box clears the tracking (deselecting
the object does not). Erasing or clearing the tracked object clears the
tracking. The `tracked` flag is stored on the object and survives scene
reload; on load the camera is re-centred on the tracked object.

The **move** button starts move mode for the selected object: the canvas takes
on a grab-hand cursor, the object follows the cursor as it moves (the cursor
itself is the handle — the mouse button need not be held down), and the
position is committed live so the object rides the terrain and the dialog
shows the new coordinates. The footprint stays centred on the cursor and is
clamped to the map edge, exactly as on placement. **Click** (press and
release) drops the object at the cursor; **Escape** or **pointercancel**
cancels the move and restores the pre-pick position. While a walker is being
carried its step clock is suspended, and on drop it resets to a fresh
600–1500 ms interval. Move mode never starts a lasso or pan, and right-click
does not erase while an object is being moved.

The **move to...** button (next to *move*, in the same row) is only offered
for walkers: it enters a tile-select mode (crosshair cursor, status hint
"move to: click a tile · Esc to cancel"). The next canvas click on a tile
sets the walker's locomotion to **toward** with the clicked tile as target;
clicking the button again, or pressing **Escape**, cancels the selection. While
in tile-select mode a drag does not start a lasso, so the mode stays on until
cancelled.

The selection is drawn on the canvas as a straw diamond around the object's
footprint at its average height, so it follows walkers as they move. The
selection is tracked as an object reference (not an index), so it survives
splice reordering; it is cleared when the selected object is erased or when all
objects are cleared. Clicking an empty tile deselects (and places a new object
with the active tool); clicking another object switches the selection to it.
A selected walker's position is refreshed live in the dialog as it steps
(`updateDialog` runs whenever a selected walker moves).

For walkers the dialog carries a properties block (see the Walkers section for
the full semantics): a **locomotion** select (stationary / random / toward /
wasd-control, plus *out of element* — shown when the walker is out of its
habitat — and *out of zone* — shown when it is out of its zone; choosing
either stores stationary), a **habitat** select (terrestrial / aquatic /
amphibian), a **zone** select (— none — or one of the existing zones,
confining the walker to that zone's tiles), a **forbidden zones** row (a
checkbox per zone — the walker may never enter a checked one; forbidden wins
over confinement), and a **speed** slider (0.25–4× with a readout). A hint
row ("press W/A/S/D to move") is visible only while locomotion is wasd-control.
The **target X / target Y** numeric inputs are visible only while locomotion is
toward, and write back clamped to the map bounds (0…127). WASD keys are ignored
while a dialog input has focus.

## Tile selection & tile dialog

The **inspect** tool (in the top-left control card) makes tiles selectable.
It works in two stages: on a tile holding an object the first click selects
the object and the second click steps down to the tile itself; on an empty
tile the click selects the tile directly. The tile dialog card opens
bottom-left (house style) showing the tile's:

- **position** `(i, j)`;
- **height** — the average of the tile's four corner vertices;
- **water** — `wet` or `land`, judged against the current water datum;
- **objects** — every object whose footprint contains the tile (`type`, with
  `n×n` for size > 1);
- **incoming** — every **toward**-walker whose target is this tile (a walker
  already sitting on the tile is listed under objects instead).

The selection is drawn as the tile's actual projected outline — its four
corners at their own heights — so it follows the terrain's relief rather than
a flat rhombus. Tile and object selection are mutually exclusive —
selecting a tile clears the object selection and vice versa; **Escape** or the
dialog's **×** closes it. The tile dialog is read-only: it never places or
erases.

The tile dialog is refreshed whenever the data it shows can change: placing or
erasing an object, moving the water slider, a committed lasso, an undo, a
resolution change, and (for a selected tile) each walker step — so "incoming"
stays live as a walker approaches. Placing an object on a selected tile keeps
the tile selected, so the dialog immediately shows the new object.

## Dialog panels

The controls are split into dialogs rather than one big card. The control
card in the top-left corner is slimmed to the title, the *reset view* button,
the *inspect* tool button and the status line; everything else lives in a
dialog:

- **terrain** (bottom-left) — the setup panel, organised into five collapsible
  subsections (each section head is a button that folds its body; all open by
  default): **map** (the scene **name** — an editable text field, persisted in
  the scene, default *"New Terrain"* — *load image…* (heightmap import), and
  **map size** (grid resolution)), **noise** (**seed** (random seed, with a
  *rand* button), **noise scale** (the value-noise cell size), and the fBm
  parameters (**octaves**, **persistence**, **lacunarity**)), **height &
  water** (**height scale** (true height scaling of the heightmap data, 0.2–2,
  default 1) and **water** (the datum level — a per-tile override, initialised
  from the world map at generation)), **edges** (the four **edge**
  selects — N/E/S/W, each all water / all land / freeform — in a compact 2×2
  grid with a single **edge radius** slider) and **biomes** (biome seed, biome
  scale, and the grassland/scrubland/forest shares). The **new terrain**
  button stays always visible at the bottom of the dialog, outside any
  section. The generation sliders (seed, noise scale, octaves, persistence,
  lacunarity, height scale, water, edge radius, map size, biome seed/scale,
  biome shares) and the edge selects are
  **non-live**: moving one only records the value (and updates
  its label); the
  terrain is rebuilt when **new terrain** is
  pressed. The river controls live in the world panel (see World rivers). *New terrain* is a full reset: the
  heightmap is regenerated from the current source (demo noise or the loaded
  image) using the recorded slider values (including the water datum level,
  which is not reset to a default), all objects, zones, fields and custom
  textures are cleared, the camera is reset, and the name goes back to
  *"New Terrain"* (lights, day cycle and render settings are untouched).
- **edit** (bottom-right) — the terrain-editing panel: the four lasso tools
  (*flatten*, *raise*, *lower*, *smooth*), the **terrain** amount slider and
  **undo**.
- **plop** (top-left, under the card) — the object panel: a hierarchical tool
  tree with two collapsible groups — *objects* (*cube*, *marker*, *walker*) and
  *vegetation* (*herb*, *shrub*, *tree* — size presets of 1, 3 and 8), plus a
  standalone *erase* action, the object count and the **size** slider (footprint
  in tiles — the single source of truth for `objSize`; the active vegetation
  leaf follows it), plus a **clear all** button that wipes every object from the
  board.
- **time** (bottom-right) — the simulation clock and the day cycle (the sun's
  daily motion, its length, and where it sits in the cycle).
- **light** (top-right) — the lighting.
- **render** (top-right, above the light dialog) — the render-look panel: the
  **height** slider (terrain scale — the render height of the heightmap), the
  **gridlines** slider, wireframe edge transparency from 0 (opaque) to 1
  (invisible), the **water opacity** slider, 0 (bathymetry visible:
  submerged quads keep their depth-graded blue) to 1 (a flat single-colour
  surface over all water; the default), the **grid** checkbox (on/off for the
  wireframe gridlines themselves — when off, no gridlines are drawn regardless
  of the transparency slider), the **show subgrid** checkbox, which toggles
  the faint 3×3 subgrid lines over the terrain (see [Objects](#objects)); off
  by default, the **rotation** select (N / E / S / W — which cardinal sits at
  the top-right edge; N by default, see [Map rotation](#map-rotation)), and
  the **render zones** checkbox, which shows or hides the zone overlays (see
  [Zones](#zones)); on by default.
- **fields** — the fields panel (see [Fields](#fields)): the field list and
  the rank and render-mode selects. Sources are attached to objects (see
  [Objects](#objects)), not edited here.
- **zones** — the zones panel (see [Zones](#zones)): the zone list (select
  with add/delete), the colour picker for the selected zone's overlay, and the
  lasso-add tool.
- **object** / **tile** — the selection dialogs, open only while a selection
  is live.

All dialogs are open/closed from the bottom menu bar and are movable and
closable (see below). The time dialog is open by default; the rest are closed.

## Movable dialogs & the bottom menu bar

All ten dialogs (object, tile, time, light, terrain, edit, plop, render,
fields, zones) are **movable**: their card head (the title + × button) is the
drag handle — press and drag with the left button and the dialog follows the
pointer, clamped to the viewport (a 4 px margin). A grabbed head shows a grab
cursor; the × button itself never starts a drag. The position is saved in the
scene (see [Scene persistence](#scene-persistence)) and restored on load, so a
dragged dialog stays where you left it across a reload.

All twelve are **closable** with their × button (and Escape for the object/tile
dialogs), and a **bottom menu bar** (`#dialogBar`) carries one button per
dialog to open and close them:

- **object** / **tile** — these dialogs only exist while their selection is
  live, so the buttons close the dialog by deselecting and are disabled (dimmed)
  when nothing is selected. Selecting an object or a tile opens its dialog
  again.
- **time** / **light** / **terrain** / **edit** / **plop** / **render** /
  **fields** / **texture** / **zones** — plain visibility toggles (the time
  dialog is open by default, the others closed).
- **settings** — a plain visibility toggle (closed by default), opened from the
  top-right. It holds the **purge all state** button: clearing every terrain
  `localStorage` key (`terrain-*` plus `terrain.dialogs`) and reloading, so a
  stale world — e.g. the 16 world tiles that drifted to different generation
  seeds — re-initialises as sixteen identical maps. The purge is gated by a
  `confirm()` and the auto-save flush is suppressed for the reload (via
  `_suppressSave`) so the cleared keys are not written back from the in-memory
  scene.

The bar mirrors the open/close state with a straw highlight on the open
buttons, and keeps itself in sync on every selection change. The dialog cards
sit above the bar by default (`bottom: 50px`, or `top: 165px` for the plop
dialog) so they never cover it; a dialog dragged down over the bar renders
above it.

## Scene persistence

The whole scene is consolidated into one `localStorage` object,
`terrain-scene-v1` (versioned), so the map no longer regenerates on every load:
lasso edits, lights, water, the camera, and the generator settings all survive a
reload.

**What is saved** (the `terrain-scene-v1` object): map size `N` and the heightmap
`H` (an `(N+1)×(N+1)` Float32Array), the scene `name` (default *"New Terrain"*;
older saves without one fall back to the default on load), `heightScale`, the
water level, the generator parameters (`gen.seed`, `gen.noiseScale`,
`gen.octaves`, `gen.persistence`, `gen.lacunarity`, `gen.edgeModes`,
`gen.edgeRadius`, `gen.river`), the light
list and the ambient light,
the day cycle (`dayCycle`, `dayLengthMs`, `dayPhaseMs`, `seasonAlt`, `seasonAz`),
the camera (`camX`, `camY`, `scale`, `hs`), the render settings (`waterOpacity`,
`showGrid`, `showSubgrid`, `showZones`, `gridTransparency`, `mapRotation`), and
the object / field
/ zone stores with their selections (`objects`, `fields`, `selectedFieldId`,
`zones`, `selectedZoneId`), the custom texture types (`customTextures`), the
per-tile texture assignments (`textures`), and the dialog positions (`dialogPos`).

**What is not saved** (transient session state): the imported image source,
`simTime`, `timePlaying`, `totalSteps`, the active tool, the lasso amount/size,
the selected object/tile/texture type, the in-progress lasso path, and move-mode
state. A walker's `next` field is dropped from the saved objects (it is
recomputed on load).

`dayPhaseMs` is saved as the **absolute time-of-day** at the moment of saving
(`(timeOfDay() / 24) * dayLengthMs`). `simTime` resets to 0 and `timePlaying`
resets to running on load, so this is what keeps the sun at the same position —
not the raw phase.

**Autosave** is debounced 200 ms after any change and flushed immediately on
`beforeunload` / tab-hide, so a quick reload never loses work.

**Legacy migration**: the old per-store keys (`terrain-textures-v1`,
`terrain-texture-types-v1`, `terrain-objects-v1`, `terrain-fields-v1`,
`terrain-zones-v1`, `terrain.dialogs`) are migrated into the scene on the first
load after this change — the stores are loaded, the scene is persisted, and only
then the legacy keys are deleted (if the scene save succeeds). The scene key takes
precedence over any legacy key when both are present.

**Export / import**: the terrain dialog has an **export scene** button (downloads
`terrain-scene.json`) and an **import scene…** button (a hidden file input).
Import validates the file strictly (`version === 1`, `N` a number, `H.length ===
(N+1)²`), then replaces the whole scene; errors are shown in the scene note rather
than a dialog. Because `localStorage` is origin-bound, export/import is how a
scene moves between the box and the GitHub Pages copy.

## World map

The scene is organised as a **world**: a 32×32 grid of local maps (1024 tiles),
each tile one complete, self-contained map. The world is authoritative; the
`terrain-scene-v1` key (full heightmap) is kept in sync for the *active* tile
so the existing scene-based behaviour and tests keep working.

**Storage** (`terrain-world-v1`, versioned): `version: 1`, `n: 32`, `activeTile`
(a `"row-col"` string, e.g. `"0-0"`), `tiles` (1024 entries), and `worldMap`
(the world map generation params — `{seed, scale, octaves, persistence,
lacunarity, water, riverCount, erosion}`, see below). `readWorld` rejects any world whose `n` is not the
current `WORLD_N` (32) — legacy saves (`n: 4`, 16 tiles, or the 16×16 grid
added in 2026-12-30) are dropped and the world starts fresh rather than
being extended, so the version stays 1 and the size is the only migration
gate.

**Each tile is self-contained.** A tile stores its own generation params (`gen`),
biome params (`biome`), `heightScale`, `water`, `name`, `N`, and a **sparse
vertex delta** against the base regenerated from the gen params — not the full
heightmap. The delta is a flat `[p, h, p, h, …]` of positions where
`|H[p] − base[p]| > 1e-9`, storing the full height at each position. It is
computed against the base regenerated from the *current* gen params at save
time, so the save → reload round-trip stays faithful even if a gen param changed
without a regeneration.

- **Biomes are not stored** — they are regenerated from the final heightmap
  (`assignBiomes()` re-runs after the delta is applied), so they track the
  edited heightmap.
- **Textures are stored as `null` when all-null** — an all-null 16,384-entry
  array would waste ~82 KB per tile.
- **Per-tile water levels** are the point of the design: each tile has its own
  datum, so rivers can flow from highland tiles down to lowland tiles and tiles
  can carry very different absolute heights — with no world datum and no world
  heightfield in between. A fresh tile's datum is initialised from the world
  map's classification of its 16×16 patch (ocean → 0.65, coast and inland →
  0.25 — coastal tiles share the land datum because the coast edge forcing alone
  places their water); the **water** slider is a free local override — it records
  a level that is applied on *new terrain*, with no override tracking.

**World rivers**: the world map's rivers are not hand-placed — they emerge
from a **D8 flow-accumulation hydrology** over the map's heightmap. Every cell
is first *filled to its spill level* (Dijkstra minimax: a cell's spill level
is the lowest, over all paths from it to the sea, of the highest height along
the path — the boundary ring is the sea at level 0). Flow then follows the
filled height (`Hp = max(fbmH, dist)`): each cell drains to its lowest
neighbour, and flat areas are resolved by a BFS within each flat component —
each cell flows to the neighbour with the smallest distance to the component's
exit (the neighbour that is strictly lower). The fill guarantees every
component has an exit, so the flow field is acyclic by construction and every
cell drains to the sea. Flow is accumulated highest-first; a channel cell is
an interior cell that is **land (above the water level on the pristine
heightmap)** with at least the threshold of accumulated flow. The threshold
comes from `riverCount` — `max(2, round(64 / riverCount))` (0 → no rivers,
1 → 64, 0.5 → 128, 0.1 → 640) — and the network spans **every basin**,
with no mouth restriction: more rivers means a lower threshold and a denser
network reaching further upstream. The land restriction keeps the rivers in the
highlands: they start in the middle of the map and terminate where they hit
the shore, instead of forming across the surrounding sea (whose low-lying
basin would otherwise accumulate flow and draw channels to the map edge). A
cleanup pass then prunes the raw network before it is carved: each 8-connected
component is one river, and (1) short dead-end branches — a path from a
branching node through exactly-one-child nodes to a leaf, shorter than 6 cells
— are removed and merged into the main stem (iterated to a fixed point), and
(2) rivers that run very close together are merged — a river is dropped when
no tile it crosses already holds 2 kept rivers, or it is within 2 cells of an
already-kept river, considering the rivers in descending order of their peak
accumulated flow so the strongest survive. The pruned network is the one that
is carved; the dropped cells' carve falls away and their tiles read as land
again. Because pruning is a non-monotone display cleanup, the monotone-superset
invariant holds on the raw (unpruned) channel set, not the pruned one. The
channels are then carved into the surface: the carve depth is
`erosion · (0.3 + 0.7 · sqrt(A/Amax))` — the main stem is deepest,
tributaries shallower — smoothed with a 3×3 box blur (applied in place, so
the smear extends a little beyond the channels in the sweep direction), and
the land mask is recomputed from the carved height (`land = fbmH > water`).
So the rivers start in the highlands, form confluences as tributaries merge,
and flow downhill to the sea; a channel reads as water where the bed falls
below the water level and as a dry valley where the highland stays above it.
The channel set depends only on the *uncarved* heightmap (invariant to
erosion) and is a monotone superset in river count (more rivers ⇒ more cells
above the threshold). The river controls — **river count** (0–1, default 1,
a number input; 1 = the full network, lower = a sparser network that reaches
less far into the highlands, 0 = no rivers) and **erosion** (0–0.5, default 0.15, a
slider) — live in the world panel; both are applied on **regen**, not live.

**World map (fBm heightmap)**: the world view's side panel also carries a
**world map** — a 512×512 heightmap of the *whole world*, rendered as a
520×520 mini map above the per-tile schematic. It is the single source of
each tile's water level: a fresh tile's datum is initialised from the
classification of its 16×16 patch (ocean → 0.65, coast and inland → 0.25,
see `tileWorldWaterLevel`), and changing the map never alters any tile's
heightmap — only the water datums. The map is generated with the **same
noise code as the tiles** (`fbm()`): the fBm is scaled by a radial falloff
(`h = (1 − d²)·(0.5 + 0.5·raw)`, `d` = distance from the map centre,
normalised to the corner), so the world is a definite island centred on the
map with sea on every map edge — the falloff shapes the relief, and the
water level (`land = fbmH > water`) still sets the coastline: irregular,
undulating, with real relief. All eight parameters — seed (0–999999), noise
scale (2–256), octaves (1–8), persistence (0–1), lacunarity (1–4), water
level (0–1), river count (0–1) and erosion (0–0.5) — default to
`{1337, 100, 5, 0.5, 2, 0.60, 1, 0.15}`, are persisted in `world.worldMap`,
and are exposed in the world panel (seed, scale, octaves, persistence,
lacunarity, water level, river count, erosion — scale and octaves are
sliders, like the main map generation dialog) with a **regen** button —
changing any of them regenerates the map and recomputes every tile's water
level and edge modes (heightmaps are untouched). The channel network is
drawn on the mini map as well (see World rivers).
The sea is rendered in the palette's deepest water colour
(`waterColorNum(1)` = `[17, 44, 69]`) and land in the height bands
(`bandColorNum`, rescaled over `[water, 1]` so the bands always track the
terrain above the waterline).

**Tile classification** (`tileWorldClassification`): each tile is classified
from its 16×16 patch on the world map and returns `{ type, edges, water }`.
`type` follows the patch's land fraction — `< 0.05` → `sea`
(`WORLD_MAP_SEA_FRACTION`), `> 0.75` → `inland`, else `coastal` — and `water`
is the datum for the class (`WORLD_MAP_WATER_OCEAN` = 0.65,
`WORLD_MAP_WATER_COAST` = 0.25, `WORLD_MAP_WATER_LAND` = 0.25 — coast shares
the land datum). Each edge is
classified from its 16 boundary
pixels: an edge whose land fraction is below `WORLD_MAP_EDGE_WATER` (0.3)
is `water`, otherwise `free` (freeform — the land rises out of the height
field, not a forced land edge). The low water threshold is deliberate: a coastal tile's
*non-coast* edges face inland (mostly land) and must stay `free`, while only
edges that are predominantly sea (land fraction < 0.3) are marked `water` —
matching the coastline the world map actually shows. A strict 0.5 majority
would mark a mixed coast edge (the coastline crossing the patch) as water,
so the 0.3 threshold keeps the coastline sharp: water on the clearly-sea side,
free on the mixed and land sides. No tile gets a `land` edge by default: sea
tiles are `free` on all four edges (no forced water border — the radial
falloff makes every map edge sea, so the edge water forcing would only sink
an edge that is already under the ocean datum), inland tiles are `free` on
all four, and coastal tiles are `water` on their water-side edges and `free`
on their land-side edges. There is an extra coastal pass on top of the base
classification: a non-sea tile whose patch shows no coastline at all (no
`water` edge) but that borders one or more sea tiles is made `coastal`, with
`water` = `WORLD_MAP_WATER_COAST` and `water` edges on the sea-facing side(s),
and a short per-edge radius (`WORLD_MAP_COAST_OFFSET` = 0.10, stored as
`gen.edgeRadii`) so there is only a hint of water at the edge. This catches
the case where the coastline falls exactly on a 32×32 gridline, leaving a land
tile with no detected coastline. The pass is computed once per world-map
parameter set (cached in `tileWorldClassifications`, keyed on the map's data
key) and never alters a sea tile. The classification
feeds the tile's generation params directly: `freshTile` initialises
`gen.edgeModes` (N/E/S/W — the per-edge water/land/free constraints of the
terrain dialog) and `water` from it, and
`tileWorldWaterLevel` is now a thin wrapper returning the classification's
`.water` (single source of truth). The active tile on a fresh load is
materialised from the live scene (not `freshTile`), so `loadWorld` syncs the
dialog's global edge modes *and* water level from the classification of
tile (0,0) — the first tile gets the same params as the other 1023.
`setWorldMapParams` (the **regen** button, which reads all six parameters
from the panel inputs)
recomputes every materialized tile's water level *and* edge modes from the
new map. **New terrain and the world**: `newTerrain()` (the terrain dialog's
**new terrain** button) rebuilds the active tile from the live state —
`flushWorld()` rewrites `world.tiles[active]` from the current gen params +
edge modes + water level (its delta stays empty, as on a fresh tile) and
persists it; the world view is re-rendered if open. Without this, the world
view would keep rendering the pre-“new terrain” terrain from the in-memory
tile, since the debounced scene save only writes to `localStorage` and never
updates the in-memory world.

The mini map draws the 32×32 world-tile grid (`rgba(0, 0, 0, 0.25)`, 1 px —
the same split used to classify the coastlines) and outlines the selected
tile in straw (`#F2E6A6`, 2 px). Clicking the mini map selects the tile
under the cursor (`selectWorldTile`); the side panel then carries a
**coastline** row — the tile's type and its water edges (`N S`, `all four`,
or `none`) — between the **edges** and **river** rows.

**Map rivers**: there is no independent per-map river at world level — the
world map draws the D8 channel network (see World rivers) as a display-only
overlay: every link between adjacent channel cells is drawn as one batched
path in `rgba(180, 225, 235, 0.9)` at 1.5 px, so the full system is visible,
including the dry highland reaches that the land/water fill does not show.
The local (per-tile) river of the terrain dialog is unaffected and still
applies to the active map.

**World view**: the **world** button (in the `#controls` card) opens a full
screen overlay with a 32×32 grid of flat 2D overhead tiles — one canvas per
tile, seen straight down (no isometric mini-terrain): water flat at the tile's
own datum, land coloured by height band, the shoreline along the water/land
boundary, and the river centreline (enter → exit) drawn when the tile has
one. Each mini canvas is a uniform strided downsample of the whole tile
(sample index `i` → grid position `i·stride`, `stride = max(1, round(N/32))`),
not a corner crop — so the water extent and coastline in the view must match
the opened tile (fixed 2026-12-31: `vertsOf` was sampling only the
top-left `M×M` corner of the `(N+1)×(N+1)` heightmap, making coastal tiles
render as ~90% water where the data said ~50%). The active tile carries a straw outline; clicking a tile *selects* it —
the side panel (`#worldPanel`) updates to that tile's gen params and a 260×260
schematic canvas (`#worldSchematic`), and the view stays open. The **open
tile** button loads the selected tile as the active map and closes the view.
The side panel also carries the **world map** generation params (seed, noise
scale, octaves, persistence, lacunarity, water level, river count, erosion)
with a **regen** button (see World map above).

**Loading**: if a world is present on load, the active tile is applied (fresh
tiles regenerate via the base pipeline). `loadTile` saves the current tile
before switching, so unsaved edits are never lost. If no world exists, the
legacy scene is migrated into tile 0-0 (the other 1023 tiles fresh), or a fresh
world is created; either way the `terrain-scene-v1` key is written for the
active tile (full `H`) so the scene key and the world never disagree.

**Cost / limit**: with the null-texture optimisation a typical tile is ~0.3 MB;
1024 fully-dense tiles can reach ~340 MB, which exceeds the ~5 MB `localStorage`
limit by more than an order of magnitude. A fresh, unedited world is small (each tile is
just gen + biome params plus an empty delta), but a world with many
heavily-edited tiles may not fit — keep the world to a handful of dense maps.

## Box integration

Served by boxweb's `handler` tier (the bytes live in this tree, no extra
port): `http://Memphis.local/web/terrain/`. The route is in
`boxweb/registry.toml` (`slug = "terrain"`, group `Lab`). Unpublish by
deleting that row — registry edits are live, no restart.

## Testing

Headless-Chrome harness with 23 checks (harness kept at
`~/ai/tmp/terrain-test/harness.html`; the page copy there must be
re-copied after each change to `index.html`):

```sh
cd ~/ai/tmp/terrain-test
cp ../../terrain/index.html terrain.html
python3 -m http.server 8098 --bind 127.0.0.1 &
google-chrome --headless=new --no-sandbox --disable-gpu \
  --window-size=1400,900 --virtual-time-budget=8000 \
  --dump-dom http://127.0.0.1:8098/harness.html
```

Expected: `24/24 passed`.

Note: on this box the headless-Chrome CLI can hang at GPU-process init
(after a reboot), so each e2e suite below is the primary gate and may need a
retry. The core lasso logic (checks 15–16) is also verified with a
node script (`~/ai/tmp/terrain-test/lasso-node-test.js`), which is the most
reliable path. The pointer-lasso *interaction* (check 17's browser e2e) is
verified end-to-end with a Playwright script
(`~/ai/tmp/terrain-test/lasso-e2e.js`) that drives the real page in headless
Chrome — it clicks a terrain tool, draws a lasso, and asserts the enclosed
region is modified while the camera does not pan. That invocation works here
(the bare Chrome CLI is what hangs at GPU init, not Playwright):

```sh
cd ~/ai/tmp/terrain-test
cp ../../terrain/index.html terrain-live.html
python3 -m http.server 8098 --bind 127.0.0.1 &
node lasso-e2e.js       # 7/7 assertions; exit 0 on pass
node water-e2e.js       # 16/16 assertions; exit 0 on pass
node walker-e2e.js      # 9/9 assertions; exit 0 on pass
node select-e2e.js      # 16/16 assertions; exit 0 on pass
node walker-props-e2e.js  # 39/39 assertions; exit 0 on pass
node move-e2e.js        # 30/30 assertions; exit 0 on pass
node tile-e2e.js        # 26/26 assertions; exit 0 on pass
node time-e2e.js        # 46/46 assertions; exit 0 on pass
node light-e2e.js       # 37/37 assertions; exit 0 on pass
node dialog-e2e.js      # 26/26 assertions; exit 0 on pass
node render-e2e.js      # 23/23 assertions; exit 0 on pass
node object-light-e2e.js  # 23/23 assertions; exit 0 on pass
node fields-e2e.js        # 74/74 assertions; exit 0 on pass
node texture-e2e.js       # 41/41 assertions; exit 0 on pass
node object-context-e2e.js  # 14/14 assertions; exit 0 on pass
node object-subtile-e2e.js  # 54/54 assertions; exit 0 on pass
node smoke-refactor.js  # 23/23 assertions; exit 0 on pass
node wasd-e2e.js        # 20/20 assertions; exit 0 on pass
node waterline-e2e.js   # 11/11 assertions; exit 0 on pass
node generate-e2e.js    # 65/65 assertions; exit 0 on pass
node gen-features-e2e.js  # 57/57 assertions; exit 0 on pass
node zones-e2e.js       # 45/45 assertions; exit 0 on pass
node walker-zone-e2e.js  # 34/34 assertions; exit 0 on pass
node scene-e2e.js        # 44/44 assertions; exit 0 on pass
node name-e2e.js         # 24/24 assertions; exit 0 on pass
node vegetation-e2e.js  # 47/47 assertions; exit 0 on pass
node mineral-e2e.js     # 28/28 assertions; exit 0 on pass
node track-e2e.js       # 19/19 assertions; exit 0 on pass
node types-e2e.js       # 41/41 assertions; exit 0 on pass
node world-e2e.js       # 25/25 assertions; exit 0 on pass
node world-river-e2e.js  # 29/29 assertions; exit 0 on pass
node world-view-e2e.js   # 19/19 assertions; exit 0 on pass
node world-map-e2e.js    # 32/32 assertions; exit 0 on pass
node settings-e2e.js     # 21/21 assertions; exit 0 on pass
```

`water-e2e.js` verifies the water datum by pixel count (land is green-dominant
`g > b + 10`, water is blue-dominant `b > g + 5` — the flat water surface
(51,108,116) has b−g = 8): with the water level at 0 the canvas has zero
water-ish pixels (all land), at 1 zero land-ish pixels (all wet), at 0.5 both
are present, and the water-pixel count is monotonic in the level. `setWater`
sets the live datum (the datum is fixed at generation, so the suite forces a
synchronous `render()` before pixel checks). It also drives the slider's
`input` event to check the user path records `pendingWater` without changing
the active datum, and that pressing **new terrain** applies the recorded level
(pixel counts move in the right direction vs the 0.5 baseline).

`waterline-e2e.js` verifies the waterline on the cliff walls by pixel: the bold
waterline (rgba(110,196,208,0.9), 2px) must run as one straight line along both
near edges — INCLUDING over the submerged tiles — and the wall below it must be
filled (water/rock), not the phthalo background void. For each edge it scans a
window at every visible segment midpoint at the water level (the stroke is a
diagonal, so a single midpoint pixel is often only partially covered; the
waterline family is matched by `b>=160 && g>=140 && r>=75 && b>g && g>r`, which
excludes the teal boundary stroke, flat water, rock, and background), asserts
the wall is filled 6px below the waterline over every submerged segment, and
checks straightness at 60 points per edge.

`walker-e2e.js` verifies the walker: it selects the walker tool, clicks the
canvas to place one (asserting type/size/bounds), checks the cube is drawn
(purple pixels), forces a deterministic step via `stepWalkers` (position
changes, stays in bounds), and samples the position over ~2.5 s to confirm the
walker moves on its own and stays in bounds.

`select-e2e.js` verifies selection: it places a cube at the centre and a
marker 5 tiles right (via `tileScreenPos`, also exercising the tile→screen
→`pickTile` round-trip), then clicks the cube and asserts the dialog is
visible with the correct type/position/size/height, that the canvas pixels
change (the straw selection diamond is drawn), that Escape deselects, that
clicking the marker switches the selection, that clicking an empty tile
deselects and places a new object, that the dialog's erase button removes the
selected object, and that a selected walker's position updates live in the
dialog over a ~3.2 s sampling window.

`object-context-e2e.js` verifies the object dialog's tile-context rows:
water, texture, field, illumination, and age. It places a cube at (60, 60)
and selects it, then asserts each row is populated and correct — the water
status is `wet`/`land`, the texture is `—` before anything is painted, the
field is `—` before a field exists, the illumination is a `#rrggbb` hex whose
swatch matches it, and the age is a short duration. It then drives each row
live: painting the tile's texture makes the texture row show `speckle`,
coupling the object to a fresh field (strength 1, inverse) makes the field row
read `testfield: 1.00` (the inverse falloff at the object's own source
position equals the strength), raising the global light intensity changes the
illumination hex, and moving the water datum above/below the tile's height
flips the water row between `wet` and `land`.

`object-subtile-e2e.js` verifies sub-tile placement: that `placeObject` stores
`si`/`sj` and positions the object at the sub-tile centre (`i + (si+0.5)/3`,
`j + (sj+0.5)/3`) for all nine sub-tiles of tile (62, 62); that the default
placement is the centre sub-tile (si=1, sj=1); that the marker is actually
drawn at the sub-tile position (pixel count over the marker's extent, and 0 at
the opposite sub-tile); that `pickSubTile` returns the correct (i, j, si, sj)
at each sub-tile's centre — including the two whose centres project into the
neighbouring tile's Voronoi cell on this sloped terrain; that a mouse click on
a sub-tile centre places the object there; that move mode follows the cursor at
sub-tile resolution and Escape restores i, j, si, sj; that the sub-tile
position survives a reload; that an old save without si/sj loads at the
footprint centre; that the point light follows the sub-tile position; and that
the render dialog's **show subgrid** checkbox toggles `showSubgrid` and
visibly changes the canvas (pixel diff).

`walker-props-e2e.js` verifies the walker properties: placement defaults
(locomotion random, habitat terrestrial, speed 1, target (0, 0)), that a
stationary walker never moves, that a random walker steps one sub-tile to a
neighbour on a forced `stepWalkers`, that a toward walker steps one sub-tile
per forced step towards (X, Y), holds position on arrival, and gets a straw
cross drawn at
the target tile (pixel count after an explicit `render()`), that habitat
gates movement against the water datum (aquatic walks on water, terrestrial
is blocked by water, amphibian walks on both), that a terrestrial walker on
a wet tile and an aquatic walker on a dry tile are **out of element** (the
derived `isOutOfElement` state holds them in place like stationary while
keeping their stored locomotion, resumes when the water datum changes, and
amphibians are never out of element), that the dialog shows the effective
locomotion ("out of element") and that choosing it stores stationary, that
"move to..." is disabled for non-walkers, that speed scales the step clock
(a 4× walker's sub-tile interval is 50–125 ms, and a step is skipped before
its due time and fires at/after it), and that the
dialog shows the properties for walkers only with values reflecting the
object, the target row visible only in toward mode, and inputs writing back
clamped to the map bounds. It also checks the render colours by pixel count:
a toward walker in bright purple (#A67BDC), a random walker in base purple
(#6B3FA0), and an out-of-element walker in muted grey (#7E8888).

`wasd-e2e.js` verifies the wasd-control locomotion state: that the walker is
stationary with no key held (the clock ticking does not move it), that a
single press of each of W/A/S/D steps exactly one sub-tile in the mapped
direction (W = j−1, A = i−1, S = j+1, D = i+1 at north), that holding a key
keeps stepping at the step-clock rate (a tick before due is skipped, one
at/after due fires), and that releasing the key stops it. It then verifies the
screen-relative mapping at every map rotation: for each of the four rotations,
each of W/A/S/D moves the walker in its fixed screen direction (W = up-right,
A = up-left, S = down-left, D = down-right) — the walker's screen position
(at constant height) before and after a single press is compared. Habitat is
checked twice: an amphibian wasd-control walker moves on water, and a
terrestrial walker is held — both while out of element (standing on water) and
when a press would step it from a land tile into a wet one. It also checks the
dialog: the locomotion select offers wasd-control and stores it, the wasd hint
row is visible only in wasd-control mode (and the target row hidden), and
switching to toward swaps them back.

`move-e2e.js` verifies move mode and dialog erase: it places a size-1 cube,
selects it, and confirms the dialog shows the move button; it starts move mode
(the canvas takes the `moving` class and the status line shows the
"move: click to drop · Esc to cancel" hint), confirms the object follows the
cursor with the button released, drops it on release (position held, move mode
ends, persisted to localStorage, and the cube is actually drawn at the new tile
by colour pixel count). It then cancels a move with Escape and confirms the
pre-pick position is restored. A size-3 cube is placed and moved to two visible
corner-adjacent tiles, asserting the anchor clamps to the map edge (footprint
stays in bounds) and the size is kept on drop. A walker is carried for well
over its step interval (it does not step while held) and its step clock is
reset on drop (it steps again afterwards). Finally the dialog erase button
removes the selected object, and a press-drag-release in move mode drops the
object instead of starting a lasso. Finally it verifies "move to...": the
button is disabled for a cube and enabled for a walker; clicking it enters
tile-select mode (the canvas gets the `move-to-select` class and the status
hint "move to: click a tile · Esc to cancel"); a click on a tile sets the
walker to **toward** locomotion with that tile as target (mode exits, target
stored), and the walker steps one tile closer on the next forced
`stepWalkers`; clicking the button again re-enters the mode, Escape cancels
it, and a drag in the mode does not start a lasso (the mode stays on). Note
the corner-adjacent tiles it uses (`(1,80)`, `(60,1)`) are chosen to avoid the
control card and the open plop dialog, which overlay the far-left/top of the
diamond; a tile hidden under a toolbar receives no pointer events.

`tile-e2e.js` verifies tile selection: it places a cube at the centre, uses the
inspect tool in two stages (first click selects the cube, second click steps
down to the tile) and asserts the dialog shows the correct position/height/water,
lists the cube, and shows no incoming walkers; that the
selection outline is drawn (canvas pixel diff); that the water status
flips with the water slider (0 → land, 1 → wet matching the tile's height); that
an empty tile shows no objects; that placing a cube on the selected tile updates
the dialog to list it and keeps the tile selected; that a toward-walker (frozen
before it can arrive) appears in "incoming" on its target tile (and not under
objects while it hasn't arrived); that selecting an object hides the tile
dialog (mutual exclusion); and that Escape and the close button both hide it. It
also confirms the outline draws with zero objects.

`dialog-e2e.js` verifies the dialog system: that the bottom menu bar exists
with its eleven buttons (terrain, edit, plop, object, tile, time, light,
render, fields, texture, zones), that
the time dialog is open and the light/terrain/edit/plop dialogs are closed by
default (the bar reflects all of it), that the object/tile buttons are disabled
with no selection, that the bar toggles the time, light, terrain, edit and
plop dialogs open/closed, that × closes the light/terrain/edit dialogs and the
bar clears their open mark, that selecting an object opens its dialog (bar
button enabled + open) and that the bar closes it (deselects), the same for
inspecting a tile (first click selects the object on it, second click selects
the tile), that dragging a dialog's card head moves it exactly by the
pointer delta (and persists the position to `localStorage`), that dragging
clamps to the viewport edge, that the position survives a reload, and that
dragging does not place objects or start a lasso.

`time-e2e.js` verifies the time dialog: that it is visible by default with the
clock playing at 1× and zero steps; that the sim clock advances at ≈real time
at 1×; that pause freezes the clock exactly (no catch-up on resume) and resume
continues from the paused instant; that the speed slider writes back and the
clock runs twice as fast at 2× (and resets to 1×); that step advances the clock
by one 600 ms tick (exactly while paused); that the clock and steps readouts
match `simTime` and `totalSteps`; that a walker's move increments the step
count by 1; that the day cycle is off by default (scrubber disabled, readout
following the clock); that turning it on derives the sun from the simulation
clock (noon at the seasonal peak altitude, midnight sub-horizon to the north,
winter noon lower than summer noon); that the day length writes back (300 s)
and the seasonal noon azimuth moves the noon sun with it; that scrubbing the
time of day (by slider or `setDayPhase`) lands the sun on that hour — at
06:00 the sun is on the horizon a quarter turn from noon; that the seasonal
altitude/azimuth sliders write back; that the readout shows "on"/"stop" with
the scrubber enabled while on and "off"/"start" with it disabled while off;
that the note names the connection to the simulation clock and step ticks;
that leaving the day cycle captures the sun into the manual light; that the
map is actually shaded by the cycle's sun (a pixel check: the scene at noon
is much brighter than at midnight, which fails if the sun position only
reaches the dialog readouts and not the lighting); that `formatSimTime`
formats 0, 6500 ms, 65000 ms and 3661500 ms as `00:00.00`, `00:06.50`,
`01:05.00` and `61:01.50`; and that the × and the bar's time button toggle
the dialog's visibility.

`light-e2e.js` verifies the lighting system: that the defaults are one warm
sun (azimuth 45 / altitude 45, colour (1, 0.945, 0.839), intensity 1) with a
dim blue ambient (level 0.15); that the day cycle is off by default with the
default parameters (day length 600 s, seasonal altitude 45°, noon azimuth
180°); that `setLight` clamps altitude to [−90, 90], intensity to [0, 2] and
azimuth to [0, 360], that `addLight` pushes a distinct cool second source and
`removeLight` drops it while removing the last light restores the sun (never
zero lights), that `setAmbient`/`setSeasonAlt` write back and clamp, that
`lightDir` returns unit vectors for the cardinal directions, that `shade`
gives ambient + one light for an up-facing face, that two lights superpose
(brighter than one), and that a sub-horizon light contributes nothing; that
while the day cycle is on the sun sliders are disabled and the readout shows
the derived position; and that the light dialog opens/closes, its sliders and
colour write back. It also checks the filled terrain by pixel: that the
sunlit face is brighter than the ambient-only face and that the night
(sub-horizon) scene is darker.

`render-e2e.js` verifies the render dialog: that it is closed by default (bar
button not open, `gridTransparency` 0, label "0.00", `waterOpacity` 1, label
"1.00"), that the bar's render button opens it and the × button closes it
(with the bar's open mark following), that dragging the gridlines slider to 1
sets `gridTransparency` to 1 and the label to "1.00", and that the canvas
actually changes when the transparency changes (a pixel diff between the
transparency-0 and transparency-1 renders, and again between 0 and 0.5). It
also verifies the water opacity slider: that it writes back to `waterOpacity`
and the label, and by pixel — with the whole map set to water — that at
opacity 0 two tiles at very different depths render different colours
(bathymetry), at opacity 1 they are identical (flat single-colour surface),
and at 0.5 the difference is intermediate. It then verifies the flat water
plane itself: it finds a coastal quad whose corners lie on both sides of the
water level (the crossing well inside the quad) and asserts the quad renders
both land and water pixels — i.e. the waterline cuts across the quad partway
up rather than colouring the whole quad one colour. It finally checks the
waterline seam on straddling tiles: it finds the tile whose v00→v11 diagonal
crosses the waterline with the largest "bend offset" (how far the diagonal's
crossing point sits from the straight chord between the two edge crossings),
and asserts the rendered waterline sits closer to the straight chord than to
that crossing point — a single straight line across the quad, not two
triangles bent through the diagonal (the old per-triangle fill left a faint
anti-aliased seam). It also asserts no unexpected page/console errors.

`object-light-e2e.js` verifies the per-object point light: that a freshly
placed object gets a complete light object (off by default, warm white
(1, 0.945, 0.839), intensity 1, range 4), that `pointLights` is empty while
nothing emits and carries one entry — at the object's centre lifted 0.3 above
the terrain, with range, intensity and colour — while it's on, and that the
entry follows the object when it moves; that the object dialog shows the
light block for plop-ables (cube/marker/walker) and hides it for a tree, with
the checkbox/colour/luminosity/range controls reflecting the object's light
and the rows hidden while the light is off; that checking **emit light**
turns the light on and shows the rows, and that the colour/luminosity/range
sliders write back to the object; and that, after flattening a region, the
light brightens a nearby tile (on > off), falls off with distance (nearer
tile brighter than farther), lights a tile within range, and leaves a tile
outside the range unlit (its render is unchanged). It also asserts no
unexpected page/console errors.

`fields-e2e.js` verifies the field primitive: the rank-0 potential
(superposition, strict `d < range` cutoff, symmetry, signed sources,
superposition of source + sink, and every falloff — inverse (the default,
`0.5/d` normalised to the strength at the source tile), linear, constant,
inverse-square — each driven through the real object-dialog select); the
rank-1 gradient (central differences, magnitude at the source, `magMax`);
the rank-2 Hessian (matching independent central-difference values, and the
cusp at the source where the potential peaks); the rank-0 tint by pixel
(warm source tile, cool sink tile, falloff with distance, out-of-range tiles
untouched); the rank-1 arrows (white overlay pixels appear in arrows mode,
and contours are drawn as straw pixels after switching the dialog's mode
select to *contours*); the rank-2 squares (white overlay pixels in squares
mode); the object coupling (the fields dialog has no source controls — the
object dialog's field-source select/strength/range/falloff write to the
object, the block is hidden for trees, deselecting uncouples, removing a
field decouples); a real move drags the source with the object and an erase
removes it; and persistence across a reload (fields, the object's fieldSource
including its falloff and the selected field restored — a legacy save with
phantom sources loads with the sources dropped). It also asserts no unexpected
page/console errors.

`texture-e2e.js` verifies per-tile textures: the registry contract (bitmap
types carry a `bitmap`, Wang types carry `state` + a symmetric `edge` + the
full 3⁴ tile set with a complete O(1) `tileMap`), the texture dialog (hidden
by default, opened from the bar, lists both types, paint/clear tools), the
lasso paint (painted tiles all carry the selected type, the region is centred
on the canvas, heights are untouched), the render (painted tiles show the
Wang texture's edge strips, an isolated unpainted flat tile shows none,
submerged painted tiles render as water while keeping their texture in the
data), the bitmap pool (speckle varies by tile position), persistence
across reload (the painted tiles and only those non-null), and steep-tile
alignment: a convex non-parallelogram quad (four corner heights differ, so
the old parallelogram mapping drifts the texture by
(h10 + h01 - h00 - h11) × 60 px = 24 px here) is painted with a
quartered-colour bitmap and its visual centre (on the v00–v11 diagonal)
must read the texture's top-left (red) quadrant — the single affine lands
it at texture coordinate (0.36, 0.36), while the old parallelogram mapping
reads (0.8, 0.8), the bottom-right (yellow) quadrant there. It also asserts
no unexpected page/console errors.

`generate-e2e.js` verifies the noise-generation controls: that the defaults
(seed 1337, noise scale 16, height scale 1) reproduce the original terrain
(the heightmap spans exactly [0, 1]); that the generation sliders are
**non-live** — `setSeed`/`setNoiseScale`/`setHeightScale`/`setResolution`
record their value without touching the heightmap, and only **new terrain**
rebuilds it (the same seed + noise scale after a second "new terrain"
reproduces the identical terrain); that **height scale** is a *true* scaling
of the heightmap data — at 2 the heightmap spans [0, 2] after "new terrain"
(label "2.00"), at 0.5 it spans [0, 0.5], so with water 0.5 there is no land
at all; that the water datum stays an absolute level and its slider stays
live (moving it does not regenerate the heightmap); that the sliders and seed
input drive the state via their `input`/`change` events without regenerating;
that the regenerate button is gone from the DOM while `regenerate()` (the API)
keeps every collection; and that the render **height** slider lives in the
render dialog (not the terrain one) and still drives the render scale. It also
asserts no unexpected page/console errors.

`gen-features-e2e.js` verifies the heightmap-generation extensions (see
[Heightmap generation](#heightmap-generation)): the defaults (octaves 3,
persistence 0.5, lacunarity 2, all edges freeform, edge radius 0.35,
river off with enter `n` / exit `s`, width 4, depth 0.5, slope 0.25,
valley slope 1, enter/exit offset 0.5); that all the new
setters record their values non-live (the heightmap is unchanged until
**new terrain**); that the sliders and selects drive the state (octaves via
`input`, edge modes via `change`, the river checkbox, the offset, slope and
valley slope sliders) and update their
readouts; that a **water** edge drives its edge row to 0 and keeps the
region within the radius below the datum while leaving the terrain outside
the radius bit-identical to the baseline, that a **land** edge drives its
edge row to 1 and keeps the region above the datum, and that a larger edge
radius drains more tiles; that the **river** keeps every centreline vertex
below the datum, leaves the off-channel terrain bit-identical to the baseline,
and marks the channel tiles as the water biome (for both the `n`→`s` and
`e`→`w` routes, so the routing is correct); that the enter/exit offsets
place the channel at different points along the edges (and leave the rest of
the map unchanged), that a wider river wets more
tiles and a deeper river lowers the channel floor (centreline mean), that
a steeper slope lowers the whole channel (a valley), and that the **valley
slope** shapes the cross-section (valley slope 0 — flat bottom — wets the
whole channel and keeps every channel vertex at or below the bed, while
valley slope 1 — sharp V — leaves the outer band shallower and less wet);
that the fBm parameters change the terrain and that the same parameters
reproduce the same terrain; and that a reload restores the edge modes, edge
radius, river settings, fBm parameters and the heightmap exactly, and syncs
the DOM sliders. It also asserts no unexpected page/console errors.

`name-e2e.js` verifies the scene name and the **new terrain** button: that a
fresh load defaults the name to "New Terrain" (input, state and scene key
agree); that typing a name persists it into the scene and survives a reload;
that **new terrain** resets the name, clears all objects, zones, fields and
custom textures, resets the camera, and regenerates the heightmap from the
current (non-live) generation-slider values — with the water level back to
0.5 — and that the reset survives a reload; that the regenerate button is
gone from the DOM while `regenerate()` (the API) rebuilds only the heightmap
and keeps every collection.

`vegetation-e2e.js` verifies the vegetation object: that the plop dialog's
vegetation group offers the herb/shrub/tree leaves and a click on the herb leaf
(size-1 preset) places a single-tile vegetation with the plop-size-1 defaults
(base size 1/3, height 0.05, both ratios 1, blocks-walkers checked); that the plop size slider drives the dimensions
linearly (size 4 = the midpoint, size 8 = big tree with base size 1, height
0.5); that it is drawn on the canvas as two stacked green cuboids (green
pixels, `#4CAF50`); that the object dialog shows the vegetation properties and
the light block (it is plop-able) and each control writes back (base size,
height, height ratio, width ratio) with the base size clamped to [1/3, 1],
the height ratio clamped to [0.25, 8] and the width ratio clamped to
[0.25, 8]; the numeric display of each slider follows it;
that unchecking **blocks walkers** clears the flag; that a toward walker aimed
at the vegetation's tile never enters it while it blocks and reaches it once
it is unblocked; that all properties survive a reload; and that re-typing a
multi-tile cube to vegetation collapses it to a single tile with the current
plop size's dimensions and both ratios of 1. It also asserts no unexpected
page/console errors.

`mineral-e2e.js` verifies the mineral object: that the plop dialog's mineral
group offers the cobble/boulder/cairn leaves and a click on the cobble leaf
(size-1 preset) places a single-tile mineral with the plop-size-1 defaults
(msize 1/3, mheight 0.05, classified LANDSCAPING/MINERAL/COBBLE/UNDEFINED);
that the plop size slider drives the tertiary (size 1 = COBBLE, 4 = BOULDER,
8 = CAIRN) and the dimensions linearly (size 4 = the midpoint, size 8 = cairn
with msize 1, mheight 0.5); that it is drawn on the canvas as a stone-coloured
wireframe cuboid (`#A58F73`) and that the cairn (size 8) draws more stone
pixels than the baseline (the two-stone stack); that the object dialog shows
the mineral type label and the light block (it is plop-able) with no
vegetation props; that all properties survive a reload (msize, mheight and the
tertiary); and that re-typing a multi-tile cube to mineral collapses it to a
single tile with the current plop size's dimensions, classified COBBLE at
size 1. It also asserts no unexpected page/console errors.

`types-e2e.js` verifies the four-tier type system: that the served
`types.json` parses with the expected hierarchy (the GENERIC primary, the
LANDSCAPING → VEGETATION → HERB/SHRUB/TREE and LANDSCAPING → MINERAL →
COBBLE/BOULDER/CAIRN branches, and the LUDIC → MARKER → UNDEFINED branch,
each tertiary carrying quaternary [UNDEFINED, GENERIC]); that a freshly placed
cube gets the default types (GENERIC/UNDEFINED×3) and the object dialog shows
a data-driven type block whose per-tier options are exactly the valid values
under the chosen parents; that changing a tier updates the stored type and
persists it; that an invalid tier value is reset to the tier default by
`normalizeTypes` (so a type can never take a value that does not exist under
its parents); that the types survive a reload and that an old save without a
`types` field migrates to the defaults; that plop-able vegetation at sizes 1,
3 and 8 is classified HERB, SHRUB and TREE under LANDSCAPING/VEGETATION; that
biome auto-placement classifies every placed vegetation by its biome (scrubland
→ SHRUB, forest → TREE); and that a freshly placed marker gets
LUDIC/MARKER/UNDEFINED/UNDEFINED with the type block's per-tier options
(MARKER / UNDEFINED / [UNDEFINED, GENERIC]). It also asserts no unexpected
page/console errors.

`zones-e2e.js` verifies the zone primitive: the dialog is closed by default
and the bar opens/closes it; **add** creates a named zone (an empty name gets
the default *zone 2*), the fresh zone is selected, the name input is cleared
after adding, and the dialog shows the name and tile count; selecting a zone
in the select updates the selection; **delete** removes the selected zone and
clears the selection; the lasso-add tool sets the zone tool, a lasso adds the
enclosed tiles to the selected zone (including the map-centre tile), a
second lasso over the same region adds no duplicates (set semantics), and the
heightmap is untouched by zone edits; a second zone receives the same lasso
tiles (multi-membership); the overlay tints a zone tile with the purple
blend (pixel check against the pre-add colour) and leaves non-zone tiles
untouched; and zones, tile counts and the selection survive a reload. It
also verifies the per-zone colour: a fresh zone carries the default purple
`#6B3FA0`, the colour picker in the zones dialog sets the selected zone's
colour (dialog value, localStorage and the rendered overlay — a pixel check
against the untinted baseline — all follow), and the picker reflects the
selection (the other zone keeps its own colour); and the render dialog's
**render zones** toggle: off removes every overlay (pixel check that the
zone tile is untinted), on restores them (pixel check of the purple blend).
It also asserts no unexpected page/console errors.

`walker-zone-e2e.js` verifies the zone constraint on walkers: that a confined
(random) walker stays within its zone for 30 forced steps while still moving
(30 sub-tile steps); that a walker on a tile outside its confined zone holds
position and keeps its stored locomotion; that the dialog shows the effective
"out of zone" state, and picking it stores stationary; that the walker
resumes once its tile is lassoed into its confined zone — asserted on the
step counter, since a random walk can return to its exact starting sub-tile;
that a forbidden zone is never entered over 30 steps while the walker still
moves; that a forbidden tile inside the confined zone is never entered
(forbidden wins over confinement); that a wasd tap does not move an
out-of-zone walker; that the dialog's zone select and forbidden-zone
checkboxes set and clear the constraints; that the constraints survive a
reload; that removing a zone clears the walker's references to it; that the
walker moves freely again once all constraints are removed; and that an
out-of-zone walker is drawn in muted orange (`#E08A4E`) while an in-zone one
is not. It also asserts no unexpected page/console errors.

`world-river-e2e.js` verifies the D8 flow-accumulation hydrology: that the
computed channel set is byte-identical to an independent hydrology
recomputation run inside the page (Dijkstra minimax fill-to-spill with the
boundary ring as sea at level 0, flat components resolved by BFS to the
neighbour nearest the component's exit, the threshold derived from
riverCount — `max(2, round(64 / riverCount))` — and the land restriction to
above-water cells), that the raw (unpruned) channel set is byte-identical to
an independent hydrology recomputation, that the pruned channel set is too
(the page prunes its own channels with its own flow field), that 4161 channels
and 83610 land cells exist at the defaults (rc=1, er=0.15), that channels are
interior-only (no boundary cell is a channel), that every channel drains to
the sea, that flow is non-increasing in filled height along every channel
chain, that confluences exist (111 at defaults), that dry highland reaches
exist (3565 channels above the water level) and wet reaches exist (596
below), and that channel heights span the water level; that riverCount=0
gives no channels, riverCount=1 gives 4161 channels, riverCount=16 gives
37842 channels, and that the raw hydrology is a monotone superset in river
count (rc=1 ⊆ rc=16); that erosion=0 leaves the pristine land mask (85022)
while erosion=0.30 lowers it (79036, monotone in erosion, both measured at
rc=4),
that the channel set is invariant to erosion, that erosion only lowers the
surface (no cell rises), and that erosion carves every channel cell (no
channel left pristine — the in-place 3×3 box blur smears the carve beyond
the channel cells in the sweep direction, so the invariant is "all channels
carved", not "all carved cells within 1 of a channel"); that
`setWorldMapParams` accepts riverCount=1/erosion=0.25, stores them in
`world.worldMap`, and gives 4161 channels / 82367 land; that the parameters
and the channels survive a reload; that the channel network renders (river
pixels > 0, counted by the `g > r && b > r && r > 140` classifier — no land
band colour satisfies it, and sea is excluded by r<140); that the pill
shows the river count ("1 river"); and that riverCount=0 draws no channels
and says "no rivers".

`world-river-local-e2e.js` verifies the translation of the world map's river
network onto the local per-tile maps: that at least one tile carries world
river segments, that the sea tile (0,0) has none, that at least one segment
reaches a tile edge, and that every segment endpoint is a cell centre or on
a tile edge (entry/exit locations are respected); that the local confluences
(counted from the per-tile segment graph — cell-centre nodes with degree ≥ 3,
summed over all tiles) match the world map's confluences exactly (8-adjacent
channel cells with degree ≥ 3), and that every local confluence sits at a
cell centre; that `riverWidth` controls the carved extent (width 2 carves
the tile, width 8 carves strictly more than width 2); and that `riverCount=0`
falls back to the manual river (rc=0 + a position produces the same base as
the manual river alone, while rc=1 + a position differs — the world river
takes precedence).

`world-view-e2e.js` verifies the flat 2D world view itself: the overlay is
visible with 1024 canvases and a highlighted active tile, every canvas is
painted (the flat-land and flat-water tiles render uniformly with the right
dominant colour), the side panel shows the selected tile's gen params, clicking
a tile selects it (pill + selected outline, view stays open), and the open-tile
button loads the selected tile and hides the overlay.

`world-map-e2e.js` verifies the world map (fBm heightmap — the single
source of every tile's water level): that `generateWorldMap` returns a
512×512 fbm in [0,1] with an exact land pixel count (seed 1337, water 0.60,
1 river, erosion 0.15 → 83610 land cells — the level crossing of the carved
surface with radial falloff) and substantial land (30–70% of the map),
cached by the full parameter set (same params → same object, different
params → different object, defaults recompute); that
`tileWorldWaterLevel` classifies the tile's 16×16 patch into three classes —
corner (0,0) ocean (0.65), center (15,15) land (0.25), left-edge (0,15) sea
(0.65) — with exactly two water levels present, the exact 3-class
distribution at the defaults (657 ocean / 367 coastal+inland), and land
(coastal+inland) tiles a substantial fraction of the island (367 at defaults);
that the rendered mini map (520×520, world view open) has sea corners
(17,44,69) with sea and land both dominant, the river channel network drawn
(rivers present) and the pill reading the river count ("1 river" at defaults);
that `setWorldMapParams` rejects invalid values (null, non-object, missing
field, out-of-range seed/scale/octaves/persistence/lacunarity/water/riverCount/erosion
— `world.worldMap` untouched), rounds a fractional seed (0.5 → 1), accepts
riverCount/erosion when in range, accepts a valid full param set (seed 4321)
and recomputes every tile's water level to match the new map (0 mismatches,
exact distribution 419 ocean / 605 coastal+inland), that the
water-level param itself changes the classification (4321 @ 0.8 → center is
ocean, 1004 ocean / 20 coastal+inland), and
that the full param set and per-tile water consistency persist across a reload
(1024 tiles materialised).

`world-classify-e2e.js` verifies the per-tile classification: that every tile
gets a valid type (`inland`/`sea`/`coastal`) and every edge is `water` or
`free` (never `land`), that the water level matches the class
(0.65 sea / 0.25 inland & coastal), that all three types are present, that the
corner tile (0,0) is sea with all free edges (no forced water border), the
center tile (15,15) is inland with all free edges, and the left-edge tile
(0,15) is sea — the island is centred, map edges are sea — that the edge rule
matches an independent recount of the land array (including the extra coastal
pass), that `freshTile` carries the classification's water level, edge modes
and edge radii for all 1024 tiles, that
`setWorldMapParams` recomputes both for every materialized tile, that the
rendered mini map shows all 31 internal grid boundaries — checked along each
line's full height, where dark (r < 16) pixels only exist where the line
crosses sea (over the darkest land band the line only darkens to r ≈ 40); it
must run on the *first* `showWorldView` render, before any selection, because
the selected-tile highlight is drawn at the same x as boundary i=1 and would
cover it — that clicking a tile on the mini map selects it (idx, pill,
`selected` class on the grid canvas), that the selection highlight changes
the canvas (pixel diff), and that the side panel's coastline row shows the
type and the coastal edges.

`settings-e2e.js` verifies the **settings** dialog and its **purge all state**
button. It seeds a stale world — a 32×32 grid (n: 32) of 1024 tiles with 16
distinct generation seeds (seed `1000 + (i % 16)`, so the seed depends only on
the column) — into `localStorage` via `addInitScript` guarded by a load
counter — it seeds only on the first load, so the page loads the stale world
into memory exactly like a user's scenario, and the counter survives the
purge reload, so the purge reload reads empty storage and starts fresh. It
asserts the dialog exists, is hidden by default, opens/closes via the bar
button and ×, and that the stale world loads as 1024 tiles with 16 distinct
seeds (the seeded pattern survives: tile 0 keeps its seed, which
`buildScene` carries into the active tile) and renders non-identically in the
world view (the reported bug). It then stubs `confirm()`, clicks **purge all
state**, and asserts that after the reload the world has 1024 tiles all
sharing one gen seed, with empty deltas, a persisted world that is identical
(stale state cleared from storage), and 1024 pixel-identical world-view
canvases. The
purge also proves the
`_suppressSave` fix: the page's `beforeunload`/`visibilitychange` auto-save
(`flushScene`) would otherwise write the in-memory scene back to storage during
the reload, re-seeding the stale world.

`track-e2e.js` verifies the tracked object: it places a walker, selects it, and
asserts the object dialog shows the (unchecked) **track camera** checkbox;
checking it sets the tracked object and centres the camera exactly on the
object (screen distance computed with the same projection as `drawObjects` —
`objectPos` + `tileAvg` + `gridScreenPos`); it samples over ~1.6 s while the
walker wanders and asserts the object stays within 1.5 px of the canvas
centre on every sample (and that it actually moved); it makes the walker
stationary, then wheel-zooms and asserts the scale changes while `camX`/`camY`
stay locked and the object remains centred; it rotates the map and re-checks
centre; it unchecks and forces a step, asserting the object drifts off-centre
(no more following); it re-tracks and erases the object, asserting the tracking
clears; finally it places and tracks a second walker, asserts the object
carries `tracked: true`, and reloads the page to assert the tracking survives
and the camera is re-centred. It also asserts no page/console errors.

## Performance

- **Day-cycle sun is quantised** (2026-12-26): the frame loop syncs
  `lights[0]` with `sunPosition()` every frame (dialog readouts stay live), but
  marks the map dirty only when the sun has moved ≥ `SUN_STEP` (0.25°) in
  azimuth (wrap-aware, `min(d, 360−d)`) or altitude since the last **render**
  — measured against the last rendered position, not the previous frame. At
  1× speed the sun crawls ~0.01°/frame, so per-frame re-shading was pure
  waste. Measured (headless Chrome, swiftshader): day-cycle FPS 15.7 → 52.0,
  `render()` cost 60.86 → 56.06 ms; default cycle and interactions unchanged
  (60.3 FPS, gridPos ~0.001 ms).
- **Do NOT batch same-colour quads into one `Path2D` fill** (measured
  2026-12-26): filling a single path with ~8000 water sub-paths (~32k edges)
  costs 230 ms vs 60 ms for per-quad fills — the rasterizer's
  winding-number scanline scales with total edge count in one fill, so one
  big fill is ~4× slower than many small ones. Water stays per-quad
  `fillPoly`.
- **A geometry cache is not worth it** (considered, skipped): it would only
  recover the ~24% JS-geometry share of render cost (~52 → ~55 FPS in the day
  cycle), interactions always invalidate it (every edit changes `H`), and the
  swiftshader render cost is not representative of GPU-accelerated machines.

Bench (archived at `~/ai/tmp/archive/bench.js` after the 2026-12-26 pass):
`node bench.js` against `terrain-live.html` on :8098 reports render cost,
day-cycle/default FPS, gridPos cost, and per-frame DOM dialog work.

## Test hooks

`window.__terrain` exposes `setSource`, `loadImage`, `makeDemo`,
`resetView`, `setResolution`, `setHeight`, `setSeed`, `setNoiseScale`,
`setOctaves`, `setPersistence`, `setLacunarity`, `setEdge`, `setEdgeRadius`,
`setRiverOn`, `setRiverEdge`, `setRiverWidth`, `setRiverDepth`,
`setRiverSlope`, `setValleySlope`, `setRiverOffset`,
`setHeightScale`, `regenerate`, `newTerrain`, `heightAt`, `setVertexHeight`, `heightAtF`,
`placeObject`, `removeObject`, `clearObjects`, `setTool`, `pickTile`,
`gridPos`, `tileScreenPos`, `tileCorners`, `flattenRect`, `setAmount`, `setWater`,
`pointInPolygon`, `lassoVertices`, `applyLasso`, `setObjSize`, `pushUndo`,
`undo`, `stepWalkers`, `isWaterTile`, `canEnter`, `render`,
`findObjectAt`, `selectObject`, `selectTile`, `deselect`,
`objects`, `walkers`, `selectedObject`, `selectedTile`, `trackedObject`,
`updateTileDialog`, `objectsOnTile`, `walkersTowardTile`,
`camX`, `camY`, `scale`,
`simTime`, `timePlaying`, `timeSpeed`, `totalSteps`,
`toggleTimePlaying`, `setTimeSpeed`, `stepOnce`, `formatSimTime`,
`N`, `pendingN`, `amount`, `water`, `genSeed`, `genNoiseScale`, `heightScale`,
`genOctaves`, `genPersistence`, `genLacunarity`, `edgeModes`, `edgeRadius`,
`riverOn`, `riverEnter`, `riverExit`, `riverWidth`, `riverDepth`,
`riverSlope`, `valleySlope`, `riverEnterOffset`, `riverExitOffset`, `heightmap`,
`gridTransparency`, `waterOpacity`, `setWaterOpacity`, `mapRotation`,
`setMapRotation`,
`lassoPath`,
`objSize`, `lights`, `ambient`, `dayCycle`, `dayLengthMs`, `dayPhaseMs`,
`seasonAlt`, `seasonAz`, `setLight`, `addLight`, `removeLight`, `setAmbient`,
`setSeasonAlt`, `setSeasonAz`, `setDayLength`, `setDayPhase`, `toggleDayCycle`,
`sunPosition`, `lightDir`, `shade`, `pointLights`, `toHex`, `timeOfDay`,
`formatDayTime`, `fields`, `selectedField`, `fieldData`, `fieldPotential`,
`sourcePotential`, `fieldGradient`, `fieldHessian`, `fieldMagnitude`,
`fieldTintColour`,
`refreshFieldData`, `addField`, `removeField`, `setSelectedField`,
`zones`, `selectedZoneId`, `selectedZone`, `addZone`, `removeZone`,
`setSelectedZone`, `addZoneTiles`, `saveZones`, `loadZones`,
`updateZonesDialog`,
`world`, `activeTile`, `loadWorld`, `buildWorld`, `flushWorld`,
`readWorld`, `loadTile`, `worldTileIndex`, `worldRc`, `computeDelta`,
`generateBase`, `freshTile`, `freshTiles`,
`generateTileBase`,
`showWorldView`, `hideWorldView`, `renderWorldView`,
`renderTileTopdown`, `selectWorldTile`, `generateWorldMap`, `worldMapParams`,
`worldMapSeed`, `tileWorldWaterLevel`, `tileWorldClassification`,
`setWorldMapParams`, `renderWorldMap`, `syncWorldMapInputs`,
`state` for
programmatic driving (used by the harness). `tileScreenPos(i, j)` returns the
screen coordinates of a tile's top-face centre (the inverse of `pickTile`).
`lightDir(azimuth, altitude)` returns the unit direction toward a light;
`shade(base, nx, ny, nz, lightDirs)` returns the superposed colour for a face
(normal `n`, base colour `base`) as [r, g, b] 0..255.
