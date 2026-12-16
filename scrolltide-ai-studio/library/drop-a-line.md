# Drop a Line — Footer Section Rebuild Prompt

> Build this exactly as described. Every measurement, colour and piece of copy below is deliberate — reproduce it rather than improving on it.

This document holds what the section is, how to add it to a project, and which parts are load-bearing. The six source files verbatim live in the detail files listed at the end — read all six before writing any code, and write each one out unchanged at its `src/sections/SmallMachines/` path. Together they are the complete build; nothing else is needed.

## What this section is

A closing contact footer for a small interface studio, **Small Machines** (a fictional studio), split into a light column and a dark panel of moving light.

**The left column**, on cool white (`#edf1f7`), carries a pill with a pulsing blue dot ("Two commissions open this winter"), the headline **"Give every click / a little *theatre*."** in Satoshi with "theatre" in italic blue IM Fell English, a lede ("We design and build tactile interface moments (buttons, toggles, reveals) for product teams who care how things feel."), three overlapping gradient avatars with "4.9 from 80+ product teams", and a dark **magnetic "Commission a button ↗" pill** that leans toward the pointer while a blue fill blooms from wherever the pointer entered (and drains back out where it leaves) and the arrow swaps out through its corner. At its foot: the Small Machines mark and tagline ("Interfaces you can almost touch."), three link columns (Cabinet, Studio, Small print), and "© 2026 Small Machines · Hand-made in Edinburgh".

**The right panel** is a large rounded card filled with **a slow, dark mesh gradient** — glowing pools of peach and orange up top, a cream hot spot, violet and lilac below, a near-black navy corner, all drifting on their own paths and blended with no edges — under film grain. On it sit:

- a frosted chip ("( Write to the workshop )", a live "Replying today · usually within a few hours" line that reads the studio's own clock in Edinburgh, the address `hello@smallmachines.studio` and a Copy button),
- a **frosted postcard** newsletter sign-up ("Workbench notes", a perforated stamp that lifts on hover, a wavy postmark stamped with the studio's live time, an email field whose arrow turns to a spinner and then a tick),
- and a giant two-line **"Drop / a line."** in frosted white Satoshi, filling whatever height is left, anchored bottom-left, with a violet sheen sweeping across it every few seconds.

Move the pointer over the word and **it turns into a design tool's inspect mode**: a soft circle swaps the filled glyphs for crawling dotted outlines, measurement frames with panel coordinates trail the pointer and fade, faint guides cross at the cursor, a chip names the glyph underneath, and the mesh gradient's pale pool and the postcard's sheen follow along. The whole word is a `mailto:` link. Along the panel's foot: frosted chips with X, Instagram, GitHub and Dribbble links and a "Back to the cabinet ↑" button that scrolls to the top of the page.

On entry the headline lines slide up out of masks, the supporting pieces rise in on a stagger, the panel opens out from slightly inset as it scrolls into view, and the giant word's letters rise one by one.

## Add this to the project I already have

**Do not scaffold a new application.** Do not run `create-react-app`, `npm create vite`, or any generator. Do not create, overwrite or reformat `package.json`, `vite.config.*`, `tsconfig.*`, `index.html`, `src/main.*`, `src/App.*`, or any global stylesheet I already have beyond the one `@import` line described below. Do not reorganise my folders and do not add a router.

Add **only** the six files in the detail files below, at their `src/sections/SmallMachines/` paths, then render the section where I ask for it. If a file already exists at one of those paths, stop and tell me instead of overwriting it.

This is the last band of a page. It renders in normal document flow, spans the full width of its container, and sits under whatever is already above it:

```tsx
import ContactSection from "./sections/SmallMachines/ContactSection";

// ...at the bottom of your page
<ContactSection />
```

If I have no React project at all, then and only then create a minimal Vite + React + TypeScript one first (`npm create vite@latest . -- --template react-ts`), set up Tailwind v4 as below, and add these files to it unchanged.

## Reproduce this exactly

- **Landscape windows (≥ 820 px wide and wider than 23:20) get exactly one viewport**: a grid of a `clamp(320px, 34vw, 600px)` column beside the panel, every size reading off both `vw` and `vh`. Short windows shed copy in order — the lede and postcard note under 620 px tall, the avatars, tagline and copyright under 540 px. **Portrait and narrow windows stack** the column over a `clamp(480px, 78svh, 860px)` panel at natural height. Keep both layouts and their breakpoints.
- **The giant word is an SVG, not text in a box.** It is measured glyph by glyph once Satoshi has loaded, drawn as one `<text>` per glyph, and fitted to its region with `preserveAspectRatio="xMinYMax meet"` — that is what lets it fill whatever height is left at any window size. Do not replace it with a CSS font size or `vw` text.
- **The mesh gradient is WebGL2 on a small buffer under a CSS blur.** `.machines-mist` overhangs the panel by 48 px on every side so the blur never pulls a dark fringe in from the edge. Keep the overhang and the blur. The `.machines-hello-panel` background is a CSS stand-in that shows until (or unless) WebGL paints over it.
- **Keep the outline dots a constant size on screen.** `ContactSection` tracks the SVG's scale (`unit`) and divides the dot size and gap by it; without that the dotted outlines grow and shrink with the window.
- **Every class, theme token, keyframe and SVG id is namespaced `machines-`.** Keep the names — they exist so this section adds to my Tailwind theme and stylesheet instead of overwriting `ink`, `stage`, `font-display`, `.rise` or `#gw-k` if I already have them. The section's colours are custom properties scoped to `.machines-contact`, so they do not leak onto my page.
- Four families: Satoshi for the headline, brand name, postcard title and giant word; IM Fell English italic for "theatre"; Inter for everything else; JetBrains Mono for the workshop chip, address, postmark and inspect chip.
- Keep the markup structure, class names and copy as written. `content.ts` holds every word; the email and links are placeholders for my own.

## Tech stack (required — do not substitute)

- **React 19** with function components and hooks, in **TypeScript** (`.tsx`)
- **Tailwind CSS v4** (CSS-first config with `@theme`). Not Tailwind v3 — there is no `tailwind.config.js` here and the tokens will not register under v3.
- **Raw WebGL2** for the mesh gradient (`mist.ts`), and a plain 2D canvas for the inspect overlay (`inspector.ts`). No other libraries — no Framer Motion, no icon packages, no WebGL wrapper. Every icon is inline SVG.
- `ContactSection.tsx` and `parts.tsx` start with `'use client'` so the section drops into a Next.js App Router page as well as a Vite app. Leave it there; Vite ignores it.

If my project does not have Tailwind v4 yet, add it for Vite with `npm install tailwindcss @tailwindcss/vite`, register `tailwindcss()` in the `plugins` array of my existing Vite config, and make sure my main stylesheet starts with `@import "tailwindcss";`. For Next.js use `@tailwindcss/postcss` instead, per Tailwind's own instructions.

## Fonts

Add these to your document head if they are not already loaded:

```html
<link rel="preconnect" href="https://api.fontshare.com" />
<link href="https://api.fontshare.com/v2/css?f[]=satoshi@1&display=swap" rel="stylesheet" />
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=IM+Fell+English:ital@1&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@500&display=swap" />
```

Satoshi is served by Fontshare, which is a public font CDN meant to be linked like Google Fonts.

## Assets

None. The mesh gradient, grain, stamp, postmark, avatars and every icon are drawn in code.

## Steps to build

1. Confirm Tailwind v4 is set up (see Tech stack).
2. Create the six files from the detail files below under `src/sections/SmallMachines/`.
3. In the stylesheet that already holds `@import "tailwindcss";`, add this line directly beneath it:

   ```css
   @import "./sections/SmallMachines/small-machines.css";
   ```

   Adjust the relative path if your stylesheet does not live in `src/`. The file must be imported from CSS, not from a component — a `@theme` block only registers utilities when Tailwind processes it together with `@import "tailwindcss"`.
4. Add the font links to your document head.
5. Render `<ContactSection />` at the bottom of your page, then scroll down to it, sweep the pointer across "Drop a line.", hover the CTA, copy the address and submit the postcard with a bad and then a good address.

## Design notes (context, not instructions to change anything)

- The mesh gradient is a weighted blend of Gaussian colour pools, each drifting on its own slow Lissajous path over a deep indigo ground, with one low-frequency warp to keep the shapes organic — so there are no edges anywhere. The palette is the `pool(...)` lines in `mist.ts`; change a colour or a pool's weight there. It renders to a small buffer and the CSS blur does the softening, which is far cheaper than blurring in the shader, and it runs only while the panel is on screen.
- The inspect mode is two SVG masks over the same glyphs: `machines-gw-hide` punches a soft circle out of the filled word, and `machines-gw-show` reveals the dotted-outline copy through the same circle. `inspector.ts` moves both circles, draws the measurement frames and guides on a 2D canvas above the panel, positions the glyph chip, and sets `--mx` / `--my` on the postcard so its sheen and rim light follow the pointer. Each measurement frame lingers for 1.5 s.
- The panel's entrance is scroll-linked, not a one-shot animation: as the panel rises into view its `clip-path` inset closes from a few percent to zero with rounded corners, and the word slides up the last 14% of its height. Scroll back up and it reverses.
- The "Replying today / tomorrow" line and the postmark read the studio's time zone (`Europe/London`) with `Intl.DateTimeFormat` and update every ten seconds, so the dot turns amber outside 08:00–18:00 in Edinburgh, not the visitor's town.
- The newsletter is a front-end mock: a valid address shows a spinner for 1.1 s and then the thank-you line, and an invalid one shakes the field and shows the red note. Wire `submit` in `parts.tsx` to your own endpoint.
- "No. 01 Unfurl" in the Cabinet column and "Back to the cabinet" both scroll to the top of the page; the studio's site keeps its work at the top. Point them wherever your own page's top lives.
- With `prefers-reduced-motion` the entrance transitions are skipped, the dots stop pulsing and the outline ants stop crawling, and the mesh gradient stops drifting once it has settled.
- Known quirk, preserved verbatim: the CSS rule meant to draw link underlines in on hover is keyed to `.machines-footer-link:hover`, a class no element carries (the links use `machines-index-link`, `machines-social`, `machines-email-link`), so the draw does not fire as shipped. Leave it when rebuilding exactly; fix the selector only as a deliberate change on top.

## Detail Files

The complete source, one file per detail file. Open each with `muse.read` and write it out verbatim before building; open just one when changing that part of a built section.

- `~/workspace/custom-skills/scrolltide-ai-studio/drop-a-line-contact-section.md` — `src/sections/SmallMachines/ContactSection.tsx`: left column, panel, glyph measurement, scroll-linked entrance, giant-word SVG with gradients and inspect masks. Open when building, or when changing layout, the giant word or the entrance.
- `~/workspace/custom-skills/scrolltide-ai-studio/drop-a-line-content.md` — `src/sections/SmallMachines/content.ts`: every word, placeholder email and links, avatar gradients, link columns, giant-word lines. Open when building, or first when rebranding.
- `~/workspace/custom-skills/scrolltide-ai-studio/drop-a-line-inspector.md` — `src/sections/SmallMachines/inspector.ts`: inspect mode — mask circle, measurement frames, guides, glyph chip, postcard sheen and mist pointer. Open when building, or when changing the inspect behaviour.
- `~/workspace/custom-skills/scrolltide-ai-studio/drop-a-line-mist.md` — `src/sections/SmallMachines/mist.ts`: WebGL2 mesh gradient — GLSL colour pools, cream hot spot, pointer pool and drag smear. Open when building, or when changing the panel's colours or drift.
- `~/workspace/custom-skills/scrolltide-ai-studio/drop-a-line-parts.md` — `src/sections/SmallMachines/parts.tsx`: magnetic button, avatars, brand mark, index links, workshop chip with copy, postmark, stamp, postcard sign-up. Open when building, or when wiring the newsletter to a real endpoint.
- `~/workspace/custom-skills/scrolltide-ai-studio/drop-a-line-css.md` — `src/sections/SmallMachines/small-machines.css`: Tailwind v4 `@theme` tokens, scoped colours, glass, entrances, panel and grain, newsletter states, giant word, layout breakpoints. Open when building, or when changing colours, type sizes or breakpoints.
