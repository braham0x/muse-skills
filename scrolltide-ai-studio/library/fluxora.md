# Fluxora — Landing Page Hero Rebuild Prompt

> One-shot prompt for an AI code generator (Claude Code, Cursor, v0, Bolt, etc.), for use in an empty directory. This file holds what the page is, the exact stack, the asset to download, and the build steps. The exact, complete source of every project file lives verbatim in the six detail files listed at the end — read all six before writing any code, and write each file out unchanged at the path in its heading. Together they are the complete build; follow them literally and the result is pixel-for-pixel the original.

## What this project is

"Fluxora" is a tech/design-agency landing page in a warm ember palette — deep near-black ground (`#120400`) bleeding into molten orange and amber (`#ff3d00` → `#ff8a1f`) — built around a looping background video of a man wearing a glowing AR visor. The composition is a single hero section behind a transparent pill-navbar: a small "Hub support..." note over a hairline rule, a three-line display headline ("Technology / Crafted for All / Not *Machines*", with "Machines" set in italic **Instrument Serif** against an otherwise all-sans page), a lede, a flame-gradient "Get started" pill CTA with an arrow tile, a row of four overlapping tinted avatar dots reading "650+ Happy Clients / Live Support", and two glass stat cards ("150+ Projects delivered", "98% Client satisfaction"). On wide viewports (≥1120px) a second, near-invisible "ghost" analytics panel appears at low opacity to the right of the copy. The footer band carries a huge low-opacity "AIM" watermark on the left and a right-aligned "Our Partners" row of five inline SVG wordmarks (BookStore, zantic, Crona, Mercury, Wagon). The navbar itself is a logo-left / pill-nav-center / CTA-right layout that collapses to a burger + slide-down sheet under 940px.

All motion is CSS: the video cross-fades in via an `is-ready` class toggled from `onCanPlay`, and every hero block (`.hero__note`, `.hero__title`, `.hero__sub`, `.hero__cta`, `.hero__stats`, `.hero__foot`) runs the same `rise` keyframe on a staggered `animation-delay`, disabled under `prefers-reduced-motion: reduce`. There is no animation library — no Framer Motion, no GSAP.

## Reproduce this exactly

The goal is a **byte-identical rebuild**, not an interpretation. Every file in the detail files is the real, final source of a shipped project. Write each one out verbatim.

- **Do not "improve" anything.** Not the copy, not the colour values, not the spacing, not the class names, not the markup structure. Odd-looking values are measured against the footage and are deliberate.
- **Do not substitute libraries or approaches.** No Tailwind utility classes in place of the CSS files, no inline `style` props for layout, no CSS-in-JS, no icon package, no UI kit, no animation library. The dependency list in `package.json` (in `fluxora-shell.md`) is complete and exact. (The four `<i style={{ '--a': ..., '--b': ... }} />` avatar dots and the `ghost__bars` inline heights in `Hero.jsx` are the only `style` usage in the project — both are per-item custom-property/data values, not layout, and must be kept exactly as written.)
- **Use the pinned versions in `package.json` as written** — do not run `npm install <pkg>@latest`, and do not let a scaffolder overwrite them with newer ones. A different React or Vite version is a different build.
- **Do not add files.** No extra components, no README, no test setup, no TypeScript, no `tailwind.config.js`. The complete file list is exactly what appears in the detail files, plus the downloaded video asset.
- **Keep every accessibility attribute** — `aria-hidden`, `aria-label`, `aria-expanded`, the `<a className="skip-link">` skip-to-content link, and `main id="main"`. They are load-bearing, not decoration.
- **Keep the comments.** They record why specific values were chosen (e.g. the asymmetric scrim math in `Hero.css`, the autoplay-nudge in `Hero.jsx`) and are part of the source.
- If a scaffolding tool generates boilerplate (`App.css`, the Vite SVG logos, a starter `App.jsx`, an ESLint config), **delete it** rather than merging it in. This project lints with **oxlint**, not ESLint — do not add an ESLint config, and do not add `.oxlintrc.json` either; it plays no part in how the page looks or runs.

## Tech stack (required — do not substitute)

- Vite + React 19 (plain JavaScript, JSX — **not** TypeScript)
- No CSS framework — **real CSS in per-component stylesheets**: `src/styles/globals.css` for resets, tokens and the shared `.btn` system, `src/components/Navbar.css` and `src/components/Hero.css` each imported at the top of their own component. Design tokens live as CSS custom properties in `:root` in `globals.css`. This project does **not** use inline `style` props for layout and does **not** use a utility-CSS framework. Reproduce the CSS files as given; do not convert them.
- Inline SVG icons in `src/components/icons.jsx` — no icon library
- Google Fonts via `<link>` tags in `index.html`: **Inter Tight** (400/500/600/700, the display/UI face), **Inter** (400/500/600, body face), and **Instrument Serif** (italic only) for the single serif accent word

## Assets — download them, do not hotlink

This project needs 1 file that is not in the code: an ~11MB looping hero video. Download it into `public/` before the first run, then reference it by its **local path** everywhere in the project:

- `public/hero-loop.mp4` ← https://pub-1e5b4001b36b47e28e6a2fb775966a79.r2.dev/prompt-assets/fluxora/hero-loop.mp4

```bash
mkdir -p public
curl -L -o public/hero-loop.mp4 "https://pub-1e5b4001b36b47e28e6a2fb775966a79.r2.dev/prompt-assets/fluxora/hero-loop.mp4"
```

