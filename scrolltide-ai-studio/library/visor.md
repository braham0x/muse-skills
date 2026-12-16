# Visor — VR Product Header Rebuild Prompt

> One-shot prompt for an AI code generator (Claude Code, Cursor, v0, Bolt, etc.), for use in an empty directory. This file holds what the page is, which parts are load-bearing, the exact stack, the asset to download, and the build steps. The exact, complete source of every project file lives verbatim in the five detail files listed at the end — read all five before writing any code, and write each file out unchanged at the path in its heading. Together they are the complete build; follow them literally and the result is pixel-for-pixel the original.

## What this project is

"Visor" is a light, near-white header for a VR hardware product, and the one page in this set that is not dark. It sits on `#eaf1f7`, with the navbar in its own dedicated row rather than floating over the artwork, which is what makes the page read as light and editorial rather than as another dark hero — a small square mark and `Visor` wordmark on the left, four centred links (`Explore`, `Experiences`, `Technology`, `About Us`) with the active one underlined, and a near-black `Get Started` pill on the right. Below it, a rounded 16:9 frame holds a looping video of a woman wearing a pale VR headset, with the words `FUTURE VISION` set enormous in Montserrat across the lower third. The frame is overlapped from below by a centred black `Buy Now $600` pill and three white cards in a plain row: a features card (`Empowering Businesses With Next-Generation VR Technology.`, with a `Learn More` link), a centred `Discover Advanced VR Innovation` card, and a `4.9` rating card with an avatar stack and `750+ Reviews`. Four modals (buy, get started, learn more, reviews) hang off the CTAs.

## How the page works — read this before touching any layer

Three things are load-bearing:

- **The hero is the same video twice.** `CinematicHeroVideo.tsx` plays `/hero.mp4` as a background copy (`z-0`), the `FUTURE VISION` type over it (`z-25`, bottom 5–7%, `13vw` stepping down through the breakpoints to a fixed `130px` at `xl`), and a second, foreground copy of the video (`z-20`) masked by a radial-gradient ellipse (`34% × 88%` at centre, fading out by 85%) so only the character's centre column shows through. The in-code comments call the type "below character" and the foreground copy the occlusion layer, but as written the type's `z-25` puts it **above** the masked copy — reproduce the classes exactly and do not "fix" the z-order to match the comments, or the render changes. The two copies are frame-locked: a `requestAnimationFrame` loop plus `timeupdate` resyncs the foreground copy whenever it drifts more than `0.04`s from the background, and play, pause and restart (bottom-right controls) always drive both.
- **The headset is a hover hotspot.** An invisible rounded trigger over the headset (`z-40`) reveals, on hover, a pulsing dot marker on the headset, a dashed directional line, and a frosted glass card (`Oculus Vision Pro`, `8K Micro-OLED`, `Spatial Neural Display`, foveated optic / 12ms latency / LiDAR eye-tracking). There is no click state; leaving the trigger hides all three.
- **Page-level state lives in `App.tsx`.** `activeNav` (default `'Explore'`) and `activeModal` (`'buy' | 'get-started' | 'learn-more' | 'reviews' | null`) are passed down as props, so all four dialogs share one `AnimatePresence` exit transition in `InteractiveModals` rather than each owning its own state. The only other state is component-local: the navbar's mobile menu, and the hero video's playing and hover flags. The cards section overlaps the frame by negative top margin (`-mt-12 sm:-mt-14 lg:-mt-16`) and the Buy pill overlaps the centre card's top edge (`mb-[-18px] sm:mb-[-20px]`). The three cards themselves are an unrotated `grid-cols-1 md:grid-cols-3` row — no angles, no fan.

Checks that must pass before you call it done: the video fills the rounded 16:9 frame with the type across its lower third, hovering the headset shows the dot, line and glass card, the Buy pill sits over the centre card, and all four modals open and close.

## Reproduce this exactly

The goal is a **byte-identical rebuild**, not an interpretation. Every file in the detail files is the real, final source of a shipped project. Write each one out verbatim.

- **Do not "improve" anything.** Not the copy, not the colour values, not the spacing, not the class names, not the markup structure, not the ids on elements. Odd-looking values are deliberate — including the unused code listed under Design notes.
- **Do not substitute libraries or approaches.** No CSS-in-JS, no other icon package, no other animation library, no router, no state library. The dependency list in `package.json` (in `visor-shell.md`) is complete and exact.
- **Use the pinned versions in `package.json` as written** — do not run `npm install <pkg>@latest`, and do not let a scaffolder overwrite them with newer ones. A different React, Vite or Tailwind version is a different build.
- **Do not add files.** The complete file list is exactly the 13 files named in the detail files, plus the downloaded asset.
- **Keep every accessibility attribute** — `aria-label`, `aria-hidden`, `alt` text. They are load-bearing, not decoration.
- **Keep the comments.** They record why specific values were chosen and are part of the source.
- If a scaffolding tool generates boilerplate (`App.css`, the Vite SVG logos, a starter `App.tsx`, a `README.md`), **delete it** rather than merging it in.

## Tech stack (required — do not substitute)

