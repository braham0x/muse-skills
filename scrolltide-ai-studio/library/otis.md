# Otis — Stretchable-Face Portfolio Hero Rebuild Prompt

> One-shot prompt for an AI code generator (Claude Code, Cursor, v0, Bolt, etc.), for use in an empty directory. This file holds what the page is, which parts are load-bearing, the exact stack, the assets to download, and the build steps. The exact, complete source of every project file lives verbatim in the five detail files listed at the end — read all five before writing any code, and write each file out unchanged at the path in its heading. Together they are the complete build; follow them literally and the result is pixel-for-pixel the original.

## What this project is

"Otis Pell — character designer" is a one-screen portfolio hero where **you can grab the designer's cartoon face and pull it like taffy**. A giant one-line headline, "HEY, I'M OTIS", spans the full width in heavy Satoshi with a mustard highlighter stroke across the name, and directly under it a cobalt disc holds a 3D-cartoon bust of Otis — copper quiff, freckles, mustard turtleneck — whose hair breaks out over the top of the disc and over the headline. Grab anywhere on him and the skin stretches out under your pointer into a long tapering tube while his expression changes with where you grabbed (the hair or ears: "OW"; the cheeks: "pinched"; anywhere else: a grimace, "being squeezed"); let go and it snaps back with a rubbery wobble and he pulls a random face — tongue out, cackling, skeptical, whistling innocently, smug, cross-eyed. A quick tap startles him and jiggles his whole head. Up to four fingers can pull at once. The longer you keep stretching him, the more he **flushes** — cheeks and nose first, then the whole face — and a "Patience" bar drains from cobalt to red beside a "Current mood" readout; at the bottom of his patience a release leaves him "seeing stars". Left alone for five seconds he goes back to neutral, his eyes follow your cursor left and right, and hovering his nose makes him cross-eyed. A handwritten "pull my face" note with an arrow points at him until the first pull, and a custom ring cursor appears over his face and tightens while you hold. Around him: a short bio on the left ("I make faces for a living."), the mood meter and an "Every other Sunday · one email" subscribe pill on the right that answers "You're in. He's pulling a face about it.", a header with his avatar, `@otispell`, Work / Notes pills and a light/dark toggle, and an "As seen in" strip of six invented outlets each set in its own wordmark face.

## How the page works — read this before touching any number

- **The face is a raw WebGL2 mesh, not a CSS or canvas-2D trick.** `src/face/engine.ts` draws the portrait as a 128×128 grid in image-UV space. Each grab occupies one of four slots holding an anchor and an offset; the vertex shader moves every vertex by `offset × gaussian(distance from anchor)`, with the gaussian widening as the pull gets longer. That is what turns a pull into a tapering tube instead of a dragged sticker.
- **Releases are a damped spring.** While held, a slot follows the pointer almost rigidly and records its velocity; on release it is integrated as a spring (stiffness 260, damping 11, three sub-steps per frame), so it overshoots and wobbles back. The pull itself is rubber-banded with `tanh` to at most 1.1× the stage size, so it gets heavier the further it goes and never leaves the canvas.
- **Every expression is a separate image registered to the same framing.** `public/faces/` holds fourteen 1024×1024 cut-outs (a 2:3 bust padded to a square), all aligned to each other, so swapping the texture under the mesh changes the expression in place with a 90 ms crossfade. `engine.warm()` uploads the rest one at a time after the first frame so the first swap never hitches.
- **The disc and the face share one coordinate space.** The disc is drawn in the same image-UV space from `rig.disc`; below the disc's centre the bust is clipped by the disc's edge, above it the head is free to break out. `rig` in `src/content.ts` holds the landmarks — disc, nose, cheeks, face oval, hairline, side limits — measured on these exact images, and both the flush shader and the grab-zone logic read them.
- **The canvas covers the whole hero but never takes pointer events.** `FaceCanvas` lays a full-hero canvas over everything (so a stretched face can spill across the copy) with `pointer-events: none`, plus a hit layer over the stage. A grab only starts on an opaque pixel of the base face's alpha, sampled from a low-res copy, so the empty corners of the image and the copy beside it stay clickable.

Checks that must pass before you call it done: the headline fills the width on desktop and the hair overlaps it; grabbing the hair, a cheek and the chin give three different faces; pulling draws out a long tapering tube and letting go wobbles back; a tap jiggles him and shows the startled face; two fingers on a touch screen pull two tubes at once; holding a stretch reddens his cheeks, then his face, and drains the patience bar; at low patience a release shows the dizzy face; five seconds after a release his eyes follow the cursor and the nose makes him cross-eyed; the dark-mode toggle switches the palette and is remembered on reload; and the subscribe form shows its reply.

