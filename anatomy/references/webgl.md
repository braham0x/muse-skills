# WebGL inside the drawing

A shader effect (fire, water, light, glow) inside an isometric figure, as part of the same object through the same camera. Examples: `examples/raptor-engine/`, `examples/ripple-tank/` — read their `live.js` beside this page.

The user loved the first shader figure but noticed colour changed instantly between phases, as if cut. The bar: **nothing pops, nothing is cut, everything sits in the drawing's perspective.** This page is the rules; bug cases, worked stacks, recipes and verify numbers are in the detail files at the end.

## 1. When a shader earns its place

Use one for things lines can't draw — emitted light, fire, water, caustics, soft lamp shadows, smoke: continuous fields that are the subject or what it does. Not for solids (SVG's job; never draw a part SVG could draw), decoration (shimmer, gradients, bloom — if deleting it leaves the explanation intact, delete it), or what SVG shows well (LED = `lit` dot).

The SVG must read alone without WebGL (Raptor engine + rim + CSS deck glow; ripple SVG crests/nodal lines `patternOf` clipped to the tank shadow, hidden by `.rt-stage[data-gl] .rt-fallback{display:none}` under WebGL). Every shader body needs a fallback (8.5).

## 2. The layer stack

A shader can't be depth-tested against SVG, so order layers: three in one `position: relative` stage, same viewBox — back SVG (what the effect covers; `k.figureSvg`, `role="img"` + label), canvas (the effect, absolute, `inset:0`, `pointer-events:none`), front SVG (what covers the effect, `aria-hidden`).

Per part ask: **is it ever covered by the effect, or does it cover the effect?** Covered → back; covers → front. Both → one of:
- **Split the art** into pieces, each to its layer and slot (ripple motor cable: three `tubePieces` groups, three slots).
- **Model it in the shader** as an occluder if it's a simple shape staying in back SVG (Raptor columns are opaque boxes `columnNear`, air integrals start at `max(tGround, tColumn)`; deluge ring is a torus in `groundHit`, splash lights its inner side only).
- **Split the effect:** a second canvas above the front SVG; an analytic proxy of the occluder sends each sample to back (weight `1 − f`) or front (`f`), drawn exactly once, no seam. Make the proxy generous — outside the real silhouette both layers look the same. (Raptor: `engineR(z)`, `inFront(p, V)`, `side(front, veil)`.)

Two canvases also serve two effects at two heights with a middle SVG (ripple paper light, water surface). Full stacks: `references/webgl-examples.md`.

```css
/* adapted from ripple.css */
.fx-stage { position: relative; touch-action: pan-y; }
.fx-stage > svg, .fx-stage > canvas { display: block; width: 100%; height: auto; }
.fx-stage > .fx-layer { position: absolute; inset: 0; height: 100% !important; pointer-events: none; }
.iso:not([data-theme="light"]) .fx-gl { mix-blend-mode: screen; }
```
Screen only brightens: a darkening canvas (ripple water) stays normal premultiplied even in dark; light is all normal (§8). Hover front SVG: `pointer-events:none`, items `visiblePainted`.

## 3. The camera contract

`kit/gl.mjs` prepends `GLSL_ISO` to your fragment; don't redefine any of it.

| Name | What it is |
|---|---|
| `uCanvas` / `uView` | Canvas device pixels / viewBox `[W, H]` |
| `uOrigin`, `uK` | Projection origin; screen units per world unit (= `scaleOf(P)`) |
| `uCam` | `(sinA, cosA, sinE, cosE)` azimuth/elevation |
| `uTime` | Time passed to `draw` |
| `viewOf(gl_FragCoord.xy)` | Device pixel → viewBox point (flips y) |
| `project(p)` | World → viewBox, identical to `iso()` |
| `towardViewer()` | Unit 3D view direction `(cosA·cosE, sinA·cosE, sinE)`; `p + t·towardViewer()` stays on one pixel. Not JS `towardViewer(P)` (2D) |
| `rayOf(vb)` | Point under `vb` on the camera-facing vertical plane through origin; `+ t·towardViewer()` is the pixel's ray |
| `pixelOf()` | World units per canvas pixel across screen, `(uView.x/uCanvas.x)/uK` |
| `lightDir()` | Kit light = `lightOf(P)`; shader shading agrees with SVG tones |
| `onFloor(vb,z)`, `onWallX(vb,x)`, `onWallY(vb,y)` | World point on that plane under the pixel; round-trips exactly: `project(onFloor(vb,z)) == vb` |
| `hash12/13`, `noise2/3`, `fbm2/3` | Hashes, value noise, 4-octave fbm |
| `window(x,a,b,soft)` | 1 inside `[a+soft, b−soft]`, 0 outside `[a−soft, b+soft]`, 0.5 at bounds |
| `tonemap(c,exposure)` | `1 − exp(−c·exposure)`; use instead of `clamp` |

