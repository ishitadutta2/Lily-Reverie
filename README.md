# Lily Reverie

A procedurally generated bouquet of lilies, rendered in real time as a living point cloud with WebGL. No libraries, no build step, no assets: every petal, stamen, leaf and stem is generated from code.

**[View the live demo](https://ishitadutta2.github.io/lily-reverie/)**

![Lily Reverie preview](docs/preview.png)

## Features

- **Fully procedural**: petals, stamens, leaves, stems, a bud and a wilting bloom are all sampled from mathematical surfaces.
- **GPU-animated**: breathing motion, surface ripples and grain shimmer are computed in the vertex shader.
- **Fine detail**: hairs along petal edges and faint connecting threads between the flowers are drawn as line primitives.
- **Interactive**: the bouquet follows your pointer.
- **Deterministic**: the random generator is seeded, so the composition is identical on every load.
- **Zero dependencies**: plain HTML, CSS and JavaScript.

## Getting started

### View online

The live version is hosted on GitHub Pages: <https://ishitadutta2.github.io/lily-reverie/>

### Open directly

Download or clone the repository and open `index.html` in any modern browser.

### Run a local server (optional)

```bash
npm start
```

Then visit <http://localhost:3000>. Any static file server works equally well, for example `python3 -m http.server`.

## Controls

| Input             | Action                  |
| ----------------- | ----------------------- |
| Move the pointer  | Orbit around the bouquet |
| `Space`           | Pause / resume animation |

## Project structure

```
lily-reverie/
├── index.html        # Page shell
├── src/
│   ├── lily.js       # Scene generation, shaders and render loop
│   └── styles.css    # Fullscreen canvas styling
├── docs/
│   └── preview.png   # README screenshot
├── package.json
├── .editorconfig
├── .gitattributes
└── .gitignore
```

## How it works

1. **Scene generation** (`buildScene`): each flower is built from six petals (two whorls of three) shaped by a curved spine, a width profile and a ruffle function. Colour is shaded per point from petal position, a fixed light direction, speckle spots and a nectar gradient.
2. **Buffers**: points, hairs and connecting threads are packed into three static vertex buffers.
3. **Rendering**: points are drawn first with depth testing, then connecting threads and hairs are blended on top without writing depth.
4. **Animation**: the vertex shader displaces each point with layered sine-based flow fields and animates hair tips for a soft, breathing motion.

## Tweaking the scene

Everything lives in `src/lily.js`:

| What                          | Where                                           |
| ----------------------------- | ----------------------------------------------- |
| Random seed (new composition) | `_s` near the top of the file                   |
| Flower positions and sizes    | `F`, `wilt`, `bud` inside `buildScene()`        |
| Colour palette                | the `C` object                                  |
| Point density                 | `n` in `addLily()` and counts in `addPetal()`   |
| Motion strength               | the `flow(...)` multipliers in the vertex shader |

Higher point counts look richer but cost more GPU time.

## Browser support

Any browser with WebGL 1 support: current versions of Chrome, Firefox, Safari and Edge. If WebGL is unavailable, the page shows a short message instead of a blank screen.

## Deploying to GitHub Pages

1. Push the repository to `https://github.com/ishitadutta2/lily-reverie`.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute the site is live at <https://ishitadutta2.github.io/lily-reverie/>.

## Author

Made by [@ishitadutta2](https://github.com/ishitadutta2).
