# webgl-test

Small WebGL demos from older experiments: https://lukleh.github.io/webgl-test/

![Cubes demo screenshot](screenshot-cubes.png)

- `cubes.html`: floating textured cubes
- `scout.html`: a small city scene
- `face_shapes.html`: the live camera picture on 3D shapes
- `camera.html`: a camera test

To run them on your computer:

```bash
npm install
npm run dev
```

Open the demos through the dev server and not from disk, because browsers block JavaScript modules in
local files. `camera.html` and `face_shapes.html` also use the camera, which browsers allow only over
HTTPS or on localhost.

GitHub Pages serves the `gh-pages` branch directly, without a Vite build, so the demos must stay plain
HTML pages that load their libraries from a CDN.