**World space, always.** Screen-space effects float, pierce the deck, ignore camera changes. Screen sizes = world × `uK`.

Antialias in world units: `pixelOf()` across screen, /`uCam.z` floor depth, /`uCam.w` up a wall; soften edges ~`0.7*px`. Under refraction enable `GL_OES_standard_derivatives`, widen penumbra by `length(fwidth(q.xy))/length(fwidth(rest))` (=1 at rest), `#ifdef` fallback.

## 4. Ray-marching in the iso camera

Orthographic, uniform scale. Every pixel is a ray `p0 + t·V` (`p0 = onFloor(vb,h)` or `rayOf(vb)`; larger `t` nearer); screen distance / `uK` is the exact perpendicular ray-to-point distance (spherical flash/shock/glow from it is world-correct; `tc = dot(C−p0, V)`); a Gaussian at `tc`/`sigma` behind an occluder at `tLow` is visible by `1/(1+exp(2.41·(tLow−tc)/sigma))` (Raptor `beyond`).

Marching: (1) first opaque hit — floor plus SVG heightfields (Raptor: 28 steps, 7 bisections on `ground(r)` from the lathe numbers; air is `t > tLow`); (2) bound with a simple shape (Raptor radius-132 cylinder), every term windowed to zero before it; (3) dither, `t = ta + (i + hash12(gl_FragCoord.xy))·dt`; (4) normalise by chord — vertical Gaussian `σ` integrates to `σ√π/cosE`, weight `dt·cosE/(σ·1.772)`; (5) a uniform cylinder's sqrt profile loses its edge: dark adds a limb shell (`0.9·Re`), light weights toward the axis (8.4). Analytic instead: thin disc = ellipse (Mach disks `u² + ((s0−sc)/tanE)² < rm²`); thin shell limb-brightened ∝ `rs·w/sqrt(rs²−d²+2·rs·w)`, squared or it's a milky bubble.

## 5. Registering shader content to the SVG

- **Same numbers:** SVG plans/heights via `DATA` → `fixed` uniforms (ripple: `inside`, `outside`, `paper`, `base`, `round`, `z`, shadow plans); same rounded rects via `sdRect`.
- **Same plane:** `onFloor` paper/water, `onWallX/Y` near glass. Never screen offsets.
- **Opening masked twice:** content behind a sight glass/window/recess masked in its own plane × the opening in the face plane (one mask spilled ~0.4 px, left bare body inside). Recess inner walls in front SVG, shaded by facing (`craft.md` §10).
- **Only the deviation moves:** refraction = bent-minus-flat sight line (aligns at rest), faded near legs (`legClear`).
- **Heightfields match the lathe** (`G.solidOf` numbers); hard edges only at real silhouettes. Check at 4×.

## 6. API and a minimal page

```js
import { GLSL_ISO, glCamera, glLayer, smooth, burst, settle } from "../../kit/gl.mjs";
import { kitScript, glScript } from "../../scripts/inline-kit.mjs";
```
- `glCamera(P)` → `{origin, k, cam}`, Node and browser; put it in page `DATA`.
- `glLayer({canvas, fragment, view, camera, uniforms=[], fixed={}, extensions=[], maxRatio=1.5, onError})`: compiles `GLSL_ISO + fragment`, premultiplied WebGL1; `fixed` set once, `extensions` enabled if present and prepended. Returns `{gl, extensions, set, draw, clear}` or `null` (no WebGL/compile fail; `onError` gets the log).
- `set` no draw; `draw(values,time)` resizes to CSS box × `min(maxRatio, dpr)`, sets camera/`uTime`, full-screen triangle; `clear()` only if drawn. `smooth`/`burst`/`settle` are the envelopes (§7, `motion.md`; `settle` returns moving). `glScript()` inlines `kit/gl.mjs` after `kitScript()` — don't redeclare its names.
- Uniform values: number, array 2–4, longer array/`Float32Array` → `uniform1fv` `float name[N]`, `Float32Array` for vector arrays. No ints/matrices/samplers via these calls; more data via texture on `layer.gl` (unit 0; ripple 32×2 RGBA8 history `PACK`/`put`/`unpack`, one per context). Unknown/optimised-away names skipped.
- Fragment writes **premultiplied** `gl_FragColor`; canvas exactly the SVGs' box/aspect.