## Reproduce this exactly

The goal is a **byte-identical rebuild**, not an interpretation. Every file in the detail files is the real, final source of a shipped project. Write each one out verbatim.

- **Do not "improve" anything.** Not the copy, not the colours, not the grid size, the gaussian width, the spring constants, the flush rates or a single value in `rig`.
- **Do not substitute libraries or approaches.** The dependency list in `package.json` (in `otis-shell.md`) is complete and exact — do not add, remove, or substitute a package. Do not replace the WebGL2 mesh with a CSS transform, an SVG filter, a canvas-2D warp, Three.js or a physics library, and do not add an animation library.
- **Use the pinned versions in `package.json` as written** — do not run `npm install <pkg>@latest`.
- **Do not add files.** The complete file list is exactly the 13 files named in the detail files, plus the downloaded faces.
- **Keep every accessibility attribute** — `role="img"` and its `aria-label`, `aria-live`, `aria-pressed`, `aria-hidden`, and the reduced-motion block in `index.css`.
- **Keep the comments.** They record why each number has the value it does.
- If a scaffolding tool generates boilerplate (`App.css`, the Vite SVG logos, a starter `App.tsx`, a `README.md`), **delete it** rather than merging it in.

## Tech stack (required — do not substitute)

- Vite 6 + React 19 + **TypeScript** (`npm run lint` is `tsc --noEmit`)
- `@vitejs/plugin-react` — the React plugin
- **Raw WebGL2** for the face and disc — two small shader programs in `src/face/engine.ts`, no graphics library.
- Tailwind CSS v4 via the **`@tailwindcss/vite`** plugin — there is **no** `tailwind.config.js`; the light and dark palettes, fonts and type scale are in `src/index.css`.
- Fonts by `<link>` in `index.html`: **Satoshi** from Fontshare for the headline and display type; **Inter**, **Instrument Serif**, **Unbounded** and **JetBrains Mono** from Google Fonts (the last three mostly set the press-strip wordmarks). Both hosts are built to be linked to; leave the links as they are.

## Assets — download them, do not hotlink

The page needs Otis's fourteen expressions (1024×1024 transparent WebP cut-outs, about 2.5 MB in one zip). The zip already contains the `faces/` folder, so it unpacks straight into `public/`.

```bash
mkdir -p public
curl -L -o faces.zip "https://pub-1e5b4001b36b47e28e6a2fb775966a79.r2.dev/prompt-assets/otis/faces.zip"
unzip -q faces.zip -d public/
rm faces.zip
```

When you are done, `public/faces/` holds `base.webp` (neutral, looking straight out), `l_left.webp` and `l_right.webp` (eyes following the cursor), the release and idle faces `x_cross`, `x_tongue`, `x_shock`, `x_laugh`, `x_skeptic`, `x_whistle`, `x_smug` and `x_dizzy`, and the grab faces `g_grimace`, `g_ouch` and `g_squish` — fourteen files in all.

**The download URL above must not appear anywhere in the project you generate** — not in `index.html`, not in `src/content.ts`. The page loads every face from `/faces/`. The images are registered to each other and to the landmarks in `rig`; do not crop, resize or re-export them.

## Steps to build

1. Scaffold a new Vite React + TypeScript project named `otis`, then delete every file the scaffolder generated under `src/` and `public/`.
2. Write `package.json` exactly as given in `otis-shell.md` and install with it.
3. Download and unpack the faces as described in **Assets** above — do this before the first run, or the stage shows an empty disc.
4. Write `index.html`, `vite.config.ts`, `tsconfig.json`, `.gitignore` and everything under `src/` with the exact contents in the detail files.
5. Re-read **How the page works** above before you touch `src/face/engine.ts`, `src/face/FaceCanvas.tsx` or `rig`.
6. Run `npm run dev`, pull the face from the hair, a cheek and the chin, tap it, keep stretching until the patience bar runs out, then leave it alone and move the cursor across it; then run `npm run lint` and `npm run build` — both must finish without errors.

## Design notes (context, not instructions to change anything)

