# webgl-test

Small 3D demos for the browser, made with WebGL and [Three.js](https://threejs.org/). They are old
experiments that still run, not a library.

**See them live: https://lukleh.github.io/webgl-test/**

![Cubes demo screenshot](screenshot-cubes.png)

- `cubes.html`: floating textured cubes
- `scout.html`: a small city built from a maze
- `face_shapes.html`: the live camera picture on 3D shapes
- `camera.html`: a camera test

To run them on your computer:

```bash
python3 -m http.server --bind 127.0.0.1
```

Then open http://localhost:8000/. Do not open the files from disk, because browsers block JavaScript
modules in local files. The Vite scripts in `package.json` do not work for the demos: Vite does not
find `three`, and the build contains only the listing page. `camera.html` and `face_shapes.html`
also use the camera, which browsers allow only over HTTPS or on localhost.

GitHub Pages serves the `gh-pages` branch directly, without a Vite build, so the demos must stay plain
HTML pages that load their libraries from a CDN.