Minimal page: `references/webgl-examples.md`. Loop stops settled if nothing animates with `uTime`; animated fields run only while above threshold and visible.

## 7. Craft rules

Cases: `references/webgl-craft-cases.md`.

**Nothing pops.** Every uniform rides a smooth envelope with attack and decay; never 1 in one frame.
- One-shots: `burst(age,rise,fall)`, 50–90 ms attack, zero slope at onset. Whole-card veil = `flash × 0.32`, not 0.9.
- Phase changes crossfade by the physical quantity (functions of chamber pressure springing to targets), never a flag.
- Colour: own slow `settle` (`uHue`); brightness: separate `uGlow` falling monotonically as hue rises; springs critically damped (20, 2√20).
- Fade-out brightness only falls: freeze glow at shutdown, scale only by falling quantities (`mix` back toward orange flares).
- Recheck neighbours after changing a spring; one-shot flags belong to the event (per-burn `popped`), not a quiet-period clock.
- Changes travel through the medium, phase continuous: frequency changes spread at group speed (ripple history texture, read at age `r/groupSpeed`; `θ = kE·r − uPhase + Ψ(age)`); don't damp amplitude during changes (blanked the pattern) — small motion-blur `gMove`.
- First light fades in, in light only brightens (lamp 0.9 s; paper from frame one at unlit grey → lit ink; emitter ink only grows, never pale/dip, 8.2).

**No hard spatial cut-offs.** Every term reaches zero before any `if`, bound, plane or canvas edge; `if` only where provably ~0. Last 10 canvas rows/columns read exactly 0. Cell noise: `offset+wobble+radius+tail` under half a cell or test 3×3 cells. No `atan` radial noise (seam) — `noise3(vec3(dir, r·k−t))`. CSS gradients: `circle closest-side` so they end inside the element.

**World space, in the camera.** Shock is a sphere (two ray roots, below-ground soft-hidden, limb-weighted, proxy-routed), not a 2D circle over the deck and columns. Splash occluded by the deluge torus lit `max(dot(n,toPlume),0.)`; haze occluded by column boxes.

**Blending.** Dark emit-only: `screen`, alpha = largest channel; darkening canvas: normal; light: all normal, ink solved from paper colour (§8). Glow outlines: own overlay SVG (`.rp-glow`), screen in dark, exactly on the lip (normal-blend rim = brown collar/double arc); in light the rim is in the ink. Front-of-bell steam: split canvases.

**Tonemap and dither.** `tonemap()`, never `clamp`. Dither ±1 LSB animated triangular noise after tonemap, gated so empty pixels stay 0 (light: rgb and alpha, 8.1), or soft terms staircase at 18–34 px/level. Band-limit detail: fade waves below 2.5–5 device px wavelength (`fine`) or they moiré.

**Render only while it matters.** Ratio cap 1.5; draw only while active, clear and stop below 1e-3, stop offscreen (`IntersectionObserver`), redraw on `resize`, clear empty canvases. A never-resting effect keeps the shader running, not the figure: split the loop, SVG work only on change. Gate costly terms on uniforms — free when off.

**Reduced motion:** jump to a representative steady state, freeze `uTime`, zero event envelopes, redraw only when uniforms JSON changes; still respond to input. **Fallback:** guard every `glLayer` call (`null` without WebGL), mark stage `data-gl` for CSS swap, test stubbed (section 9).

## 8. Light theme

Light ships: design for paper, not converted dark glows (seven conversions, three review rounds each). Detail: `references/webgl-light-detail.md`, recipes/fault table `references/webgl-light-recipes.md`. Anti-pattern: Raptor plume, hue × dark red, alpha = brightness, hottest = darkest — "red ink smoke". Ripple grey ink (`uPale`; water writes only change from flat) models non-glow light.

