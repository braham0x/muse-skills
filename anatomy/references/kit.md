# Kit API

The core is in `kit/iso-kit.ts`, with the same API in `kit/iso-kit.mjs`. World coordinates are `[x, y, z]`, with x and y on the floor and z up, in units of about 1 px. Screen coordinates are `[sx, sy]` in the SVG viewBox. Paths come back as SVG `d` strings, rounded to 0.1.

Sections 1–9 are the core, below. Sections 10–15 (round parts, pipes, the audit, WebGL, tools, turning groups) are summarized here and given in full in the detail files at the end.

## 1. Types
```ts
type Flat = [number, number];            // screen point
type Point3 = [number, number, number];  // world point
type Plane = [number, number];           // floor point (x, y)
interface Plan { x: number; y: number; w: number; d: number; r: number }   // rounded rectangle on the floor
interface Projection { origin: Flat; scale: number; azimuth?: number; elevation?: number }
interface SolidPaths { fill; outline; crease; top; shades: string[4]; bevel?; seamless? }
type Tone = "hi" | "mid" | "lo" | "faint";
type LineTone = Tone | "lit" | "red" | "green" | "blue";
```

## 2. Camera
| Function | What it does |
|---|---|
| `fitProjection(points: Point3[], width, height, { pad = 24, headroom = 0, azimuth = 45, elevation = 30 })` | A projection that centres and fits these points in the viewBox. Pass every extreme point, such as `boxCorners(plan, z0, z1)` and the tallest tip. |
| `iso(point, P)` | World to screen. |
| `depthOf(point, P)` | Larger means nearer the viewer. Sort ascending to paint back to front. |
| `towardViewer(P)` | The floor direction pointing at the viewer, `[cos a, sin a]`. Faces whose normal points this way are visible. |
| `screenRise(h, P)` | How many screen px a height of `h` covers. |
| `cameraOf(P)` | The raw sines and cosines. |

## 3. Solids
All solids are prisms: a floor outline extruded straight up.

| Function | What it does |
|---|---|
| `slabOf(plan, z, h, P, steps = 8, bevel = 0)` | A rounded box. `steps` is the points per corner (2–4 for small parts, 8–10 for large rounded ones). `bevel` (0.3–1.6) adds a highlight line inset on the top along the visible edges, running into the silhouette corners. |
| `cylinder(cx, cy, r, z, h, P, steps = 32, bevel = 0)` | A round post, puck, foot, knob or pad. Use 16–20 steps for small ones and 56–72 for big discs. |
| `extrude(ring: Plane[], z, h, P, { convex = true, bevel })` | Any floor outline. For concave outlines pass `convex: false` (the fill becomes faces rather than a hull). |
| `ringOf(plan, steps)` (alias `roundedPlan`) | A rounded-rectangle outline as points. |
| `circleRing(cx, cy, r, steps)` | A circle outline as points. |
| `insetPlan(plan, by)` | Shrinks a plan (use a negative `by` to grow it). Keeps the radius sensible. |
| `corners(plan, inset)` | Four floor points inset from the corners, for feet and screws. |
| `boxCorners(plan, z0, z1)` | The eight corners, for `fitProjection`. |
| `haloOf(plan, z, h, P)` | A fill path for a soft shadow: `<path class="iso-halo" d=…>`. |

What a `SolidPaths` contains: `fill` (paper-coloured, hides whatever is behind), `shades[0..3]` (visible sides, bucketed by how they face the light), `top` (the top face, lighter), `crease` (where top meets the visible sides), optional `bevel`, and `outline` (the silhouette). `solidSvg` and `<Solid>` paint them in that order.

