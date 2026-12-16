# SELENE — stylesheet and content source

Verbatim source for the `@theme` palette/type/reveal styles and every word on the page. Open when building SELENE, or first when rebranding. Write each file out unchanged at the path in its heading.

## File: `src/index.css`

```css
@import "tailwindcss";

/* Lenis' own stylesheet (its package exports don't expose the .css path). */
html.lenis,
html.lenis body {
  height: auto;
}
.lenis:not(.lenis-autoToggle).lenis-stopped {
  overflow: clip;
}
.lenis.lenis-smooth iframe {
  pointer-events: none;
}

/* ------------------------------------------------------------------
   Type system
   Display: Michroma — wide, engineered caps. Used sparingly and always
            tracked out, like lettering on a hull.
   Text:    Manrope.
   Mono:    IBM Plex Mono for telemetry: coordinates, clocks, labels.
   ------------------------------------------------------------------ */
@theme {
  --font-display: "Michroma", "Eurostile", "Arial Black", sans-serif;
  --font-sans: "Manrope", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  --font-mono: "IBM Plex Mono", ui-monospace, Menlo, monospace;

  --color-void: #05070c;
  --color-void-2: #0b0f18;
  --color-regolith: #c9ccd3;
  --color-dust: #8b909b;
  --color-earth: #6fb6ff;
  --color-sunlit: #f2e6c9;

  --text-hero: clamp(2.25rem, 8.6vw, 9rem);
  --text-hero--line-height: 1;
  --text-hero--letter-spacing: 0.24em;

  --text-display: clamp(1.75rem, 4vw, 3.75rem);
  --text-display--line-height: 1.08;
  --text-display--letter-spacing: 0.02em;

  --text-lead: clamp(1.125rem, 1.6vw, 1.5rem);
  --text-lead--line-height: 1.45;
  --text-lead--letter-spacing: -0.01em;

  --text-body: clamp(0.9375rem, 1.05vw, 1.0625rem);
  --text-body--line-height: 1.65;
  --text-body--letter-spacing: -0.005em;

  --text-label: 0.6875rem;
  --text-label--line-height: 1.3;
  --text-label--letter-spacing: 0.16em;
}

@layer base {
  html {
    -webkit-text-size-adjust: 100%;
    background: var(--color-void);
  }
  body {
    margin: 0;
    background: var(--color-void);
    color: var(--color-regolith);
    font-family: var(--font-sans);
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
    overflow-x: clip;
  }
  ::selection {
    background: var(--color-earth);
    color: var(--color-void);
  }
  :focus-visible {
    outline: 1.5px solid var(--color-earth);
    outline-offset: 3px;
    border-radius: 4px;
  }
}

@layer utilities {
  .h-screen-s {
    height: 100svh;
  }

  /* HUD corner brackets. */
  .brackets {
    background:
      linear-gradient(currentColor, currentColor) top left / 14px 1px,
      linear-gradient(currentColor, currentColor) top left / 1px 14px,
      linear-gradient(currentColor, currentColor) top right / 14px 1px,
      linear-gradient(currentColor, currentColor) top right / 1px 14px,
      linear-gradient(currentColor, currentColor) bottom left / 14px 1px,
      linear-gradient(currentColor, currentColor) bottom left / 1px 14px,
      linear-gradient(currentColor, currentColor) bottom right / 14px 1px,
      linear-gradient(currentColor, currentColor) bottom right / 1px 14px;
    background-repeat: no-repeat;
  }

  [data-reveal] {
    opacity: 0;
    transform: translate3d(0, 24px, 0);
    transition:
      opacity 1s cubic-bezier(0.2, 0.7, 0.1, 1),
      transform 1s cubic-bezier(0.2, 0.7, 0.1, 1);
  }
  [data-reveal].is-in {
    opacity: 1;
    transform: none;
  }
  @media (prefers-reduced-motion: reduce) {
    [data-reveal] {
      transform: none;
    }
  }
}

@keyframes leg-in {
  from {
    opacity: 0;
    transform: translate3d(0, 12px, 0);
  }
}
```

## File: `src/content.ts`

```ts
/**
 * Every word on the page. SELENE is a concept brand — names, dates and
 * missions are illustrative placeholders, and the page says so.
 */

export const brand = {
  name: 'Selene',
  wordmark: 'SELENE',
  email: 'crew@selene.space',
};

export const nav = [
  {label: 'Log', href: '#log'},
  {label: 'Trajectory', href: '#trajectory'},
  {label: 'Missions', href: '#missions'},
  {label: 'Reserve', href: '#reserve'},
];

export const hero = {
  title: 'EARTHRISE',
  kicker: 'A concept for lunar expeditions',
  site: 'Mare Tranquillitatis · 0.67°N 23.47°E',
};

export const intro = {
  eyebrow: 'Mission log',
  heading: 'The first holiday that leaves the planet.',
  body: 'Four days out, a week on the surface, and one view nobody has ever forgotten. This is the trip, frame by frame.',
};

export const log = [
  {tag: 'T−0', title: 'Launch', body: 'Nine minutes of thunder, then silence and the curve of the Earth.', image: '/media/cards/m1-launch.webp'},
  {tag: 'Day 3', title: 'Lunar orbit', body: 'The far side scrolls past the window. Your hand on the glass.', image: '/media/cards/m2-orbit.webp'},
  {tag: 'Day 4', title: 'Base Tranquillity', body: 'Pressurised domes, a hot meal, and a skylight pointed home.', image: '/media/cards/m3-base.webp'},
  {tag: 'Day 5', title: 'First steps', body: 'Footprints that will outlast every building you have ever seen.', image: '/media/cards/m4-walk.webp'},
];

/** Legs of the Earth → Moon trajectory, in drawing order. */
export const trajectory = {
  eyebrow: 'Trajectory',
  heading: '384,400 km, drawn as you scroll.',
  legs: [
    {day: 'Day 0', title: 'Parking orbit', body: 'Two laps of the Earth while the crew and craft are checked.'},
    {day: 'Day 0', title: 'Trans-lunar injection', body: 'A six-minute burn and you are on your way. No turning back for three days.'},
    {day: 'Day 3', title: 'Lunar orbit insertion', body: 'The engine fires behind the Moon, out of contact with Earth. Then: capture.'},
    {day: 'Day 4', title: 'Descent', body: 'Twelve minutes from orbit to the dust of Tranquillity.'},
  ],
};

export const missions = {
  eyebrow: 'Missions',
  heading: 'Three ways to leave.',
  note: 'Concept missions — durations illustrative.',
  items: [
    {name: 'Orbiter', days: 6, lines: ['Two lunar orbits', 'Far-side flyover', 'Earthrise from orbit'], cta: 'Join the Orbiter list'},
    {name: 'Lander', days: 10, lines: ['Four nights at Base Tranquillity', 'Two surface EVAs', 'Earthrise from the surface'], cta: 'Join the Lander list', featured: true},
    {name: 'Resident', days: 28, lines: ['A full lunar day and night', 'Rover traverse to the highlands', 'Science crew rotation'], cta: 'Join the Resident list'},
  ],
};

export const reserve = {
  eyebrow: 'Reserve',
  heading: 'Put your name on the manifest.',
  body: 'No payment, no commitment. We’ll write when the next window opens.',
  /** Illustrative launch window for the countdown (the Apollo 11 anniversary). */
  window: '2031-07-20T20:17:00Z',
  windowLabel: 'Next launch window (concept)',
};
```
