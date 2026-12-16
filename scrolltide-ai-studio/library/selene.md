# SELENE — Lunar Expedition Earthrise Site Rebuild Prompt

> One-shot prompt for an AI code generator (Claude Code, Cursor, v0, Bolt, etc.), for use in an empty directory. This file holds what the page is, which parts are load-bearing, the exact stack, the assets to download, and the build steps. The exact, complete source of every project file lives verbatim in the seven detail files listed at the end — read all seven before writing any code, and write each file out unchanged at the path in its heading. Together they are the complete build; follow them literally and the result is pixel-for-pixel the original.

## What this project is

"SELENE — Watch the Earth rise" is a one-page site for a fictional lunar expedition company. It opens behind a veil of cosmic dust — *Scroll to clear the dust* — and the scroll clears it onto the grey cratered surface of the Moon, where **the Earth climbs out from behind the horizon** under a widely tracked `EARTHRISE` title and a lone astronaut stands silhouetted on a rock in the foreground. A mission clock and the Earth's elevation tick in the corners. Below, in page order: a **mission log** as a reel of stills (Launch, Lunar orbit, Base Tranquillity, First steps) that slides sideways with the scroll, the frame nearest the focus line in focus and the rest dimmed; the flight **Earth → Moon drawn as you scroll** — the four legs of the trajectory ink themselves one after another with a capsule riding the leg being drawn, and the distance flown ticks up to 384,400 km during the coast; three mission classes (Orbiter 6 days, Lander 10, Resident 28), each card carrying its length as a set of orbit rings; and a waitlist with a ticking launch-window countdown beside the manifest form. Type is Michroma for display, Manrope for text and IBM Plex Mono for the readouts.

## How the page works — read this before touching any number

Three things are load-bearing:

- **One rAF loop runs the page.** `src/lib/scroll.ts` advances Lenis and then lets every scroll-driven component read its own position and write styles directly. Scroll-driven styles never go through React state (the trajectory's leg label is the one exception, changing only when the leg does), so scrolling does not re-render the page. Do not move any of it into `useState`, and do not add a second scroll library or animation library.
- **The hero is six layers cut from one render**, stacked and pinned for 440svh, each moved at its own rate by the scroll: sky, Earth, moonscape, crater rim (`frame`), astronaut, ground, with the title between the plains and the crater. There is no film and no WebGL: depth comes entirely from the layers sliding past each other, with `d` and `m` cuts of every layer for landscape and portrait screens. The dust veil clears over progress 0–0.18 while the Earth rises over 0.04–0.50.
- **The trajectory is drawn, not animated on a timer.** `Trajectory.tsx` pins for `SECTION_VH` 380 and spends `WINDOW` (0.06–0.92) of it inking the four legs in order; the capsule and the distance counter are functions of the same progress. The mission-log reel likewise pins for 340svh and slides sideways, focusing on a line right of centre.

Checks that must pass before you call it done: no sideways scroll at 390, 768, 1280 or 1920; the dust veil is gone by progress 0.18 and the Earth fully risen by 0.50; and the reel's focus-line frame is always the one in focus.

## Reproduce this exactly

The goal is a **byte-identical rebuild**, not an interpretation. Every file in the detail files is the real, final source of a shipped project. Write each one out verbatim.

- **Do not "improve" anything.** Not the copy, not the colour values, not the timing constants, not the breakpoints.
- **Do not substitute libraries or approaches.** The dependency list in `package.json` (in `selene-shell.md`) is complete and exact.
- **Use the pinned versions in `package.json` as written** — do not run `npm install <pkg>@latest`.
- **Do not add files.** The complete file list is exactly the 21 files named in the detail files, plus the downloaded assets.
- **Keep every accessibility attribute** — `aria-label`, `aria-hidden`, `alt` text, and every reduced-motion branch.
- **Keep the comments.** They record why each number has the value it does.
- If a scaffolding tool generates boilerplate (`App.css`, the Vite SVG logos, a starter `App.tsx`, a `README.md`), **delete it** rather than merging it in.

## Tech stack (required — do not substitute)

- Vite 6 + React 19 + **TypeScript** (`npm run lint` is `tsc --noEmit`)
- `@vitejs/plugin-react` — the React plugin
- Tailwind CSS v4 via the **`@tailwindcss/vite`** plugin — there is **no** `tailwind.config.js`; colours, fonts and type scale are an `@theme` block in `src/index.css`.
- **Lenis** for smooth scrolling, advanced from the page's single rAF loop. There is **no** GSAP, no Motion and no animation library: every scroll beat is plain arithmetic on scroll progress.
- Fonts by `<link>` in `index.html`: **Michroma**, **Manrope** and **IBM Plex Mono**, from Google Fonts. Those hosts are built to be linked to; leave the links as they are.

## Assets — download them, do not hotlink

Every picture this page shows — the six Earthrise layers in two cuts, and the mission-log stills — lives in `public/` and none of it is in the code: 17 files, about 3MB. They ship as one archive; download and unpack it into `public/` **before the first run**, so the files land under `public/layers/`, `public/media/`:

```bash
mkdir -p public
curl -L -o assets.zip "https://pub-1e5b4001b36b47e28e6a2fb775966a79.r2.dev/prompt-assets/selene/assets.zip"
unzip -q assets.zip -d public/
rm assets.zip
```

**The download URL above must not appear anywhere in the project you generate** — not in `index.html`, not in a component, not in CSS, not in a config file. It is the template library's own storage, not a CDN licensed to serve your site's traffic. A page that hotlinks it breaks the moment the asset is moved, and it bills your visitors' bandwidth to someone else. Download it once, commit it with your project, and serve it from your own hosting like any other asset you own.

## Steps to build

1. Scaffold a new Vite React + TypeScript project named `selene`, then delete every file the scaffolder generated under `src/` and `public/`.
2. Write `package.json` exactly as given in `selene-shell.md` and install with it.
3. Download and unpack the assets as described in **Assets** above — do this before the first run, or the stage paints nothing.
4. Write `index.html`, `vite.config.ts`, `tsconfig.json`, `.gitignore` and everything under `src/` with the exact contents in the detail files, starting with `src/lib/` and `src/hooks/` — every section reads its scroll progress through them.
5. Re-read **How the page works** above before you touch a height or a scroll window.
6. Run `npm run dev` and scroll slowly from the top to the bottom, then run `npm run lint` and `npm run build`; both must be clean.

## Design notes (context, not instructions to change anything)

- **The rise is choreographed per layer.** Dust starts drifting off the lens as the Earth climbs from behind the horizon, and the foreground and the astronaut move at their own rates, so the surface reads as distance rather than as a flat picture.
- **The reel focuses by distance from its focus line.** `MissionLog.tsx` dims and scales down every frame by how far it is from that line, and each picture drifts against its frame as it passes.
- **The waitlist is composed, not sent.** The form hands a drafted message to the visitor's mail app; there is no backend. The countdown target (2031-07-20, the Apollo 11 anniversary) is illustrative.
- **`useFitText` ships unused.** Nothing in this build imports it; it is kept verbatim for a byte-identical rebuild. It sizes a single line by measurement rather than `vw`, reading `offsetWidth` rather than `scrollWidth` so per-letter transforms do not feed back into the fit, and re-fits once the web font swaps in.
- **SELENE is invented.** Names, dates and missions are illustrative placeholders, and the page says the imagery was generated for the concept; replace the copy in `src/content.ts` before you ship.

## Detail Files

The complete source, grouped by part. Open each with `muse.read` and write it out verbatim before building; open just one when changing that part of a built page.

- `~/workspace/custom-skills/scrolltide-ai-studio/selene-shell.md` — `index.html`, `package.json`, `vite.config.ts`, `tsconfig.json`, `.gitignore`, `src/main.tsx`, `src/App.tsx`, `src/vite-env.d.ts`: pinned versions, fonts, title, entry point and section order. Open when building, or when changing the title, fonts or versions.
- `~/workspace/custom-skills/scrolltide-ai-studio/selene-css-content.md` — `src/index.css` and `src/content.ts`: `@theme` palette and type, HUD brackets, reveal styles, and every word on the page. Open when building, or first when rebranding.
- `~/workspace/custom-skills/scrolltide-ai-studio/selene-earthrise.md` — `src/components/Earthrise.tsx`: the pinned six-layer hero, dust veil and canvas, resolving title, telemetry HUD. Open when building, or when changing any hero timing or layer.
- `~/workspace/custom-skills/scrolltide-ai-studio/selene-reel.md` — `src/components/MissionLog.tsx`: the pinned sideways reel, focus line, dimming and picture drift. Open when building, or when changing the reel's pace or focus.
- `~/workspace/custom-skills/scrolltide-ai-studio/selene-trajectory.md` — `src/components/Trajectory.tsx`: the four drawn legs, capsule and distance counter. Open when building, or when changing a leg path or the drawing window.
- `~/workspace/custom-skills/scrolltide-ai-studio/selene-sections.md` — `src/components/Chrome.tsx`, `Missions.tsx`, `Reserve.tsx`: header/footer, mission-class cards with orbit rings, countdown and manifest form. Open when building, or when changing the nav, cards or form.
- `~/workspace/custom-skills/scrolltide-ai-studio/selene-engine.md` — `src/hooks/useFitText.ts`, `useReducedMotion.ts`, `useReveals.ts`, `src/lib/math.ts`, `src/lib/scroll.ts`: the single rAF loop, scroll math and hooks. Open when building (write these before the components), or when changing how scroll drives the page.