### 8.1 Ink on paper
Normal-blended, premultiplied, never `screen` (white over white). Nothing brighter than paper, so light reads through **saturation and local contrast**: a glow is a saturated body, pale near-white core, coloured rim; surfaces it falls on take a capped tint; the volume holding it is darker for a physical reason (soot, refractory, deep water, shadow), never a black box.

Design the colour the paper should show, then solve for ink by inverting compositing over white (`rgb + (1−a)`):
```glsl
vec4 inkFor(vec3 seen,float cover){
  vec3 absorbed=1.-seen;
  float a=max(max(absorbed.r,max(absorbed.g,absorbed.b)),cover);
  return vec4(vec3(a)-absorbed,a);
}
```
`cover` floors hot-end alpha (reactor .52, afterburner .94) or lines show through the pale core — a hole. (`vec4(colour·a,a)` also works; `inkFor` guarantees the seen colour.) **One ink per kind of light**, separate accumulators, `over(top,under)=top+under*(1-top.a)`: emission (alpha ≤.96–.97), surface tint (cap .5–.8), haze (`1−exp(−density·k)`), sparks on top; inking summed energy loses hues and core. Finish: clamp `rgb ≤ a`, dither rgb+alpha gated, edges 0, tonemap before ramp.

### 8.2 Ink grows with light
The most-found faults: ink rising while light falls.
- **Fade the finished ink once** (premultiplied × `u` = exact monotonic crossfade). Per-term fades bring the pale core before its body: pale, then dark. Build inks unfaded (`litOf()` = 1 in light), fade the result.
- **Fade glows by energy and alpha together** — alpha-only goes milky grey, energy-only runs back down the ramp.
- **Hue at steady brightness:** divide burn by local lit strength before hue, blend hues by energy share, alpha from energy (`cap·(1−exp(−1.6·e/cap))`), warm toward `EMBER` at low cover with alpha scaled to hold ink. (Tonemap reddening at fixed alpha made a cavity 55% heavier as flame died.)
- Hand-offs are plain premultiplied mixes, each copy gated from the other's terms; freeze first-light growth while the effect falls; fallback handover exact (8.5).

### 8.3 A ground for the light
A glow on white alone is a stain. Cavities take a darker SVG token set (`inherit` in dark; four shades keep form). Ground tints live via `color-mix` on a loop variable (warms without WebGL); shader ground = SVG ground, read by probe + `getComputedStyle` as `fixed` — don't retype. Tint needs a long tail (.17 wash read lit, .1 grey). **No bloom in empty air** (paper smudge). Light only where the source can see, true occluders (reactor `RIMZ`, plasma `bayLight`).

### 8.4 Recipes by phenomenon
Hot bodies: dull red → orange → yellow → near-white, that order only (red-to-white is salmon). One stop table in the model → GLSL + fallback; stops/colours in `references/webgl-light-recipes.md`. In short: **molten/forged** by brightness temperature, alpha opens at visible glow, rim ~140–150 K cooler, cream core hottest centre only, oxide skin grows cooling; **glass** luminance-gated alpha, cherry→red→orange, pale core at emission peak; **sparks** saturated head/cooler tail, pale core youngest third, ≥1.25 px, vanish over hotter emitters, depth-fade behind jets; **flame** axis-weighted, mantle cut, pale core at nozzle, dry jet faint blue, shock diamonds faint cream; **smoke** light grey, never glow ink over cloud — warm to pale amber near heat; **plasma** magenta-violet/pale core; **Cherenkov** cyan-blue, floored hot end, log pulse; **arc** violet/pale core/warm tint.

### 8.5 The SVG and the fallback in light
Theme read once at build; live code reads nearest `[data-theme]`, passes `uLight` fixed, gates light changes on it (dark unchanged). No colour literals — tokens + dark overrides, shader via probe. Nested trap: `:not([data-theme="dark"])` matches through a light page and blackened a dark fallback — dark rule last, or key on plate. Fallback: multiply saturated tints, normal-blend pale cores, ramp colours, saturated hues. Shape changes crossfade precomputed shapes (weights sum 1). Nothing gapped under translucent ink — fill faces. Handover exact: fallback opacity `(1−u)/(1−u·α)`, not `1−u`. Every shader body has a fallback from the same history.

