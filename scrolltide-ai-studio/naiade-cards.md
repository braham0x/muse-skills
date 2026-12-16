# NAÏADE — product card, hero, outro and rail source

Verbatim source for the pieces the Stage drives. Open when building NAÏADE, or when changing the product card, hero type, outro lines or chapter rail. Write each file out unchanged at the path in its heading.

## File: `src/components/ProductCard.tsx`

```tsx
import {useState, type Ref} from 'react';
import {brand, formatPrice, products, type Product} from '../content';
import {bagStore} from '../lib/bag';

type Props = {product: Product; side: 'left' | 'right'; ref?: Ref<HTMLElement>};

/**
 * The add-to-cart card that slides in once the camera has landed on a piece.
 * Desktop: a full-height ivory panel from the left or right edge (the Stage
 * narrows the film so the jewel stays in view). Phones: a bottom sheet.
 * The Stage drives `transform` and the `[data-k]` stagger directly.
 */
export function ProductCard({product, side, ref}: Props) {
  const [qty, setQty] = useState(1);
  const [added, setAdded] = useState(false);

  const add = () => {
    bagStore.add(product.id, qty);
    bagStore.flash(product.id);
    setAdded(true);
    window.setTimeout(() => setAdded(false), 2400);
  };

  return (
    <aside
      ref={ref}
      aria-label={`${product.name.join(' ')} — add to bag`}
      style={{visibility: 'hidden'}}
      className={`absolute z-30 flex flex-col bg-bone text-ink will-change-transform
        max-md:inset-x-0 max-md:bottom-0 max-md:h-[68svh] max-md:rounded-t-[26px] max-md:px-5 max-md:pt-5 max-md:pb-5
        md:inset-y-0 md:w-[clamp(420px,41vw,640px)] md:px-[clamp(28px,3vw,52px)] md:pt-24 md:pb-[clamp(20px,3vh,36px)]
        ${side === 'left' ? 'md:left-0' : 'md:right-0'}`}
    >
      <div data-k className="label flex items-center justify-between text-ink/45">
        <span>
          N°{product.index} <span className="text-ink/25">/ 0{products.length}</span>
        </span>
        <span>{brand.collection}</span>
      </div>

      <div className="mt-[clamp(10px,2.4vh,26px)] max-md:flex max-md:items-end max-md:gap-4">
        <div className="min-w-0 flex-1">
          <p data-k className="label text-paraiba-deep">
            {product.eyebrow}
          </p>
          <h3 data-k className="display mt-2 text-[clamp(40px,4.3vw,78px)] max-md:text-[40px]">
            {product.name[0]} <em>{product.name[1]}</em>
          </h3>
          <p data-k className="mt-2 text-[13px] font-medium text-ink/70">
            {product.material}
          </p>
        </div>
      </div>

      <p data-k className="mt-3 max-w-[46ch] text-[13px] leading-[1.55] text-ink/55 max-md:line-clamp-2 max-md:text-[12.5px]">
        {product.description}
      </p>

      <figure
        data-k
        className="relative mt-[clamp(12px,2.4vh,24px)] min-h-0 flex-1 overflow-hidden rounded-[22px] bg-[radial-gradient(70%_70%_at_50%_45%,#e2ded9,#cbc6c1)]"
      >
        <img
          src={product.image}
          alt={`${product.name.join(' ')}, ${product.material}`}
          className="absolute inset-0 m-auto h-full w-full object-contain [mask-image:radial-gradient(closest-side,black_72%,transparent)]"
        />
        <figcaption className="label absolute bottom-3 left-4 text-ink/40">Paraíba · Brazil</figcaption>
        <span className="label absolute top-3 right-4 text-ink/40">{product.index}</span>
      </figure>

      <dl data-k className="mt-4 grid grid-cols-3 gap-3 border-t border-ink/10 pt-3">
        {product.specs.map(([k, v]) => (
          <div key={k}>
            <dt className="label text-ink/40">{k}</dt>
            <dd className="mt-1 text-[12.5px] font-medium">{v}</dd>
          </div>
        ))}
      </dl>

      <div data-k className="mt-4 flex items-center gap-3">
        <button
          type="button"
          onClick={add}
          className="glint label h-12 flex-1 rounded-full bg-ink px-5 text-bone transition-colors duration-500 hover:bg-graphite"
        >
          <span className="relative z-10 inline-flex items-center gap-2">
            {added ? (
              <>
                <span className="inline-block size-1.5 rounded-full bg-paraiba" /> Added to bag
              </>
            ) : (
              'Add to bag'
            )}
          </span>
        </button>
        <div className="label flex h-12 items-center rounded-full border border-ink/15 text-ink/70">
          <button type="button" aria-label="Decrease quantity" className="h-full px-3.5" onClick={() => setQty((q) => Math.max(1, q - 1))}>
            −
          </button>
          <span className="w-4 text-center tabular-nums" aria-live="polite">
            {qty}
          </span>
          <button type="button" aria-label="Increase quantity" className="h-full px-3.5" onClick={() => setQty((q) => Math.min(9, q + 1))}>
            +
          </button>
        </div>
        <p className="display ml-1 text-[clamp(26px,2.2vw,36px)] whitespace-nowrap">{formatPrice(product.price * qty)}</p>
      </div>
    </aside>
  );
}
```

## File: `src/components/HeroCopy.tsx`

