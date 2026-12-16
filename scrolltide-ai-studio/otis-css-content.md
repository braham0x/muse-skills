# Otis — stylesheet and content source

Verbatim source for the palette, type and all copy. Open when building Otis, or first when rebranding: the light/dark palettes live in `src/index.css`, and the name, bio, press outlets, face moods and `rig` landmarks live in `src/content.ts`. Write each file out unchanged at the path in its heading.

## File: `src/index.css`

```css
@import 'tailwindcss';

/* Cool fog page, near-black ink; the cobalt disc and mustard marker come from Otis himself. */
:root {
  --page: #e8ebf1;
  --ink: #12141b;
  --mute: #12141b99;
  --line: #12141b1f;
  --field: #f6f7fa;
  --disc: #2f4bf0;
  --sun: #f2b31b;
  color-scheme: light;
}
:root[data-theme='dark'] {
  --page: #0e1015;
  --ink: #eef0f5;
  --mute: #eef0f599;
  --line: #eef0f526;
  --field: #171a21;
  color-scheme: dark;
}

@theme inline {
  --color-page: var(--page);
  --color-ink: var(--ink);
  --color-mute: var(--mute);
  --color-line: var(--line);
  --color-field: var(--field);
  --color-disc: var(--disc);
  --color-sun: var(--sun);
}

@theme {
  --font-display: 'Satoshi', 'Inter', ui-sans-serif, system-ui, sans-serif;
  --font-sans: 'Inter', ui-sans-serif, system-ui, sans-serif;
  --font-serif: 'Instrument Serif', Georgia, serif;
  --font-wide: 'Unbounded', 'Satoshi', sans-serif;
  --font-mono: 'JetBrains Mono', ui-monospace, Menlo, monospace;

  --text-lede: clamp(14px, 1.05vw, 16px);
  --text-lede--line-height: 1.5;
  --text-lede--letter-spacing: -0.006em;
  --text-ui: 12px;
  --text-ui--line-height: 1;
  --text-ui--letter-spacing: 0.08em;
  --text-micro: 11px;
  --text-micro--line-height: 1.2;
  --text-micro--letter-spacing: 0.1em;
  --text-wordmark: clamp(15px, 1.35vw, 20px);
  --text-wordmark--line-height: 1;
}

html,
body,
#root {
  min-height: 100%;
}
html {
  background: var(--page);
  color: var(--ink);
  -webkit-font-smoothing: antialiased;
  transition: background-color 0.3s;
}
body {
  margin: 0;
  overflow-x: hidden;
  font-family: var(--font-sans);
  background: var(--page);
}

/* Satoshi Black, tracked in hard — it reads as one slab behind the head. */
.headline {
  font-family: var(--font-display);
  font-weight: 900;
  line-height: 0.84;
  letter-spacing: -0.045em;
  text-transform: uppercase;
}

/* The marker sits on the lower half of the name, like a highlighter pass. */
.marker {
  background: linear-gradient(transparent 52%, var(--sun) 52%, var(--sun) 92%, transparent 92%);
  padding-inline: 0.04em;
}

/* Stage tucks up under the headline so the hair breaks over the type. */
.stage {
  margin-top: calc(var(--mega, 80px) * -0.3);
}
@media (min-width: 768px) {
  .stage {
    margin-top: calc(var(--mega, 160px) * -0.62);
  }
}

/* Grab cursor: a ring that shows over the face and tightens while held. */
.grab-ring {
  position: fixed;
  left: 0;
  top: 0;
  z-index: 50;
  pointer-events: none;
}
.grab-ring::before,
.grab-ring::after {
  content: '';
  position: absolute;
  border-radius: 999px;
  transition:
    transform 0.18s cubic-bezier(0.3, 1.6, 0.5, 1),
    opacity 0.18s;
  opacity: 0;
}
.grab-ring::before {
  width: 34px;
  height: 34px;
  margin: -17px 0 0 -17px;
  border: 1.5px solid #fff;
  mix-blend-mode: difference;
  transform: scale(0.6);
}
.grab-ring::after {
  width: 6px;
  height: 6px;
  margin: -3px 0 0 -3px;
  background: #fff;
  mix-blend-mode: difference;
}
.grab-ring[data-on='1']::before,
.grab-ring[data-on='1']::after {
  opacity: 1;
  transform: scale(1);
}
.grab-ring[data-held='1']::before {
  transform: scale(0.62);
}

.hint {
  transition:
    opacity 0.4s,
    transform 0.4s;
}

@media (prefers-reduced-motion: reduce) {
  .grab-ring::before,
  .grab-ring::after,
  .hint {
    transition: none;
  }
}
```