### 8.6 Where the ink meets a line
Stop ink at the stroke's inner edge (0.3 vb for 0.6 px), full under the stroke; pad tints the same — no paint-over, no pale band. Measure stroke width. Unstroked creases: draw in ink (×0.72, ≥0.8 px), don't clear (white seams). Supersample disagreeing rays (reactor 4 sub-pixel, 16 samples). Out-of-frame bodies may screen-fade from the edge, edge still 0.

### 8.7 What the reviewers saw
Symptom → cause → fix table: `references/webgl-light-recipes.md`.

## 8b. Shaders on a turning group
3D figures (`references/3d.md`): parts move as rigid groups; the shader follows.
- **Anchor to a part:** `controller.anchor(group, restPoint, restDir)` → `{world, screen, direction}` per frame as uniforms (LED on fingertip, flame on line end, sparks at knuckle).
- **Anchor to a surface:** `glslPose("Dial")` / `GLSL_TURN` + `TURN.poseUniforms(...)`; `toDial(onFloor(vb,z))` is rest-world — oil, revealed texture, scorch turn with it.
- **World stays world:** smoke, departed sparks, bench oil emit at the anchor's world position and integrate in world, never group-transformed.
- **Occlusion:** front canvas masked by parts painted after the effect's part — `TURN.cover` → `uCoverEdge/uCoverCount`, `ink *= 1. - coverOf(vb, .7*px)`; exact convex silhouettes +0.3 vb (six polygons × ten edges). Read `MAX_FRAGMENT_UNIFORM_VECTORS`, keep SVG fallback below 128. A back canvas between live layers needs no masks.
- **Fallback billboard** markup is viewBox px, not world: scale by `G.scaleOf(P)` (lens r=1.1 → `r="${(1.1*G.scaleOf(P)).toFixed(2)}"`) or it draws a pin-dot a third of the lens. Check `--no-webgl`, 4×.

## 9. Verify
`drive.mjs` motion, `capture.mjs` stills; usage `verify.md`, procedure/numbers `webgl-verify-performance.md`.
- Contact sheet per transition, clock slowed (`["slow",0.05]`; `--preload` `__driveSpeed=0.04` for first-frame fades), `["until",…]` not guessed waits; idle tours held off (wall-clock timers).
- Numbers: uniforms + `readPixels` in the draw's own rAF task (separate-task zeros are an artefact); hue/luminance monotonic per phase bar bursts.
- Canvas last 10 rows/columns = 0 in every phase.
- Light: log ink `1 − lum(rgb + 1 − a)` per region across first light/phases/fade-out — follows the physical quantity, no hump/dip; probe centre/rim along the ramp and volume cross-sections (peak on axis); dark path matches baseline; dark plate on light page ± WebGL.
- 2×/4× crops wherever effect meets SVG (light: 8–16× at ink/stroke), openings stopping at the rim all round; compare front-hidden vs canvas-hidden.
- `--no-webgl`: `data-gl` absent, SVG reads in both themes, same inks/ground/bodies, first-light handover doesn't dip. `--reduced`: one representative still. Console clean (`onError` logs compile errors).

## 10. Performance
Cost ≈ pixels × samples: bound marches, start at ground hit, gate terms, clear empty canvases (two = two passes), no unneeded `uTime`. Cap 1.5; too slow → samples, then `maxRatio`. Measure on a real GPU before shipping heavier than the Raptor (SwiftShader runs it; real frame unmeasured; ripple ~1 ms/draw laptop, phone unmeasured); log `RENDERER` (headless may be SwiftShader). Idle: loop stopped.

## Detail Files
- `references/webgl-examples.md` — full layer stacks; minimal page. Open for multi-canvas layout or a new shader page.
- `references/webgl-craft-cases.md` — §7 in full with bugs/numbers. Open when something pops or seams, or before changing a spring/envelope.
- `references/webgl-light-detail.md` — §8 ink/grounds/fallback/strokes in full. Open building/converting a light shader.
- `references/webgl-light-recipes.md` — §8.4 recipes, §8.7 fault table. Open choosing colours or diagnosing a look.
- `references/webgl-verify-performance.md` — §§9–10 in full with measured numbers. Open verifying or sizing samples/ratio.