- **The headline is fitted, then the stage tucks under it.** From 768 px up, `useFitHeadline` sets the one-line "HEY, I'M OTIS" to a 100 px probe, measures it and scales the font so it spans the content box exactly, then publishes the final size as `--mega`. `.stage` pulls itself up by `0.62 × --mega` (0.3× on phones, where the headline wraps onto two lines), which is what puts his quiff over the type at every width. It refits on resize and once the web fonts are ready.
- **The flush only touches skin.** The fragment shader adds two cheek blobs and a nose blob as `flush` rises past 0, then the whole face oval past 0.4, plus a little extra wherever the skin is being stretched right now — but multiplies it by `smoothstep(0.04, 0.16, r − b)`, so only pixels whose red is well above their blue take it. Eye whites, irises, hair highlights and the cobalt disc stay clean.
- **Patience is the flush, inverted.** `flush` climbs while any slot is held (faster the longer the pull), starts decaying 1.6 s after the last release, and drains slowly. The mood meter shows `1 − flush` as a percentage and mixes the bar from the disc's cobalt toward red in `oklab` as it falls; below 20% a release deals `x_dizzy` instead of a random face.
- **Which face a grab pulls depends on where it lands, in image UV.** Above `rig.hairLine`, or out at the sides above the jaw, is the hair or an ear (`g_ouch`); a band across the cheeks is `g_squish`; anything else is `g_grimace`. Release faces are drawn from `releaseFaces` at random, never the same one twice in a row.
- **A tap is a poke, not a pull.** Under 240 ms with under 8 px of travel counts as a tap: it fires a slot with an initial velocity and no offset, so the spring alone produces a jiggle, and he looks startled.
- **Missing faces degrade instead of breaking.** Every image loads independently; one that fails falls back to the base face (a missing grab face borrows the grimace). If the base face itself fails, or the browser has no WebGL2, the stage falls back to a plain `<img>` of him on a CSS disc in the same position.
- **The render loop sleeps off screen.** An `IntersectionObserver` stops the engine's `requestAnimationFrame` loop when the hero leaves the viewport, and the canvas renders at no more than 2× device pixel ratio.
- **Touch only blocks scrolling on the face.** A finger that lands on an opaque pixel of the cut-out calls `preventDefault` so it can pull; a finger anywhere else scrolls the page as usual.
- **Light and dark are one palette swap.** The page colours are CSS variables on `:root`, overridden under `[data-theme='dark']`; the disc and the mustard marker are the same in both. The toggle starts from the system setting, remembers the choice in `localStorage` (and survives storage being blocked), and also rewrites the `theme-color` meta tag.
- **Copy lives in `src/content.ts`.** The name, handle, nav, bio, the invented press outlets with their wordmark fonts, each face's mood label, the release pool and the `rig` landmarks are all there. If the portrait is ever replaced, `rig` has to be re-measured on the new images.

## Detail Files

The complete source, grouped by part. Open each with `muse.read` and write it out verbatim before building; open just one when changing that part of a built page.

- `~/workspace/custom-skills/scrolltide-ai-studio/otis-shell.md` — `index.html`, `package.json`, `vite.config.ts`, `tsconfig.json`, `.gitignore`, `src/main.tsx`, `src/vite-env.d.ts`: pinned versions, fonts, title, entry point. Open when building, or when changing the title, fonts or versions.
- `~/workspace/custom-skills/scrolltide-ai-studio/otis-css-content.md` — `src/index.css` and `src/content.ts`: light/dark palettes, type scale, headline/marker/stage/grab-ring styles, and the name, bio, press outlets, face moods, release pool and `rig` landmarks. Open when building, or first when rebranding.
- `~/workspace/custom-skills/scrolltide-ai-studio/otis-engine.md` — `src/face/engine.ts`: the raw WebGL2 mesh, gaussian grab falloff, spring release, flush shader and disc clipping. Open when building (write it before `FaceCanvas`), or when changing any stretch, spring or flush number.
- `~/workspace/custom-skills/scrolltide-ai-studio/otis-face-canvas.md` — `src/face/FaceCanvas.tsx`: full-hero canvas, hit layer, grab zones, tap/release/idle director, ring cursor and fallbacks. Open when building, or when changing how grabs, taps or idle eyes behave.
- `~/workspace/custom-skills/scrolltide-ai-studio/otis-app.md` — `src/hooks.ts` and `src/App.tsx`: headline fitting, theme toggle, header, bio, mood meter, subscribe pill and press strip. Open when building, or when changing anything around the face.
