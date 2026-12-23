# Lab

[lab.pbio.xyz](https://lab.pbio.xyz/) is a set of small canvas experiments by Paul Balaji.

- [Flow field](https://lab.pbio.xyz/#flow) moves particles through a changing vector field.
- [Moiré](https://lab.pbio.xyz/#moire) overlaps rippled rings.
- [Harmonograph](https://lab.pbio.xyz/#harmonograph) combines four damped oscillators.

Drag or use the arrow keys on the canvas. A settings link saves the experiment, seed, centre, palette and slider values. Save PNG captures the current frame. All experiments start paused. Settings links preserve the animation phase and rebuild the drawing locally. A flow field regenerates its trails from the saved seed and phase. Use Save PNG to keep the exact pixels.

Serve `site/public` locally with `python3 -m http.server 8080 --bind 127.0.0.1 --directory site/public`. No build is required. From `site/`, run `npx cf@1.1.0 deploy public` to publish. Manrope and Space Mono are bundled with their SIL Open Font License notices.
