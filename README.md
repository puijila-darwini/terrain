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
| drag | pan (grab semantics — terrain follows the cursor) |
| wheel | zoom, anchored on the cursor |
| two-finger pinch | zoom |
| arrow keys | pan |
| R / space | reset view |

Images: drag & drop or paste. A procedural demo terrain renders by default,
so the page is never empty.

## Box integration

Served by boxweb's `handler` tier (the bytes live in this tree, no extra
port): `http://Memphis.local/web/terrain/`. The route is in
`boxweb/registry.toml` (`slug = "terrain"`, group `Lab`). Unpublish by
deleting that row — registry edits are live, no restart.

## Testing

Headless-Chrome harness with 8 checks (harness kept at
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

Expected: `8/8 passed`.

## Test hooks

`window.__terrain` exposes `setSource`, `loadImage`, `makeDemo`,
`resetView`, `setResolution`, `setHeight`, `heightAt`, `state` for
programmatic driving (used by the harness).
