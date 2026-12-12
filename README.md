# Terrain

Any image becomes a landscape. Drop an image in, each pixel's luminance
becomes a tile height, rendered as a scrollable isometric wireframe —
no fills, no shading.

## What it is

A single self-contained HTML page (`index.html`) — vanilla JS + Canvas 2D,
no dependencies, no server of its own.

Image pipeline:

- Luminosity: Rec. 709 (`0.2126R + 0.7152G + 0.0722B`)
- Image drawn into an (N+1)×(N+1) grid, normalised to [min, max] → [0, 1]
- 2:1 isometric projection, camera centred on the terrain, per-frame
  viewport culling in grid space
- 8 height colour bands (dark teal → straw); boundary stroked straw

## Interaction

| Input | Action |
|---|---|
| click | place the selected object on the tile under the cursor — or, if the tile already has an object, select it (the erase tool still erases on click) |
| right-click | erase the object on that tile |
| Escape | close the object properties dialog (deselect) |
| drag | pan (grab semantics — terrain follows the cursor); with a terrain tool active, drag draws the lasso outline instead |
| wheel | zoom, anchored on the cursor |
| two-finger pinch | zoom |
| arrow keys | pan |
| R / space | reset view |

Images: drag & drop or paste. A procedural demo terrain renders by default,
so the page is never empty.

## Objects

Three wireframe object types — tree, cube, marker — placed on tiles via the
tool buttons in the control card (click to place, right-click or the erase
tool to remove). An object sits on the tile's actual top face (average of the
four corner heights), so it follows the terrain. Picking uses the nearest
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
footprint contains the clicked tile. Objects persist in `localStorage`
(`terrain-objects-v1`); the clear button (or `clearObjects()`) removes them
all. Old saved objects (no size) load as size 1.

## Terrain manipulation

Four terrain tools — **flatten**, **raise**, **lower**, **smooth** — shape the
terrain itself. All four are **lasso-driven**: click and drag to draw a closed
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
The lasso centre is height-aware: `gridPos` solves the projection by fixed
point, because the vertical lift (`h * hs`) shifts the `(i+j)` coordinate by up
to `hs/(C*scale)` tiles, so the outline lands on the tiles actually under the
cursor (on flat ground the two coincide). Each committed lasso pushes one undo
entry; the **undo** button restores the height map (stack of up to 20
snapshots, cleared when the source image or resolution changes). Multi-tile
plops use a rectangular flatten (`flattenRect`): placing a size-`n` object
levels its `n`×`n` footprint to the cursor height (see Objects).

## Water

A single datum level (the **water** slider, 0–1, step 0.01, default 0.5)
splits the heightmap into land and wet: every wireframe edge whose endpoint
average height is below the datum is drawn as water, everything at or above
it is land. Land keeps the existing height-banded colour (dark green → straw);
submerged edges get a depth-graded blue (deeper bands darker navy, bands near
the waterline lighter teal). The outer boundary is split the same way — straw
where it's land, teal where it's submerged. Moving the slider only re-renders:
it changes no heights and pushes no undo entry.

## Walkers

The **walker** is a fourth object type (after tree/cube/marker): a single-tile
wireframe cube that wanders the map on its own. Click to place one (the size
slider is ignored — a walker is always size 1); it then steps to a random
in-bounds neighbour tile every 600–1500 ms, always sitting on the current
height of the tile it occupies. Walkers persist in localStorage like the other
objects — on reload each keeps its position and resumes wandering with a fresh
step delay. They are drawn in deep royal purple (`#6B3FA0`) to distinguish them
from the static green cube.

A selected walker can be sent **route to** another object: the dialog's
"route to…" button (visible only for walkers) enters a pick mode where clicking
another object sets it as the target — the walker then steps one tile per
clock tick towards the target's centre tile (the centre tile for multi-tile
objects), holding its position once it arrives. A moving target is chased, and
a missing target (erased) or an empty click (cancel) falls the walker back to
wandering. The "clear route" button resets the target explicitly. A walker on
an active route is drawn in a brighter purple (`#A67BDC`) so it is recognisable
at a glance. The route is a session-only reference: it is not persisted to
localStorage, so a reloaded walker resumes wandering.

## Selection & properties dialog