```tsx
import {type Ref} from 'react';
import {formatPrice, hero, products} from '../content';

/**
 * The hero frame's type, kept minimal: a two-line Bodoni headline and one
 * readable line bottom left, a compact teaser for the ring bottom right.
 * A soft shadow sits under the type so it reads over the film.
 * Every `[data-out]` node is blurred away by the Stage as the camera moves.
 */
export function HeroCopy({ref}: {ref?: Ref<HTMLDivElement>}) {
  const ring = products[2];
  return (
    <div ref={ref} className="pointer-events-none absolute inset-0 z-10">
      <div
        data-out
        aria-hidden
        className="absolute inset-0 bg-[radial-gradient(60%_70%_at_0%_20%,rgb(6_8_9/0.7),transparent_70%),radial-gradient(45%_35%_at_0%_100%,rgb(6_8_9/0.65),transparent_75%)]"
      />

      {/* Headline in the dark space under the logo */}
      <div className="absolute inset-x-0 top-0 mx-auto max-w-[1680px] px-5 pt-[clamp(124px,20vh,210px)] md:px-10">
        <h1 className="display text-paraiba max-md:text-[clamp(36px,9.6vw,56px)] md:text-[clamp(48px,4vw,84px)]">
          {hero.headline.map((line, li) => (
            <span key={li} data-out className="block">
              {line.map((part, pi) =>
                part.i ? (
                  <em key={pi} className="pr-[0.04em]">
                    {part.t}
                  </em>
                ) : (
                  <span key={pi} className="uppercase">
                    {part.t}
                  </span>
                ),
              )}
            </span>
          ))}
        </h1>
      </div>

      <div className="relative mx-auto flex h-full max-w-[1680px] items-end justify-between gap-10 px-5 pb-8 md:px-10 md:pb-12">
        <p data-out className="max-w-[30ch] text-[14px] leading-[1.5] text-bone/80 md:text-[15px]">
          {hero.line}
        </p>
        {/* Compact teaser for the ring on her hand */}
        <div data-out className="flex shrink-0 items-center gap-4 max-md:hidden">
          <div className="text-right">
            <p className="label text-bone/55">N°{ring.index}</p>
            <p className="mt-1.5 text-[14px] font-medium text-bone">{ring.name.join(' ')}</p>
            <p className="display mt-1 text-[22px] text-bone">{formatPrice(ring.price)}</p>
          </div>
          <div className="size-[104px] overflow-hidden rounded-[22px] bg-[#cfcac5] shadow-[0_24px_60px_-18px_rgb(43_240_238/0.3)]">
            <img src={ring.image} alt="" className="h-full w-full scale-[1.3] object-cover" />
          </div>
        </div>
      </div>
    </div>
  );
}
```

## File: `src/components/Outro.tsx`

```tsx
import {type Ref} from 'react';
import {outro} from '../content';

/** The last line, over the rewound wide shot. Lines rise out of masks (driven by the Stage). */
export function Outro({ref}: {ref?: Ref<HTMLDivElement>}) {
  return (
    <div
      ref={ref}
      style={{visibility: 'hidden'}}
      className="pointer-events-none absolute inset-0 z-20 grid place-items-center px-5 text-center"
    >
      <p className="display text-[clamp(52px,10.5vw,190px)]">
        <span className="block overflow-hidden pb-[0.08em]">
          <span data-line className="block uppercase text-bone [transform:translate3d(0,110%,0)]">
            {outro.line1}
          </span>
        </span>
        <span className="block overflow-hidden pb-[0.12em]">
          <span data-line className="block text-paraiba [transform:translate3d(0,110%,0)]">
            <em>{outro.line2[0]}</em>
            <span className="uppercase">{outro.line2[1]}</span>
          </span>
        </span>
      </p>
    </div>
  );
}
```

## File: `src/components/ChapterRail.tsx`

```tsx
import {type Ref} from 'react';
import {products} from '../content';

/**
 * A thin vertical rail on the right edge: one tick per piece, the current one
 * lit with its name, and a Paraíba line filling as the camera travels down.
 * `--fill` and `[data-on]` are written by the Stage.
 */
export function ChapterRail({ref}: {ref?: Ref<HTMLDivElement>}) {
  return (
    <div
      ref={ref}
      aria-hidden
      style={{opacity: 0}}
      className="pointer-events-none absolute top-1/2 right-6 z-20 -translate-y-1/2 transition-opacity duration-700 max-md:hidden"
    >
      <div className="relative flex h-[38vh] flex-col justify-between pr-4">
        <span className="absolute top-0 right-0 h-full w-px bg-bone/15" />
        <span className="absolute top-0 right-0 h-full w-px origin-top bg-paraiba [transform:scaleY(var(--fill,0))]" />
        {products.map((p) => (
          <div key={p.id} data-ch className="group flex items-center justify-end gap-3">
            <span className="label translate-x-2 text-bone opacity-0 transition-all duration-700 ease-silk group-data-[on]:translate-x-0 group-data-[on]:opacity-100">
              {p.name.join(' ')}
            </span>
            <span className="label text-bone/35 transition-colors duration-500 group-data-[on]:text-paraiba">{p.index}</span>
            <span className="absolute right-0 h-px w-2 bg-bone/40 transition-all duration-500 group-data-[on]:w-4 group-data-[on]:bg-paraiba" />
          </div>
        ))}
      </div>
    </div>
  );
}
```