- Vite 6 + React 19 + TypeScript (`npm run lint` is `tsc --noEmit`)
- `@vitejs/plugin-react` — the React plugin
- Tailwind CSS v4 via the **`@tailwindcss/vite`** plugin — there is **no** `tailwind.config.js`. Everything the design system declares lives in `src/index.css`, imported once with `@import "tailwindcss"` — it is the only stylesheet, and every visual rule outside it is a Tailwind utility class written directly in the JSX. Do not convert this to a config file, CSS modules, or styled-components.
- `lucide-react` for off-the-shelf icons.
- `motion` — the Motion One / `motion/react` package (`import { motion } from 'motion/react'`). This is **not** `framer-motion`; do not install or import that package.
- Fonts are loaded in `index.html` via Google Fonts `<link>` tags, not self-hosted and not through a bundler font plugin: **Montserrat** (800, 900) for the oversized display type, **Outfit** (600–900), **Plus Jakarta Sans** (400–800) and **Syne** (700, 800).

## Assets — download them, do not hotlink

This project needs 1 file that is not in the code. Download it as the **first build step**, then reference it by its **local path** everywhere in the project:

- `public/hero.mp4` ← https://pub-1e5b4001b36b47e28e6a2fb775966a79.r2.dev/prompt-assets/visor/hero.mp4

```bash
mkdir -p public
curl -L -o public/hero.mp4 "https://pub-1e5b4001b36b47e28e6a2fb775966a79.r2.dev/prompt-assets/visor/hero.mp4"
```

**The download URL above must not appear anywhere in the project you generate** — not in `index.html`, not in a component, not in CSS, not in a config file. It is the template library's own storage, not a CDN licensed to serve your site's traffic. A page that hotlinks it breaks the moment the asset is moved, and it bills your visitors' bandwidth to someone else. Download it once, commit it with your project, and serve it from your own hosting like any other asset you own.

The Unsplash photographs referenced in the components are a different case and are **not** covered by the rule above: those are hotlinked deliberately, from a CDN built to be linked to. Leave them exactly as written.

## Steps to build

1. Scaffold a new Vite React + TypeScript project named `visor`, then delete every file the scaffolder generated under `src/` and `public/` — none of it survives into the final project.
2. Write `package.json` exactly as given in `visor-shell.md` and install with it, so the pinned versions are what actually land in `node_modules`.
3. Download the asset as described in **Assets** above — do this before the first run, so the page has real footage immediately.
4. Write `index.html`, `tsconfig.json`, `vite.config.ts`, `.gitignore`, `src/main.tsx`, `src/App.tsx`, `src/index.css` and `src/types.ts` with the exact contents in `visor-shell.md`.
5. Write `src/components/CinematicHeroVideo.tsx`, `src/components/HeroCardsBanner.tsx`, `src/components/InteractiveModals.tsx` and `src/components/Navbar.tsx` with the exact contents in their detail files.
6. Run `npm run dev` and confirm the checks under **How the page works** pass. Run `npm run lint` (`tsc --noEmit`) and `npm run build`; both must be clean.

## Design notes (context, not instructions to change anything)

- The `FUTURE VISION` wordmark is real text, not an image. Keep it as text; replacing it with a PNG loses the responsive scaling.
- The page has no `@theme` block at all — `src/index.css` is `@import "tailwindcss"`, base font rules (Plus Jakarta Sans body, Outfit headings), and the glass/polygon classes named in the next bullet; every colour is an inline arbitrary value or a stock Tailwind shade. Do not invent a palette for it.
- **Unused code ships verbatim.** Syne is loaded in `index.html` but never referenced; `.glass-panel`, `.glass-nav` and the three `.polygon-*-card` clip-paths in `src/index.css` are defined but never used; the `Reviewer` and `VRFeature` types in `src/types.ts` are never imported (only `NavItem` is); and `Check` and `ArrowRight` are imported in `InteractiveModals.tsx` but never rendered. All of it stays for a byte-identical rebuild — do not clean it up.

## Detail Files

The complete source, grouped by part. Open each with `muse.read` and write it out verbatim before building; open just one when changing that part of a built page.

- `~/workspace/custom-skills/scrolltide-ai-studio/visor-shell.md` — `index.html`, `package.json`, `tsconfig.json`, `vite.config.ts`, `.gitignore`, `src/main.tsx`, `src/App.tsx`, `src/index.css`, `src/types.ts`: pinned versions, fonts, title, entry point, page composition and state, global CSS and shared types. Open when building, or when changing the title, fonts, versions or layout shell.
- `~/workspace/custom-skills/scrolltide-ai-studio/visor-hero-video.md` — `src/components/CinematicHeroVideo.tsx`: the doubled frame-synced video, FUTURE VISION type layer, masked foreground copy, Oculus hover hotspot and glass card, playback controls. Open when building, or when changing any hero layer, the sync threshold or the hotspot.
- `~/workspace/custom-skills/scrolltide-ai-studio/visor-cards.md` — `src/components/HeroCardsBanner.tsx`: the Buy Now $600 pill and the three cards under the frame. Open when building, or when changing a card or its CTA.
- `~/workspace/custom-skills/scrolltide-ai-studio/visor-modals.md` — `src/components/InteractiveModals.tsx`: the buy, get-started, learn-more and reviews dialogs. Open when building, or when changing modal copy or forms.
- `~/workspace/custom-skills/scrolltide-ai-studio/visor-navbar.md` — `src/components/Navbar.tsx`: logo, centred desktop links with the active underline, Get Started pill, mobile menu. Open when building, or when changing navigation.
