# NAÏADE — stylesheet and content source

Verbatim source for the global stylesheet and the brand, product and price copy. Open when building NAÏADE, or first when rebranding — palette and type live in `src/index.css`, brand, products and prices in `src/content.ts`. Write each file out unchanged at the path in its heading.

## File: `src/index.css`

```css
@import 'tailwindcss';

/* Colours sampled from the renders: the Paraíba stone, the aqua pool light,
   the bone of the product backdrop. Everything else stays near-black. */
@theme {
  --color-ink: #060809;
  --color-ink-2: #0d1112;
  --color-ink-3: #161b1d;
  --color-bone: #ece8e2;
  --color-bone-2: #e3ded7;
  --color-stone: #d6d1cb;
  --color-mist: #8d9696;
  --color-graphite: #2a2f31;
  --color-paraiba: #2bf0ee;
  --color-paraiba-deep: #07b9cf;
  --color-pool: #9ff2f6;

  --font-display: 'Bodoni Moda', 'Didot', 'Bodoni 72', serif;
  --font-sans: 'Albert Sans', ui-sans-serif, system-ui, sans-serif;
  --font-mono: 'Martian Mono', ui-monospace, monospace;

  --text-micro: 0.625rem;
  --text-micro--line-height: 1.5;
  --text-micro--letter-spacing: 0.14em;

  --ease-silk: cubic-bezier(0.2, 0.7, 0.1, 1);
  --ease-drawer: cubic-bezier(0.7, 0, 0.2, 1);
}

/* Lenis */
html.lenis,
html.lenis body {
  height: auto;
}
.lenis.lenis-smooth {
  scroll-behavior: auto !important;
}
.lenis.lenis-smooth [data-lenis-prevent] {
  overscroll-behavior: contain;
}
.lenis.lenis-stopped {
  overflow: hidden;
}

html {
  background: var(--color-ink);
  color: var(--color-bone);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-rendering: optimizeLegibility;
}
body {
  background: var(--color-ink);
  font-family: var(--font-sans);
  overflow-x: clip;
}
::selection {
  background: var(--color-paraiba);
  color: var(--color-ink);
}

/* Bodoni at display sizes: high optical size, tight, swashy italics. */
.display {
  font-family: var(--font-display);
  font-variation-settings: 'opsz' 96;
  font-weight: 400;
  letter-spacing: -0.02em;
  line-height: 0.86;
}
.display em,
.display .it {
  font-style: italic;
  letter-spacing: -0.035em;
}
.label {
  font-family: var(--font-mono);
  font-size: var(--text-micro);
  letter-spacing: 0.14em;
  text-transform: uppercase;
  font-weight: 300;
}

/* One-shot entrances */
[data-reveal] {
  opacity: 0;
  transform: translate3d(0, 28px, 0);
  filter: blur(8px);
  transition:
    opacity 1.1s var(--ease-silk),
    transform 1.1s var(--ease-silk),
    filter 1.1s var(--ease-silk);
  transition-delay: var(--d, 0ms);
}
[data-reveal].is-in {
  opacity: 1;
  transform: none;
  filter: blur(0);
}

/* Projected-film grain */
.grain {
  position: fixed;
  inset: -50%;
  z-index: 60;
  pointer-events: none;
  opacity: 0.07;
  background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='180' height='180'><filter id='n'><feTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='2' stitchTiles='stitch'/><feColorMatrix values='0 0 0 0 1  0 0 0 0 1  0 0 0 0 1  0 0 0 0.9 0'/></filter><rect width='100%' height='100%' filter='url(%23n)'/></svg>");
  animation: grain 0.6s steps(3) infinite;
}
@keyframes grain {
  0% { transform: translate3d(0, 0, 0); }
  33% { transform: translate3d(-3%, 2%, 0); }
  66% { transform: translate3d(2%, -3%, 0); }
  100% { transform: translate3d(0, 0, 0); }
}

/* Paraíba glint that sweeps across buttons and the wordmark */
@keyframes glint {
  0% { transform: translateX(-120%) skewX(-18deg); }
  60%, 100% { transform: translateX(320%) skewX(-18deg); }
}
.glint {
  position: relative;
  overflow: hidden;
}
.glint::after {
  content: '';
  position: absolute;
  inset: 0 auto 0 0;
  width: 35%;
  background: linear-gradient(90deg, transparent, rgb(43 240 238 / 0.35), transparent);
  transform: translateX(-120%) skewX(-18deg);
  pointer-events: none;
}
.glint:hover::after {
  animation: glint 1.2s var(--ease-silk);
}

@keyframes bump {
  0% { transform: scale(1); }
  35% { transform: scale(1.45); }
  100% { transform: scale(1); }
}
.bump {
  animation: bump 0.6s var(--ease-silk);
}

@keyframes loader-line {
  from { transform: scaleX(0); }
}

@media (prefers-reduced-motion: reduce) {
  .grain { animation: none; }
  [data-reveal] { transition: none; opacity: 1; transform: none; filter: none; }
}
```