Every placed object can be selected: **left-clicking a tile that holds an
object selects it** (with the erase tool active, that same click erases the
object — the erase tool keeps its destructive behaviour). A fixed dialog card
appears bottom-right (house style) showing the object's type (as the card
head), position `(i, j)`, size (`n×n`), and the terrain height under its
footprint (average of the footprint's corner vertices). The **erase** button
removes the object; **×** or **Escape** closes the dialog.

The selection is drawn on the canvas as a straw diamond around the object's
footprint at its average height, so it follows walkers as they move. The
selection is tracked as an object reference (not an index), so it survives
splice reordering; it is cleared when the selected object is erased or when all
objects are cleared. Clicking an empty tile deselects (and places a new object
with the active tool); clicking another object switches the selection to it.
A selected walker's position is refreshed live in the dialog as it steps
(`updateDialog` runs whenever a selected walker moves).

For walkers the dialog carries two extra buttons (see the Walkers section for
routing behaviour): **route to…** (enters pick mode; while picking the button
is disabled and reads "picking… (click another object)", and the status line
shows the cancel hint) and **clear route** (visible only while a target is set,
clears the target). In pick mode, clicking another object sets the target and
the walker stays selected; clicking an empty tile cancels the pick without
placing anything; clicking the selected walker itself is a no-op.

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
cp ../../small/terrain/index.html terrain.html
python3 -m http.server 8098 --bind 127.0.0.1 &
google-chrome --headless=new --no-sandbox --disable-gpu \
  --window-size=1400,900 --virtual-time-budget=8000 \
  --dump-dom http://127.0.0.1:8098/harness.html
```

Expected: `23/23 passed`.

Note: on this box the headless-Chrome CLI can hang at GPU-process init
(after a reboot), so the full 23-check harness above is the primary gate but
may need a retry. The core lasso logic (checks 15–16) is also verified with a
node script (`~/ai/tmp/terrain-test/lasso-node-test.js`), which is the most
reliable path. The pointer-lasso *interaction* (check 17's browser e2e) is
verified end-to-end with a Playwright script
(`~/ai/tmp/terrain-test/lasso-e2e.js`) that drives the real page in headless
Chrome — it clicks a terrain tool, draws a lasso, and asserts the enclosed
region is modified while the camera does not pan. That invocation works here
(the bare Chrome CLI is what hangs at GPU init, not Playwright):

```sh
cd ~/ai/tmp/terrain-test
cp ../../small/terrain/index.html terrain-live.html
python3 -m http.server 8098 --bind 127.0.0.1 &
node lasso-e2e.js   # 7/7 assertions; exit 0 on pass
node water-e2e.js   # 12/12 assertions; exit 0 on pass
node walker-e2e.js  # 9/9 assertions; exit 0 on pass
node select-e2e.js  # 16/16 assertions; exit 0 on pass
node route-e2e.js   # 26/26 assertions; exit 0 on pass
```

`water-e2e.js` verifies the water datum by pixel count: with the water level
at 0 the canvas has zero water-ish pixels (all land), at 1 zero land-ish
pixels (all wet), at 0.5 both are present, and the water-pixel count is
monotonic in the level. It also drives the slider's `input` event to check
the user path updates `state.water` and the label.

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

`route-e2e.js` verifies the walker route feature: it asserts the route button
is visible for walkers and hidden for other types, that clicking it enters
pick mode (disabled button + hint label + status-line hint), that clicking
another object sets it as the target (dialog shows the target type, clear
button appears, the walker stays selected), that the walker then steps
deterministically towards the target's centre tile (forced steps via
`stepWalkers`) and holds position on arrival (dialog position updates live),
that clear route resets the button and the walker resumes wandering, that an
empty click in pick mode cancels without placing an object, that clicking the
selected walker itself keeps pick mode, and that erasing the target object
clears the route.

## Test hooks

`window.__terrain` exposes `setSource`, `loadImage`, `makeDemo`,
`resetView`, `setResolution`, `setHeight`, `heightAt`, `heightAtF`,
`placeObject`, `removeObject`, `clearObjects`, `setTool`, `pickTile`,
`gridPos`, `tileScreenPos`, `flattenRect`, `setAmount`, `setWater`,
`pointInPolygon`, `lassoVertices`, `applyLasso`, `setObjSize`, `pushUndo`,
`undo`, `stepWalkers`, `findObjectAt`, `selectObject`, `deselect`,
`objects`, `walkers`, `selectedObject`, `amount`, `water`, `lassoPath`,
`objSize`, `state` for
programmatic driving (used by the harness). `tileScreenPos(i, j)` returns the
screen coordinates of a tile's top-face centre (the inverse of `pickTile`).