**This download URL must not appear anywhere in the project you generate** — not in `index.html`, not in a component, not in CSS, not in a config file. It is the template library's own storage, not a CDN licensed to serve your site's traffic. A page that hotlinks it breaks the moment the asset is moved, and it bills your visitors' bandwidth to someone else. Download the file once, commit it with your project, and serve it from your own hosting like any other asset you own.

In the code, the reference stays local and root-relative — `src="/hero-loop.mp4"` in `Hero.jsx`, and `href="/hero-loop.mp4"` on the `<link rel="preload">` in `index.html` — exactly as written in the detail files. Do not rewrite that path to an absolute URL.

`public/favicon.svg` is plain text (SVG markup) and is given in full in `fluxora-shell.md` — do not treat it as a binary download, and do not substitute a placeholder favicon.

## Steps to build

1. Scaffold a new Vite React project named `fluxora` using the plain JavaScript template (`npm create vite@latest fluxora -- --template react`), then delete every file the scaffolder generated under `src/` and `public/` — none of it survives into the final project.
2. Write `package.json` exactly as given in `fluxora-shell.md` and install with it, so the pinned versions are what actually land in `node_modules`.
3. Download the video asset into `public/` as described in **Assets** above — do this before the first run, so the hero has real footage immediately.
4. Write `index.html`, `src/styles/globals.css`, `src/main.jsx` and `src/App.jsx` with the exact contents in the detail files.
5. Write `src/components/Navbar.jsx`, `src/components/Navbar.css`, `src/components/Hero.jsx`, `src/components/Hero.css` and `src/components/icons.jsx` with the exact contents in the detail files.
6. Write `public/favicon.svg` with the exact SVG markup in `fluxora-shell.md`.
7. Write `vite.config.js` with the exact contents in `fluxora-shell.md`.
8. There is **no** separate `Footer`, `Stats`, or `Partners` component — the entire page is `Navbar` plus one `Hero` section, and the footer band, stat cards and ghost panel all live inside `Hero.jsx`.
9. Run `npm run dev` and confirm the video plays behind the copy, the hero blocks stagger in on load, and the ghost analytics panel only appears at ≥1120px viewport width. Run `npm run build` and confirm it builds clean.

## Design notes (context, not instructions to change anything)

- The brand name in the copy is **Fluxora** throughout — the navbar wordmark, the `<title>`, and the `aria-label`s all agree. Nothing about the source suggests a different working name; reproduce "Fluxora" everywhere it appears and nowhere else.
- Only the word **"Machines"** in the headline uses Instrument Serif italic (`<em>` inside `.hero__title`); every other character on the page is Inter / Inter Tight. This one-word serif swap is the design's single typographic gesture and should not be extended elsewhere.
- The four avatar dots in `.hero__proof` are flat two-stop gradient tints set via inline `--a`/`--b` custom properties, not photographs — there is no avatar image asset in this project.
- `ready` in `Hero.jsx` starts `false` and is flipped by `onCanPlay`; the `prefers-reduced-motion` branch pauses the video and forces `setReady(true)` immediately so a reduced-motion viewer is never left staring at a transparent `<video>`. Keep this exact logic.
- `.hero__ghost` is `display: none` below 1120px and only appears via the `@media (min-width: 1120px)` block, at a deliberately low, near-illegible opacity (`rgba(255,255,255,0.26)` and dimmer) — it's atmospheric texture, not a real feature panel with real copy to make legible.
- The stat cards' `150+` / `98%` and the `650+ Happy Clients` line are placeholder marketing figures baked into the markup, not data to fetch or verify.
- The navbar's own `Logo` (in `icons.jsx`) is drawn in the site's own flame colors (`#FF6A00`/`#FF3D00`/`#FF9A2E`). `public/favicon.svg`, by contrast, is an unrelated purple/blue abstract mark — reproduce it exactly as given regardless of the mismatch; it is the project's real, shipped favicon.

## Detail Files

The complete source, grouped by part. Open each with `muse.read` and write it out verbatim before building; open just one when changing that part of a built page.

- `~/workspace/custom-skills/scrolltide-ai-studio/fluxora-shell.md` — `package.json`, `vite.config.js`, `index.html`, `src/main.jsx`, `src/App.jsx`, `public/favicon.svg`: pinned versions, fonts, title, entry point, skip link, favicon. Open when building, or when changing the title, fonts, favicon or versions.
- `~/workspace/custom-skills/scrolltide-ai-studio/fluxora-globals.md` — `src/styles/globals.css`: ember tokens, resets, skip link, shared `.btn` system, reduced-motion guard. Open when building, or when changing palette, fonts or buttons.
- `~/workspace/custom-skills/scrolltide-ai-studio/fluxora-navbar.md` — `src/components/Navbar.jsx` and `Navbar.css`: transparent pill nav, burger and slide-down sheet under 940px. Open when building, or when changing nav links or the mobile sheet.
- `~/workspace/custom-skills/scrolltide-ai-studio/fluxora-hero.md` — `src/components/Hero.jsx`: video, copy, CTA, proof dots, stat cards, ghost panel, footer band and partners. Open when building, or when changing copy, stats or the video logic.
- `~/workspace/custom-skills/scrolltide-ai-studio/fluxora-hero-css.md` — `src/components/Hero.css`: asymmetric scrim, layout, stat cards, ghost panel, watermark, entrance stagger, breakpoints. Open when building, or when changing spacing, scrim or responsive behaviour.
- `~/workspace/custom-skills/scrolltide-ai-studio/fluxora-icons.md` — `src/components/icons.jsx`: logo, globe, chevron, arrow, menu/close, and the five partner wordmarks. Open when building, or when changing marks or partners.