## 4. Lines on faces
| Function | What it draws |
|---|---|
| `onTop(points: Plane[], z, P, closed?)` | A polyline on a horizontal face. |
| `lineOnTop(a, b, z, P)` | One segment on a horizontal face. |
| `planOutline(plan, z, P, steps)` | A rounded-rectangle outline on a face, used for grooves and inlays (`insetPlan`). |
| `ring(cx, cy, r, z, P, steps)` | A circle on a face, used for screw rings, bezels and seats. |
| `segment(a, b, P)` | Any 3D segment. |
| `rise(at, z0, z1, P)` | A vertical segment. |
| `pointsAt(points, P)` | Projects a list of points, for screw and rivet dots. |
| `dotGrid(x, y, cols, rows, gap, z, P)` | Projected perforations. |
| `topMatrix(at, z, P, along = "x")` | A transform that lays text flat on a top face, for `faceTextSvg`/`FaceText`. |
| `sideMatrix(at, z, P, "left" \| "right")` | The same, on a vertical face. |

## 5. Parts library
| Function | Returns |
|---|---|
| `knurl(cx, cy, r, z0, z1, count, P, inset = 0.4)` | Vertical lines on the visible half of a cylinder. |
| `sideArc(cx, cy, r, z, P, steps)` | The visible front half of a horizontal circle on a cylinder side: seams and bands. |
| `sideSeam(plan, z, P, steps = 8)` | The same for a box: the visible near half of the rounded plan at height `z`, wrapping its corners and ending exactly on the slab's vertical silhouette edges. Pass the slab's own `steps`, and draw it as the slab's `inner`. It is the way to draw a weld bead, a band, a lid seam or a trim line on a box: never a `segment` inset from the corners. |
| `ringSeam(ring, z, P)` | `sideSeam` for any floor outline (the ring you gave `extrude`). |
| `sideRing(center: Point3, r, "x" \| "y", P)` | A circle on a vertical face: bores, rod ends, lenses. |
| `coil(from, to, [cy, cz], r, turns, "x" \| "y", P)` | `{ back, front }` spring halves, so you can paint back → rod → front. |
| `topTicks(from, to, step, every, edge, z, [minor, major], P, axis)` | `{ minor, major }` ruler ticks on a top face, growing from the line `edge` in +y (or +x). |
| `sideTicks(from, to, step, every, face, top, [minor, major], P, axis)` | Ticks hanging down a vertical face. |
| `radialTicks(cx, cy, r, count, every, z, [minor, major], P, from = 0, span = 2π)` | Dial and turntable ticks. Angle 0 points to −y, increasing clockwise as seen from above. |

## 6. Moving things
| Function | What it does |
|---|---|
| `translateAlong(P, [dx, dy, dz])` | A `"translate(x y)"` string that moves a pre-built group by a world offset. Use it for carriages, drawers, plungers and lifts. |
| `holdStill(element, [dx, dy])` | Gives every `[data-hold]` element inside `element` the opposite translate, so a clip stays where it is while the group it sits in moves by `[dx, dy]` screen units. Call it with the same offset whenever you move an item that holds a `G.rodOut` clip. |
| `axisVector(P, [1, 0, 0])` | The screen vector of one world unit. Use it to turn pointer movement into world movement. |

Rotations about z can't be done with a screen transform: rebuild the rotating paths for each frame or step. That is cheap for a needle, a pointer or a small part.