## File: `src/content.ts`

```ts
/**
 * All copy lives here. NAÏADE is a placeholder concept brand for this demo —
 * the pieces, prices and specs are invented.
 */

export const brand = {
  name: 'NAÏADE',
  collection: 'The Deep End',
  tagline: 'Fine jewellery for after hours',
};

export const nav = ['Collections', 'Atelier', 'The Deep End', 'Journal'];

export const hero = {
  // Headline lines: roman parts render as capitals, italic parts stay lower-case.
  headline: [
    [{t: 'Born', i: true}, {t: ' in'}],
    [{t: 'still water.'}],
    [{t: 'Worn '}, {t: 'after', i: true}, {t: ' dark.'}],
  ],
  line: 'Pear-cut Paraíba tourmaline, set in 18K white gold.',
};

export type Product = {
  id: string;
  index: string;
  eyebrow: string;
  name: [string, string];
  material: string;
  description: string;
  image: string;
  specs: [label: string, value: string][];
  price: number;
};

const media = (f: string) => `${import.meta.env.BASE_URL}media/${f}`;

export const products: Product[] = [
  {
    id: 'undertow-drops',
    index: '01',
    eyebrow: 'Fine earrings',
    name: ['Undertow', 'Drops'],
    material: '18K white gold & Paraíba tourmaline',
    description:
      'A pair of pear-cut Paraíba drops hung from round brilliant studs on a hidden articulated link, so they move a half-beat after you do.',
    image: media('earrings.webp'),
    specs: [
      ['Paraíba', '2 × 2.05 ct'],
      ['Diamonds', '0.42 ct, D–F'],
      ['Drop', '28 mm'],
    ],
    price: 12400,
  },
  {
    id: 'deep-end-pendant',
    index: '02',
    eyebrow: 'Pendant necklace',
    name: ['Deep End', 'Pendant'],
    material: '18K white gold & Paraíba tourmaline',
    description:
      'One 3.1 ct pear in a four-claw basket, a single diamond at the bail and a chain fine enough to disappear against the skin.',
    image: media('pendant.webp'),
    specs: [
      ['Paraíba', '3.10 ct'],
      ['Chain', '42 + 3 cm'],
      ['Metal', '18K white gold'],
    ],
    price: 9600,
  },
  {
    id: 'night-swim-ring',
    index: '03',
    eyebrow: 'Cocktail ring',
    name: ['Night Swim', 'Ring'],
    material: '18K white gold, Paraíba & pavé halo',
    description:
      'A pear-cut Paraíba ringed in a halo of hand-set micro-pavé, raised on a slim knife-edge band that sits flush with the finger beside it.',
    image: media('ring.webp'),
    specs: [
      ['Paraíba', '3.40 ct'],
      ['Halo', '28 × 0.01 ct'],
      ['Band', '1.8 mm'],
    ],
    price: 16200,
  },
];

export const outro = {
  line1: 'Three pieces.',
  line2: ['One ', 'night swim.'],
};

export const closing = {
  eyebrow: 'The complete set',
  title: ['Take the whole', 'deep end'],
  body: 'Earrings, pendant and ring, cut from stones of the same parcel so their colour matches under any light. Delivered in one case, hand-finished in our atelier.',
  setNote: 'Set of three',
};

export const footer = {
  columns: [
    ['Shop', ['The Deep End', 'Earrings', 'Necklaces', 'Rings']],
    ['Atelier', ['Our stones', 'Bespoke', 'Care & repairs', 'Book a viewing']],
    ['House', ['Journal', 'Stockists', 'Contact', 'Careers']],
  ] as [string, string[]][],
  concept: 'NAÏADE is a concept brand made for a design study. Pieces, prices and imagery are fictional.',
};

export const formatPrice = (n: number) =>
  new Intl.NumberFormat('en-US', {style: 'currency', currency: 'USD', maximumFractionDigits: 0}).format(n);
```
