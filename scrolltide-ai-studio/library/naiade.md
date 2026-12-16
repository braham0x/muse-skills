# NAÏADE — Jewellery Camera-Move Storefront Rebuild Prompt

> One-shot prompt for an AI code generator (Claude Code, Cursor, v0, Bolt, etc.), for use in an empty directory. This file holds what the page is, which parts are load-bearing, the exact stack, the assets to download, and the build steps. The exact, complete source of every project file lives verbatim in the seven detail files listed at the end — read all seven before writing any code, and write each file out unchanged at the path in its heading. Together they are the complete build; follow them literally and the result is pixel-for-pixel the original.

## What this project is

"NAÏADE — The Deep End" is a storefront for a fictional fine-jewellery house built as **one continuous camera move** on the scrollbar: a 481-frame film at 24 fps, scrubbed by scroll through a pinned stage 1500svh tall (1300svh on phones). It opens at night on a woman in black seated at the edge of a lit pool, Paraíba-blue stones at her ears, throat and hand. Scrolling cranes up to her face, then into a macro of the earring, down her neck to the pendant and down to the ring on her hand — and each time the camera lands on a piece, an ivory product card slides in from the side with its name, a specification table, a price and an add-to-bag button (`Undertow Drops` from the left, `Deep End Pendant` from the right, `Night Swim Ring` from the left), while the film narrows to keep the jewel in view. Then the film rewinds fast to the wide shot, an ivory sheet with rounded shoulders rises over the last frame holding all three pieces and the set, and the page closes on a huge `NAÏADE` wordmark with a private-viewing form. A thin rail on the right ticks off each piece as the camera travels; a preloader holds on the wordmark until the film is ready; a slide-in bag drawer confirms every add with a toast. Type is Bodoni Moda over Albert Sans with Martian Mono labels; the palette is night water, ivory and Paraíba teal.

## How the page works — read this before touching any number

This is **one long pinned stage**, and three things are load-bearing:

- **One rAF loop runs the page.** `src/lib/scroll.ts` advances Lenis and then lets every scroll-driven component read its own position and write styles directly. Nothing goes through React state while scrolling, so the page never re-renders mid-scroll. Do not move any of it into `useState`, and do not add a second scroll or animation library.
- **The timeline is the page.** `src/lib/timeline.ts` lays out the whole camera move — hero, crane to the face, earring, pendant, ring, rewind — as windows of scroll progress, and the Stage reads them every frame to place the film, the cards and the rail. Change a window and every beat after it moves. Film seconds run 0–5 hero→face, 5–10 face→earring, 10–15 earring→pendant, 15–20 pendant→ring; each card holds on a frozen landing frame, then the last stretch rewinds to frame 0 for the outro line.
- **Cards and film share the screen on desktop.** When a card slides in from an edge, the Stage narrows the film so the jewel stays in view beside it, cropping around the jewel's focal point rather than the frame centre; on phones the card comes up from the bottom instead and the film shrinks to the space above it.

Checks that must pass before you call it done: no sideways scroll at 390, 768, 1280 or 1920; each card arrives exactly as the camera settles on its piece; and the rewind lands on the wide shot before the closing sheet rises.

## Reproduce this exactly

The goal is a **byte-identical rebuild**, not an interpretation. Every file in the detail files is the real, final source of a shipped project. Write each one out verbatim.

- **Do not "improve" anything.** Not the copy, not the colour values, not the timing constants, not the breakpoints.
- **Do not substitute libraries or approaches.** The dependency list in `package.json` (in `naiade-shell.md`) is complete and exact.
- **Use the pinned versions in `package.json` as written** — do not run `npm install <pkg>@latest`.
- **Do not add files.** The complete file list is exactly the 29 files named in the detail files, plus the downloaded assets.
- **Keep every accessibility attribute** — `aria-label`, `aria-hidden`, `alt` text, and every reduced-motion branch.
- **Keep the comments.** They record why each number has the value it does.
- If a scaffolding tool generates boilerplate (`App.css`, the Vite SVG logos, a starter `App.tsx`, a `README.md`), **delete it** rather than merging it in.

## Tech stack (required — do not substitute)

- Vite 6 + React 19 + **TypeScript** (`npm run lint` is `tsc --noEmit`)
- `@vitejs/plugin-react` — the React plugin
- Tailwind CSS v4 via the **`@tailwindcss/vite`** plugin — there is **no** `tailwind.config.js`; colours, fonts and type scale are an `@theme` block in `src/index.css`.
- **Lenis** for smooth scrolling, advanced from the page's single rAF loop. There is **no** GSAP, no Motion and no animation library: every scroll beat is plain arithmetic on scroll progress.
- Fonts by `<link>` in `index.html` from Google Fonts: **Bodoni Moda** for display, **Albert Sans** for text and **Martian Mono** for labels. That host is built to be linked to; leave the link as it is.

## Assets — download them, do not hotlink

Every picture and film this page shows lives in `public/`, and none of it is in the code: 965 files, about 17MB. They ship as one archive; download and unpack it into `public/` **before the first run**, so the files land under `public/frames/`, `public/media/`:

```bash
mkdir -p public
curl -L -o assets.zip "https://pub-1e5b4001b36b47e28e6a2fb775966a79.r2.dev/prompt-assets/naiade/assets.zip"
unzip -q assets.zip -d public/
rm assets.zip
```

**The download URL above must not appear anywhere in the project you generate** — not in `index.html`, not in a component, not in CSS, not in a config file. It is the template library's own storage, not a CDN licensed to serve your site's traffic. A page that hotlinks it breaks the moment the asset is moved, and it bills your visitors' bandwidth to someone else. Download it once, commit it with your project, and serve it from your own hosting like any other asset you own.

## Steps to build

1. Scaffold a new Vite React + TypeScript project named `naiade`, then delete every file the scaffolder generated under `src/` and `public/`.
2. Write `package.json` exactly as given in `naiade-shell.md` and install with it.
3. Download and unpack the assets as described in **Assets** above — do this before the first run, or the page shows nothing.
4. Write `index.html`, `vite.config.ts`, `tsconfig.json`, `.gitignore` and everything under `src/` with the exact contents in the detail files, starting with `src/lib/` and `src/hooks/` — every component reads from them.
5. Re-read **How the page works** above before you touch a timing constant or a scroll window.
6. Run `npm run dev` and go through the page slowly from top to bottom, then run `npm run lint` and `npm run build`; both must be clean.

## Design notes (context, not instructions to change anything)

- **Why a frame sequence instead of `<video>`.** Scrubbing a `<video>` means writing `currentTime` on every scroll tick, and browsers answer with asynchronous seeks that drop or coalesce under fast scrolling. Decoded WebP frames make choosing one an array index and painting it one draw call. `d` is the landscape cut and `m` the portrait cut for phones. Re-encode the frames as a video and the scrub turns to mush.
- **Scroll is speed-ramped onto film time.** `timeRemap.ts` maps scroll progress to film seconds through a monotone cubic curve: flat stretches are slow-motion holds on the hero beats, steep stretches fast-forward through the travelling shots, and monotonicity guarantees the film never runs backwards while you scroll forwards.
- **The preloader waits for a coarse spread, not the whole film.** It lifts once `READY_AT` (28) frames spread across the film have decoded — enough to scrub without blanks — and gives up after 6 seconds rather than hold the page hostage on a slow connection.
- **The nav uses `mix-blend-difference`.** One white bar reads over both the night film and the ivory cards without ever switching colour in code.
- **The bag is a front-end toy.** `src/lib/bag.ts` is a tiny in-memory store shared by every add button and the drawer; there is no checkout or backend. Wire it to your own commerce platform before you sell anything.
- **NAÏADE is invented.** The house, the pieces, the prices and the specifications are placeholder content; replace them in `src/content.ts` before you ship.

## Detail Files

The complete source, grouped by part. Open each with `muse.read` and write it out verbatim before building; open just one when changing that part of a built page.

- `~/workspace/custom-skills/scrolltide-ai-studio/naiade-shell.md` — `index.html`, `package.json`, `vite.config.ts`, `tsconfig.json`, `.gitignore`, `src/main.tsx`, `src/App.tsx`, `src/vite-env.d.ts`: pinned versions, fonts, title, entry point. Open when building, or when changing the title, fonts or versions.
- `~/workspace/custom-skills/scrolltide-ai-studio/naiade-css-content.md` — `src/index.css` and `src/content.ts`: `@theme` palette and type, grain/glint/reveal styles, and the brand, products, specs and prices. Open when building, or first when rebranding.
- `~/workspace/custom-skills/scrolltide-ai-studio/naiade-engine.md` — `src/lib/scroll.ts`, `timeline.ts`, `timeRemap.ts`, `frames.ts`, `math.ts`: the single rAF loop, beat/card/focal windows, monotone speed ramp, frame loader. Open when building (write these before the components), or when changing any timing.
- `~/workspace/custom-skills/scrolltide-ai-studio/naiade-hooks-bag.md` — `src/hooks/useFitText.ts`, `useReducedMotion.ts`, `useReveals.ts`, `src/lib/bag.ts`: fit-text wordmark, reduced-motion, reveal observer, in-memory bag store. Open when building, or when wiring a real checkout.
- `~/workspace/custom-skills/scrolltide-ai-studio/naiade-stage.md` — `src/components/Stage.tsx`: canvas paint, playhead chase, card/hero/outro/rail driving, film narrowing and focal crop. Open when building, or when changing how the film and cards share the screen.
- `~/workspace/custom-skills/scrolltide-ai-studio/naiade-cards.md` — `src/components/ProductCard.tsx`, `HeroCopy.tsx`, `Outro.tsx`, `ChapterRail.tsx`: the ivory product card, hero type, outro lines, right rail. Open when building, or when changing the card or hero copy layout.
- `~/workspace/custom-skills/scrolltide-ai-studio/naiade-chrome.md` — `src/components/Nav.tsx`, `Preloader.tsx`, `Closing.tsx`, `Footer.tsx`, `BagDrawer.tsx`: blend-difference nav, preloader, closing sheet with the set, footer wordmark, bag drawer and toast. Open when building, or when changing anything around the film.
