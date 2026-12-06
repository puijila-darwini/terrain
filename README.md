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
| click | place the selected object on the tile under the cursor |
| right-click | erase the object on that tile |
| drag | pan (grab semantics — terrain follows the cursor); with the flatten tool active, drag paints instead |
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
ground. Objects persist in `localStorage` (`terrain-objects-v1`); the clear
button (or `clearObjects()`) removes them all.

## Terrain manipulation

The **flatten** tool (with the brush-radius slider, 1–10 tiles, default 2)
shapes the terrain itself. Click or drag: the target height is captured from
the terrain point under the cursor at stroke start, then every vertex within
the brush radius is set to that height — a flat plateau. The brush centre is
height-aware: `gridPos` solves the projection by fixed point, because the
vertical lift (`h * hs`) shifts the `(i+j)` coordinate by up to
`hs/(C*scale)` tiles, so the brush lands on the tile actually under the cursor
(on flat ground the two coincide). Each stroke (click or drag) pushes one
undo entry; the **undo** button restores the height map (stack of up to 20
snapshots, cleared when the source image or resolution changes). Flattening
is the prerequisite for multi-block plops — multi-tile objects follow.

## Box integration

Served by boxweb's `handler` tier (the bytes live in this tree, no extra
port): `http://Memphis.local/web/terrain/`. The route is in
`boxweb/registry.toml` (`slug = "terrain"`, group `Lab`). Unpublish by
deleting that row — registry edits are live, no restart.

## Testing

Headless-Chrome harness with 18 checks (harness kept at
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

Expected: `18/18 passed`.

## Test hooks

`window.__terrain` exposes `setSource`, `loadImage`, `makeDemo`,
`resetView`, `setResolution`, `setHeight`, `heightAt`, `heightAtF`,
`placeObject`, `removeObject`, `clearObjects`, `setTool`, `pickTile`,
`gridPos`, `flattenRegion`, `setBrushRadius`, `pushUndo`, `undo`, `objects`,
`brushRadius`, `state` for programmatic driving (used by the harness).