## 7. SVG strings (framework-free)
| Function | Notes |
|---|---|
| `solidSvg(paths, { tone = "hi", crease = "faint", halo, lit, flat, className, inner })` | When `paths.seamless` is set (smooth lathe shading, `sphereOf`), the group gets `data-seamless` and `ISO_CSS` strokes each tone region in its own colour, 0.4 wide, so the many abutting tone sheets show no hairline seams. `inner` is extra line markup placed just before the outline (`iso-edge`), for seams, weld lines and band lines that must sit under the silhouette stroke; the React `Solid` takes it as a prop. |
| `lineSvg(d, { tone = "lo", dotted, dashed, flow, className, free })` | `flow` animates dashes; use it for things moving along a path. `free: true` (or `"start"`, `"end"`) writes `data-free`, telling `scripts/lines.mjs` that an end is meant to stop on a bare face: rule lines that stand for printed text, a needle's tail, a pointer's tip. Every other line end must land on something. |
| `dotsSvg(points, { size = 0.5, tone = "mid", pulse })` | A point may carry a third value, its opacity (`[x, y, 0.4]`), which is how `dotsOf(..., { fade })` fades a bolt circle out instead of stopping it. |
| `fadedSvg(list, style)` | Draws a set of lines that each carry an opacity, `[{ d, alpha }]` or `[d, alpha]`, as returned by `ribsOf(..., { fade })`. Lines are grouped by opacity in steps of 0.05, each group in one `<g opacity>`, and lines under 0.02 are dropped. Use it for any texture whose members fade one by one toward a limb: ribs, fins, knurls, rule lines. |
| `fadeLineSvg(points, { fade = [start, end], tone = "lo", className, stops = 6 })` | One line (screen points) that fades out over its first `start` and last `end` px instead of stopping (each ramp carries `data-free` on its faded end, so the line check passes it). Each ramp is stroked with a `userSpaceOnUse` linear gradient along its own chord (a smoothstep in `stops` steps, the colour taken from `var(--anatomy-<tone>)`, so both themes work), and the middle is a plain `lineSvg`, so there are no overlapping caps, beads or seams. Use it for a texture line that ends in the middle of a face: a groove that runs out, a weld line that stops short of a corner, a rule on a curved plate. Keep a ramp shorter than a quarter turn of the line, since a linear gradient follows the chord. Gradient ids are a hash of the path, so the same line drawn twice shares one. |
| `wireSvg(from, to, { via = [], tone = "lo", dotted, dashed, flow, ends: "both" \| "from" \| "to" \| "none", size = 1.2 })` | A connector with terminal dots. |
| `faceTextSvg(transform, text, { size = 3, tone = "mid", anchor = "start" })` | Text laid on a face; `transform` comes from `topMatrix` or `sideMatrix`. |
| `groupSvg(children, { class, transform, "data-part": … })` | Wraps children (a string or an array) in a `<g>` with those attributes. |
| `figureSvg({ width, height, label, body, standalone: false \| "dark" \| "light", className })` | The `<svg>`. `label` is the accessible description: say what the object is and what it shows. `className` is added to its class, which helps when you stack it under a canvas (`rt-back`, `rp-back`). |

## 8. Card and page
| Function | Notes |
|---|---|
| `plateHtml({ fig, title, hint, readout, keys: [{ mark, label }], caption, body })` | The card. `mark` is one of `raised`, `flat`, `lit`, `edge`, `dim`, `dotted`, `dashed`, `red`, `green`, `blue`. The readout element carries `data-readout`, so live code writes to it. |
| `pageHtml({ title, theme = "dark", body, script, width = 650 })` | A standalone document with `ISO_CSS` inlined. |
| `kitScript()` | From `scripts/inline-kit.mjs`. Prepend it to `script` so the page can call kit functions such as `lineOnTop` and `translateAlong` while animating. |
| `glScript()` | From `scripts/inline-kit.mjs`. The source of `kit/gl.mjs` (`GLSL_ISO`, `glCamera`, `glLayer`, `smooth`, `burst`, `settle`), to inline after `kitScript()` on a page with a shader: `script: kitScript() + glScript() + live`. It doesn't depend on the kit, so a page whose live code calls no kit function can inline it alone (the Raptor uses `glScript() + LIVE`). Everything is one module script, so live code must not redeclare `smooth`, `burst` or `settle`: a second `const smooth` is a SyntaxError that kills the page. |
| `turnScript()` | From `scripts/inline-kit.mjs`. The 3D runtime (`TURN`, `TURN_CSS`) with `export` stripped, for a page with live parts: `script: turnScript() + glScript() + live`. Its internals are prefixed `t3`/`T3_`, so it inlines beside the kit and the WebGL layer. |
| `ISO_CSS` | All the styles. `kit/iso.css` is the same text. |

## 9. React components
From `kit/react/draw.tsx`, which is server-safe:

- `<Solid paths tone crease halo lit flat className inner />` (`inner` is line markup placed under the outline, as for `solidSvg`)
- `<Line d tone dotted dashed flow free />`
- `<Wire from to via tone dotted dashed flow ends size />`
- `<Dots points size tone pulse />` (a point may carry opacity as `[x, y, alpha]`, as for `dotsSvg`)
- `<FaceText transform size tone anchor>text</FaceText>`
- `<IsoFigure width height label>` …svg children… `</IsoFigure>`
- `<Plate fig title hint readout keys caption>` …figure… `</Plate>`

From `kit/react/live.tsx`, which is `"use client"`:

- `useReadout()` returns `{ anchor, say }`. Put `anchor` on your root element; `say(text)` writes the card's readout.
- `useLoop(tick: (dt, calm) => keepGoing, running)` runs a frame loop while `running` and while `tick` returns true. It returns `kick()` to restart it.
- `follow(current, target, dt, seconds, calm)` is exponential easing.
- `spring(state, target, dt, stiffness, damping, calm)` is a sub-stepped spring. It returns true when settled.
- `useEased(target, seconds)` returns an eased number as React state. Fine for small figures.
- `useInView(ref)`, `useStillness()`, `asksForStillness()`.
- `Stage` is the wrapper `IsoFigure` uses. It adds `data-inview` for CSS animations.

## 10. Round parts on any axis (`kit/lathe.mjs`)
`import * as G from "../../kit/lathe.mjs"` turns a profile around any axis — bells, chambers, flanges, valve bodies, volutes, fittings, actuators at an angle — and returns the same `SolidPaths` as `slabOf`. A frame is `{ o, a, u, v }` (`frameAlong`, `frameOf`); a meridian is `[s, r]` points, with `[s, r, 1]` marking a smooth ring. `solidOf` is the usual turned part, `disc`/`ringBand` are flanges and collars, `sphereOf` is a ball, `saddleOf` seats a flange on a curved host, and a long curved body is cut into depth-sortable bands with `bandsOf` (never hand-built `bandOfProfile` chords) with one outline from `sidesOf`. Curved bodies larger than a fitting get an analytic profile with `smooth: { slope }`, not hand-typed knots. Lines on round surfaces: `arcOf` (draw seams as `inner`, under the outline), `ribsOf` and `dotsOf` with `fade`, `rodOut` for a rod sliding out of a gland. Pipe routes are laid out with `fillet` and the path helpers (`resample`, `cut`, `pointAlong`, `spiral`, `arcPoints`). Full signatures, smooth-shading modes and traps: `references/kit-lathe.md`.

## 11. Pipes, tubes and cables (`kit/tube.mjs`)
`tubePieces(points3, radius, P, { maxLength, spacing, closed, breaks, gaps, caps, stripes, rings })` splits a 3D route into depth-sortable chunks, each a 2D ribbon with paper body, shine and shade bands and edge lines; `tubeSvg(piece)` draws one. Draw each piece at its own depth (`G.dot3(piece.mid, G.viewOf(P))`). Anything that wraps a pipe splits it: pass the collar/clamp/valve spans as `gaps`, or no key can order pipe and collar. `rings` adds a braid, corrugation or wrap that follows the cross-section through every joint; `crossingsOf` finds where a route passes through a clamp, `runsOf` the drawn runs. The Raptor `pipe()`/`cable()` pattern is in `references/kit-tube.md`.

## 12. The audit (`kit/audit.mjs`)
`import * as A from "../../kit/audit.mjs"`. Make one recorder, let every helper record its shapes as it draws, settle the keys, and end the build with the audit hook:
```js
const R = A.recorder(P, { order: STAGGER, spring: SPRING });
R.put({ piece: "base", at: centre, bias: 0.1, svg, shapes: [R.solid(A.slab(plan, 0, 6, { name: "base.plate" }))] });
R.route("base.cable", route, 0.6, { piece: "base", gaps, limp: true });
A.settle(R, P);
R.items.sort((a, b) => a.key - b.key);
A.auditOrExit(R, P, { crowd: [] });
```
`node build.mjs --audit` prints the report and exits non-zero on any failing line; without the flag `auditOrExit` returns at once. It checks clearance (rest, apart, every explode frame), terminals, loose ends, folds, self-overlaps, crowding, stand-in shapes, supports, wobble, seats and depth order, from the recorded geometry — it never sees line markup, so run `scripts/lines.mjs` on the page for that. Shape constructors, `meta` fields, explode states and every check's thresholds: `references/kit-audit.md`.

