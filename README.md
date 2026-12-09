# Jasmine Point-Lines

A single-file WebGL animation of a jasmine vine, drawn entirely from thousands of tiny points and thin lines on a black background. No libraries, no build step.

![Jasmine Point-Lines preview](preview.png)

*

## What's in the scene

- Five white star-shaped jasmine flowers (pink-blushed tube, five pointed petals, yellow throat, anthers)
- Three pink ribbed buds
- Compound leaves with small pointed leaflets
- Branching vine with faint connecting lines between nearby surfaces
- A slow breathing wobble, a fine grain shimmer, and drifting petal fuzz

## Run it

Just open `index.html` in any modern browser (Chrome, Firefox, Edge, Safari). No server needed.

If your browser blocks anything when opening from disk, serve the folder instead:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Controls

| Input | Effect |
|---|---|
| Move the mouse / finger | Gently rotates the whole plant |
| `Space` | Pause / resume the motion |

## Tweaking it

All settings live in `index.html`:

| What | Where |
|---|---|
| Random layout | `_s` seed at the top of the script |
| Flower positions and sizes | `addJasmine(...)` calls in `buildScene()` |
| Buds | `addBud(...)` calls in `buildScene()` |
| Vine shape | the `BR` array in `buildScene()` |
| Colors | the `C` object |
| Density (more points = richer, slower) | the point counts in `addJasmine`, `addLeaflet`, `addStem` |
| Wobble and shimmer | the `flow(...)` function in the vertex shader |

## Project structure

```
.
├── index.html        # the whole animation
├── README.md
└── preview.png   # screenshot shown above
```