## File: `src/content.ts`

```ts
export const person = {
  name: 'Otis',
  handle: '@otispell',
};

export const nav = [
  {label: 'Work', href: '#work'},
  {label: 'Notes', href: '#notes'},
];

export const bio = [
  'I make faces for a living.',
  'Eleven years of sculpting and animating cartoon characters — mostly for games, a few for cereal boxes, one for a very confused bank. I still can’t draw hands.',
  'These days I build small tools that let anyone rig a face in an afternoon. I write about what breaks every other Sunday:',
];

/** Invented outlets — set as wordmarks in different faces, like a press strip. */
export const press = [
  {name: 'The Polygon Review', font: 'font-serif italic'},
  {name: 'RIGGED', font: 'font-wide tracking-[0.08em]'},
  {name: 'frameline', font: 'font-display font-black lowercase tracking-[-0.04em]'},
  {name: 'Keyframe Quarterly', font: 'font-serif'},
  {name: 'TOON/DAILY', font: 'font-mono tracking-[0.04em]'},
  {name: 'Squash & Stretch', font: 'font-display font-medium italic'},
];

/**
 * Every expression is registered to the same 2:3 bust framing, padded to a
 * square, so they swap in place. A file that fails to load falls back to the base face
 * (a missing grab face falls back to g_grimace).
 */
export const faces = {
  base: {src: '/faces/base.webp', mood: 'chill'},
  l_left: {src: '/faces/l_left.webp', mood: 'watching you'},
  l_right: {src: '/faces/l_right.webp', mood: 'watching you'},
  x_cross: {src: '/faces/x_cross.webp', mood: 'suspicious'},
  x_tongue: {src: '/faces/x_tongue.webp', mood: 'goofy'},
  x_shock: {src: '/faces/x_shock.webp', mood: 'startled'},
  x_laugh: {src: '/faces/x_laugh.webp', mood: 'cackling'},
  x_skeptic: {src: '/faces/x_skeptic.webp', mood: 'unconvinced'},
  x_whistle: {src: '/faces/x_whistle.webp', mood: 'innocent'},
  x_smug: {src: '/faces/x_smug.webp', mood: 'smug'},
  x_dizzy: {src: '/faces/x_dizzy.webp', mood: 'seeing stars'},
  g_grimace: {src: '/faces/g_grimace.webp', mood: 'being squeezed'},
  g_ouch: {src: '/faces/g_ouch.webp', mood: 'OW'},
  g_squish: {src: '/faces/g_squish.webp', mood: 'pinched'},
} as const;

export type FaceKey = keyof typeof faces;

/** Faces dealt at random when a stretch is let go. */
export const releaseFaces: FaceKey[] = ['x_tongue', 'x_laugh', 'x_skeptic', 'x_whistle', 'x_smug', 'x_cross'];

/**
 * Landmarks in image UV (0–1, v from the top) measured on the prepared faces
 * (2:3 busts padded to square, so the sweater spans u 0.167–0.833 and meets
 * the frame edge from v 0.845 down). The disc is drawn in the same space and
 * sized so its arc clips the shoulders before they reach those edges.
 */
export const rig = {
  disc: {x: 0.5, y: 0.58, r: 0.41},
  nose: {x: 0.505, y: 0.505, r: 0.04},
  cheeks: [
    {x: 0.385, y: 0.53},
    {x: 0.625, y: 0.53},
  ],
  face: {x: 0.5, y: 0.51, rx: 0.175, ry: 0.23},
  hairLine: 0.26,
  /** |u − 0.5| beyond which a grab above the jaw is the ears / side hair. */
  sides: 0.19,
};
```