## 13. The WebGL layer (`kit/gl.mjs`)
`GLSL_ISO` is the GLSL prelude `glLayer` prepends (camera uniforms, `rayOf`, `pixelOf`, `onFloor`/`onWallX`/`onWallY`, noise, `tonemap`) — don't redefine any of its functions in your fragment. `glCamera(P)` works in Node, so put it in the page `DATA`; `glLayer({ canvas, fragment, view, camera, uniforms, fixed, extensions, maxRatio, onError })` returns `{ gl, extensions, set, draw, clear }` or `null` without WebGL. JS envelopes: `smooth`, `burst`, `settle`. For 3D figures, `GLSL_TURN`/`glslPose` bring points into a moving group and mask with `coverOf`. Uniform value types and the full contract: `references/kit-gl-turn.md`; craft rules in `references/webgl.md`.

## 14. Tools
`scripts/capture.mjs` (one-shot screenshots, WebGL on), `scripts/drive.mjs` (scripted headless-Chrome sessions; `--no-webgl`, `--preload`, and the `turn`/`orbit` actions for 3D figures), `scripts/lines.mjs` (the line-end check; `--out` rings failures, exits 1 on any), `scripts/inline-kit.mjs` (`kitScript()`, `glScript()`, `turnScript()`), `scripts/turn-check.mjs` and `scripts/turn-bench.mjs` (3D fidelity/order/pops/lines/perf and CPU time). Details: `references/kit-gl-turn.md`; how to use them in `references/verify.md`.

## 15. Turning groups (`kit/turn.mjs`, `turn-build.mjs`, `turn-audit.mjs`)
The optional 3D mode; `references/3d.md` is the guide. `turning(P, { recorder, scale })` from `kit/turn-build.mjs` builds groups (turn, slide, hinge, free), live layers and parts (`T.prism`, `T.round`, `T.lathe`, `T.ball`, `T.tube`, …) with materials (`gold`, `chrome`, `steel`, `gunmetal`, `rubber`, `brass`, `copper`); `T.build(...)` returns the svg, data and css. The runtime is `TURN` (`TURN.mount`, `TURN.cover`, `TURN.poseUniforms`, `TURN_CSS`), and `kit/turn-audit.mjs` has `orbitOrExit` for the orbit audit. Full member tables: `references/kit-gl-turn.md`.

## Detail Files
- `references/kit-lathe.md` — section 10 in full: frames, meridians and smooth shading, `lathe`/`solidOf`/`bandsOf`/`saddleOf`/`sphereOf`, arcs, ribs, bolt circles, `rodOut`, 3D path helpers, the bands example and known traps. Open with `muse.read` when building any round part or laying out a pipe route.
- `references/kit-tube.md` — section 11 in full: `tubePieces` chunking, gaps, caps and rings, depth-sorting pieces, the wrap-splits-pipe rule and the Raptor `pipe()`/`cable()` pattern. Open with `muse.read` when routing a pipe or cable.
- `references/kit-audit.md` — section 12 in full: the recorder hook, shape constructors and `meta`, explode states, and every check (`overlapsOf`, `orderKeys`, `clearances`, `terminals`, `looseEnds`, `supports`, `crowding`, `coverage`, …) with its thresholds. Open with `muse.read` when wiring the audit into a build or reading a failure.
- `references/kit-gl-turn.md` — sections 13–15 in full: the WebGL layer and uniform types, the capture/drive/lines/turn scripts, and the turning-groups builder, runtime and orbit audit. Open with `muse.read` for a shader layer, a verification script, or a 3D figure.
