# React Best Practices

**Version 1.0.0** · Vercel Engineering · January 2026

66 rules in 8 categories, ordered by impact, for agents maintaining,
generating, or refactoring React/Next.js code. This is the condensed index;
full explanations and incorrect/correct examples live in the
`rules/<prefix>-<slug>.md` file named at the end of each bullet — open it with
`muse.read` before applying a rule you are unsure about. `SKILL.md` here is
the entry point and authority; this file is supplementary and overrides no
repository-root `AGENTS.md`.

With [React Compiler](https://react.dev/learn/react-compiler) enabled, manual
`memo()`/`useMemo()`/JSX hoisting is unnecessary — it memoizes and hoists
automatically. Functional `setState` still applies.

## 1. Eliminating Waterfalls — CRITICAL

Each sequential `await` adds full network latency — the #1 killer.

- **Defer await until needed** (HIGH) — move `await` into the branch that uses
  it; check cheap early-return conditions (e.g. resource exists) before
  expensive fetches (e.g. permissions). Best when the skipped branch is common.
  `rules/async-defer-await.md`
- **Dependency-based parallelization** (CRITICAL, 2–10×) — for partial
  dependencies use `better-all` so each task starts at the earliest possible
  moment; without a dependency, chain promises (`userPromise.then(...)`) and
  `Promise.all()` them at the end. `rules/async-dependencies.md`
- **Prevent waterfall chains in API routes** (CRITICAL, 2–10×) — in route
  handlers and Server Actions, start independent operations immediately and
  await late, even if a later operation needs an earlier result.
  `rules/async-api-routes.md`
- **Promise.all() for independent operations** (CRITICAL, 2–10×) — no
  interdependencies means concurrent execution: 1 round trip, not 3.
  `rules/async-parallel.md`
- **Strategic Suspense boundaries** (HIGH) — push the await into a child under
  `<Suspense>` so layout paints immediately; a parent-started promise can be
  shared by children via `use()` (one fetch). Avoid for layout-critical or
  SEO-critical above-the-fold data and small fast queries; faster paint trades
  against layout shift.
  `rules/async-suspense-boundaries.md`

## 2. Bundle Size Optimization — CRITICAL

- **Avoid barrel file imports** (CRITICAL, 200–800ms) — barrels can re-export
  10,000 modules; tree-shaking doesn't help for external libraries. On Next.js
  13.5+ keep standard imports (`optimizePackageImports` transforms them,
  preserving types). Elsewhere import directly (`@mui/material/Button`), but
  check deep paths ship types — `lucide-react/dist/...` is implicit `any` and
  fails under `strict`. Affected: `lucide-react`, `@mui/*`,
  `@tabler/icons-react`, `react-icons`, `@headlessui/react`,
  `@radix-ui/react-*`, `lodash`, `ramda`, `date-fns`, `rxjs`, `react-use`.
  `rules/bundle-barrel-imports.md`
- **Conditional module loading** (HIGH) — `import()` large data/modules only
  when the feature activates; guard with `typeof window !== 'undefined'` to
  keep it out of the SSR bundle. `rules/bundle-conditional.md`
- **Defer non-critical third-party libraries** (MEDIUM) — analytics, logging,
  error tracking load after hydration via `next/dynamic` with `ssr: false`.
  `rules/bundle-defer-third-party.md`
- **Dynamic imports for heavy components** (CRITICAL) — lazy-load components
  not needed on initial render (e.g. Monaco, ~300KB) with `next/dynamic`.
  `rules/bundle-dynamic-imports.md`
- **Preload based on user intent** (MEDIUM) — preload heavy bundles on
  hover/focus or when a feature flag enables them; same `typeof window` guard.
  `rules/bundle-preload.md`

## 3. Server-Side Performance — HIGH

- **Authenticate Server Actions like API routes** (CRITICAL) — `"use server"`
  functions are public endpoints. Verify authentication, authorization, and
  input validation (e.g. zod) inside each action; never rely solely on
  middleware, layout guards, or page checks. `rules/server-auth-actions.md`
- **Avoid duplicate serialization in RSC props** (LOW) — serialization dedupes
  by reference, not value: `usernames` plus `usernames.toSorted()` sends a
  primitive array twice in full (object arrays duplicate only structure). Send
  once, transform in the client — unless the transform is expensive or the
  client doesn't need the original. `rules/server-dedup-props.md`
- **Cross-request LRU caching** (HIGH) — `React.cache()` is per-request; use
  an LRU cache (`lru-cache`, max 1000, 5-min TTL) across sequential requests.
  Best on Vercel Fluid Compute (shared instance); traditional serverless is
  isolated per invocation, so consider Redis.
  `rules/server-cache-lru.md`
- **Hoist static I/O to module level** (HIGH) — fonts, logos, config, email
  templates: start the fetch/read once at module import, await the promise per
  request. Not for per-request/user-varying assets, files that change at
  runtime (use TTL caching), very large files, or sensitive data. Same Fluid
  Compute / cold-start considerations as LRU caching.
  `rules/server-hoist-static-io.md`
- **Minimize serialization at RSC boundaries** (HIGH) — every prop crossing to
  a client component is serialized into the HTML/RSC payload. Pass only the
  fields the client uses (`name`, not the 50-field `user`).
  `rules/server-serialization.md`
- **Parallel data fetching with component composition** (CRITICAL) — RSCs in a
  tree execute sequentially; a parent that awaits before rendering a child
  blocks the child's fetch. Make parent and child siblings (or pass the child
  via `children`) so both fetch simultaneously.
  `rules/server-parallel-fetching.md`
- **Parallel nested data fetching** (CRITICAL) — chain each item's dependent
  fetch inside its own promise (`ids.map(id => getChat(id).then(c =>
  getUser(c.author)))`) so one slow item doesn't block the other 99.
  `rules/server-parallel-nested-fetching.md`
- **Per-request deduplication with React.cache()** (MEDIUM) — dedupe auth and
  DB queries within a request. Cache hits use `Object.is` on arguments, so
  inline object arguments always miss; pass primitives or the same reference.
  Next.js already memoizes `fetch` per request — `cache()` is for DB queries,
  heavy computation, auth, and filesystem work. `rules/server-cache-react.md`
- **Use after() for non-blocking operations** (MEDIUM) — schedule logging,
  analytics, notifications, cache invalidation, cleanup with `after()` from
  `next/server` so they run after the response. Runs even if the response
  fails or redirects; works in Server Actions, Route Handlers, and Server
  Components. `rules/server-after-nonblocking.md`

## 4. Client-Side Data Fetching — MEDIUM-HIGH

- **Deduplicate global event listeners** (LOW) — share one global listener
  across hook instances (e.g. via `useSWRSubscription` plus a module-level
  `Map` of callbacks per key) instead of N listeners for N instances.
  `rules/client-event-listeners.md`
- **Passive event listeners for scrolling** (MEDIUM) — `{ passive: true }` on
  touch/wheel listeners that don't call `preventDefault()` (tracking,
  logging); omit it for custom swipe/zoom that needs `preventDefault()`.
  `rules/client-passive-event-listeners.md`
- **SWR for automatic deduplication** (MEDIUM-HIGH) — `useSWR` dedupes,
  caches, and revalidates across instances; immutable variant for static data,
  `useSWRMutation` for mutations. `rules/client-swr-dedup.md`
- **Version and minimize localStorage data** (MEDIUM) — version-prefix keys
  (`userConfig:v2`), only needed fields (never tokens/PII), explicit migration,
  always try-catch get/set (throws in incognito, on quota, when disabled).
  `rules/client-localstorage-schema.md`

## 5. Re-render Optimization — MEDIUM

- **Calculate derived state during rendering** (MEDIUM) — if a value derives
  from props/state, compute it in render; don't store it in state and sync via
  effect (extra renders, state drift). Prefer derived values or keyed resets
  over effects responding to prop changes.
  `rules/rerender-derived-state-no-effect.md`
- **Defer state reads to usage point** (MEDIUM) — don't subscribe to dynamic
  state (`useSearchParams`, localStorage) only read inside callbacks; read on
  demand (`new URLSearchParams(window.location.search)`).
  `rules/rerender-defer-reads.md`
- **No useMemo for simple primitive expressions** (LOW-MEDIUM) — hook call plus
  dependency comparison costs more than a few logical/arithmetic operators
  producing a boolean/number/string. `rules/rerender-simple-expression-in-memo.md`
- **Don't define components inside components** (HIGH) — new type every render
  = full remount, state/DOM destroyed. Pass props instead of closing over
  parent variables. Symptoms: focus loss per keystroke, restarting animations,
  effect re-runs, scroll resets. `rules/rerender-no-inline-components.md`
- **Hoist default non-primitive props of memoized components** (MEDIUM) — a
  default `onClick = () => {}` (or `[]`/`{}`) is a new reference each render
  and breaks `memo()`; extract it to a module constant (`const NOOP = () => {}`).
  `rules/rerender-memo-with-default-value.md`
- **Extract to memoized components** (MEDIUM) — move expensive work into a
  `memo()` child so a parent's early return (e.g. loading skeleton) skips it
  entirely instead of computing it before the return. `rules/rerender-memo.md`
- **Narrow effect dependencies** (LOW) — depend on primitives (`user.id`), not
  objects (`user`); compute derived booleans outside the effect so it runs on
  the transition (`isMobile`), not every width change.
  `rules/rerender-dependencies.md`
- **Interaction logic in event handlers** (MEDIUM) — a side effect triggered
  by submit/click/drag belongs in that handler, not modeled as state + effect
  (re-runs on unrelated changes, can duplicate the action).
  `rules/rerender-move-effect-to-event.md`
- **Split combined hook computations** (MEDIUM) — independent tasks with
  different dependencies get separate `useMemo`/`useEffect` hooks, so changing
  `sortOrder` doesn't recompute filtering. `rules/rerender-split-combined-hooks.md`
- **Subscribe to derived state** (MEDIUM) — subscribe to the boolean
  (`useMediaQuery('(max-width: 767px)')`), not the continuous value
  (`useWindowWidth()` re-rendering per pixel). `rules/rerender-derived-state.md`
- **Functional setState updates** (MEDIUM) — next state depends on current?
  Use `setItems(curr => [...curr, ...newItems])`: stable callbacks, no stale
  closures. Direct updates fine for static/prop-derived values.
  `rules/rerender-functional-setstate.md`
- **Lazy state initialization** (MEDIUM) — pass a function to `useState` for
  expensive initial values (localStorage parse, index building, DOM reads);
  otherwise the initializer runs on every render. Unnecessary for primitives,
  prop references, cheap literals. `rules/rerender-lazy-state-init.md`
- **Transitions for non-urgent updates** (MEDIUM) — wrap frequent non-urgent
  updates (e.g. scroll position) in `startTransition` to keep the UI
  responsive. `rules/rerender-transitions.md`
- **useDeferredValue for expensive derived renders** (MEDIUM) — defer the
  query behind search/filtering so input stays snappy; show staleness
  (`query !== deferredQuery`, e.g. reduced opacity). The expensive computation
  must be in `useMemo` keyed on the deferred value, or it still runs every
  render. `rules/rerender-use-deferred-value.md`
- **useRef for transient values** (MEDIUM) — frequently changing values that
  shouldn't re-render (mouse tracking, intervals, transient flags) go in a
  ref, updating the DOM directly if needed; state is for UI.
  `rules/rerender-use-ref-transient-values.md`

## 6. Rendering Performance — MEDIUM

- **Animate SVG wrapper, not the SVG element** (LOW) — many browsers don't
  hardware-accelerate CSS animations on SVG elements; wrap in a `<div>` and
  animate that (all transforms/transitions). `rules/rendering-animate-svg-wrapper.md`
- **CSS content-visibility for long lists** (HIGH) — `content-visibility:
  auto` with `contain-intrinsic-size` defers off-screen layout/paint (~10×
  faster initial render at 1000 items). `rules/rendering-content-visibility.md`
- **Hoist static JSX elements** (LOW) — extract static JSX (especially large
  SVG nodes) to module scope instead of recreating it per render.
  `rules/rendering-hoist-jsx.md`
- **Optimize SVG precision** (LOW) — ~1 decimal place is usually enough
  (depends on viewBox); automate with `npx svgo --precision=1 --multipass`.
  `rules/rendering-svg-precision.md`
- **Prevent hydration mismatch without flickering** (MEDIUM) — for
  client-only data (theme, preferences, auth state), inject a synchronous
  inline script that sets the DOM before hydration; reading localStorage in
  render breaks SSR, and fixing it in `useEffect` flashes the default.
  `rules/rendering-hydration-no-flicker.md`
- **Suppress expected hydration mismatches** (LOW-MEDIUM) —
  `suppressHydrationWarning` only for values intentionally different on server
  vs client (dates, locale/timezone, random IDs); never to hide real bugs, and
  don't overuse it. `rules/rendering-hydration-suppress-warning.md`
- **Activity component for show/hide** (MEDIUM) — `<Activity mode={isOpen ?
  'visible' : 'hidden'}>` preserves state/DOM of expensive components that
  toggle frequently. `rules/rendering-activity.md`
- **defer/async on script tags** (HIGH) — bare scripts block parsing. `defer`:
  ordered, after parsing (DOM/script dependencies). `async`: when ready, no
  order (analytics). Next.js: prefer `next/script` `strategy`.
  `rules/rendering-script-defer-async.md`
- **Explicit conditional rendering** (LOW) — use ternary (`count > 0 ? … :
  null`), not `&&`, when the condition can be `0`/`NaN` (which render as text).
  `rules/rendering-conditional-render.md`
- **React DOM resource hints** (HIGH) — `prefetchDNS` (resolve a domain you'll
  use later), `preconnect` (DNS+TCP+TLS to an API/CDN you'll fetch from now),
  `preload` (critical font/style/script/image), `preloadModule` (JS for likely
  next navigation), `preinit` / `preinitModule` (fetch and evaluate early).
  Especially useful in server components. `rules/rendering-resource-hints.md`
- **useTransition over manual loading states** (LOW) — built-in `isPending`
  instead of hand-managed `isLoading`; resets correctly on throw, new
  transitions interrupt pending ones. `rules/rendering-usetransition-loading.md`

## 7. JavaScript Performance — LOW-MEDIUM

- **Avoid layout thrashing** (MEDIUM) — never interleave style writes with
  layout reads (`offsetWidth`, `getBoundingClientRect()`, `getComputedStyle()`);
  each read forces synchronous reflow. Batch writes, then read once; prefer
  toggling CSS classes over inline styles. `rules/js-batch-dom-css.md`
- **Index maps for repeated lookups** (LOW-MEDIUM) — repeated `.find()` by key
  becomes a `Map` built once (1000×1000: 1M ops → 2K). `rules/js-index-maps.md`
- **Cache property access in loops** (LOW-MEDIUM) — hoist
  `obj.config.settings.value` and `arr.length` out of hot loops.
  `rules/js-cache-property-access.md`
- **Cache repeated function calls** (MEDIUM) — module-level `Map` memo for
  pure functions called repeatedly with same inputs (e.g. `slugify`); a Map,
  not a hook, so utilities/handlers can use it too.
  `rules/js-cache-function-results.md`
- **Cache storage API calls** (LOW-MEDIUM) — `localStorage`/`sessionStorage`/
  `document.cookie` reads are synchronous and expensive; cache in a module
  `Map` (keep writes in sync, parse cookies once). Invalidate on external
  change: `storage` event per key, clear on `visibilitychange` to visible.
  `rules/js-cache-storage.md`
- **Combine multiple array iterations** (LOW-MEDIUM) — one loop instead of
  several `.filter()`/`.map()` passes when partitioning into groups.
  `rules/js-combine-iterations.md`
- **requestIdleCallback for non-critical work** (MEDIUM) — analytics, saving
  state, prefetching, lazy init. `{ timeout }` for deadlines, chunk by
  `deadline.timeRemaining()`, fall back to `setTimeout(cb, 1)`. Not for actions
  needing immediate feedback.
  `rules/js-request-idle-callback.md`
- **Early length check for array comparisons** (MEDIUM-HIGH) — if lengths
  differ, arrays can't be equal; check before sorting/joining/deep-comparing,
  and compare element-wise with early exit using `toSorted()` (no mutation).
  `rules/js-length-check-first.md`
- **Early return from functions** (LOW-MEDIUM) — return once the result is
  known instead of scanning everything with flags.
  `rules/js-early-exit.md`
- **Hoist RegExp creation** (LOW-MEDIUM) — module scope for static patterns,
  `useMemo` for query-derived ones (escape the query first). Beware: global
  regexes have mutable `lastIndex`, so a shared `/foo/g` alternates
  true/false on repeated `.test()`. `rules/js-hoist-regexp.md`
- **flatMap to map and filter in one pass** (LOW-MEDIUM) — replaces
  `.map(...).filter(Boolean)` and its intermediate array:
  `users.flatMap(u => u.isActive ? [u.name] : [])`. `rules/js-flatmap-filter.md`
- **Loop for min/max instead of sort** (LOW) — single O(n) pass, no copy, no
  O(n log n) sort. `Math.min(...arr)` is fine for small arrays but spread
  throws on very large ones (~124k in Chrome 143, ~638k in Safari 18).
  `rules/js-min-max-loop.md`
- **Set/Map for O(1) lookups** (LOW-MEDIUM) — convert arrays used for repeated
  membership checks (`includes` in a filter) to a `Set`.
  `rules/js-set-map-lookups.md`
- **toSorted() instead of sort()** (MEDIUM-HIGH) — `.sort()` mutates props/state
  in place, breaking React's immutability model and causing stale-closure
  bugs. `.toSorted()` is in Chrome 110+, Safari 16+, Firefox 115+, Node 20+;
  fallback `[...items].sort(...)`. Siblings: `.toReversed()`, `.toSpliced()`,
  `.with()`. `rules/js-tosorted-immutable.md`

## 8. Advanced Patterns — LOW

- **Initialize app once, not per mount** (LOW-MEDIUM) — app-wide init in a
  component's `useEffect([])` re-runs on remount (twice in dev); use a
  module-level `didInit` guard or top-level init in the entry module.
  `rules/advanced-init-once.md`
- **Store event handlers in refs** (LOW) — keep the latest callback in a ref
  (updated in an effect) and subscribe once, instead of re-subscribing whenever
  the handler identity changes. On latest React, `useEffectEvent` is the
  cleaner form of the same pattern. `rules/advanced-event-handler-refs.md`
- **useEffectEvent for stable callback refs** (LOW) — access latest values in
  effect callbacks without adding them to dependency arrays: no effect re-runs,
  no stale closures (e.g. debounced `onSearch`).
  `rules/advanced-use-latest.md`

## References

- https://react.dev · https://nextjs.org · https://swr.vercel.app
- https://github.com/shuding/better-all
- https://github.com/isaacs/node-lru-cache
- https://vercel.com/blog/how-we-optimized-package-imports-in-next-js
- https://vercel.com/blog/how-we-made-the-vercel-dashboard-twice-as-fast

## Detail Files

Open with `muse.read` when applying or adding a rule:

- `rules/<prefix>-<slug>.md` — one file per rule (66), with frontmatter
  (title, impact, tags), full explanation, and incorrect/correct examples;
  exact filename at the end of each bullet above. Prefixes: `async-` (1),
  `bundle-` (2), `server-` (3), `client-` (4), `rerender-` (5),
  `rendering-` (6), `js-` (7), `advanced-` (8).
- `SKILL.md` — the loadable skill entry point and authority; quick-reference
  list of the same rules. Open first when using this skill.
- `rules/_sections.md` — section metadata: titles, impact levels, descriptions.
  Open when adding/reordering categories.
- `rules/_template.md` — template for a new rule file. Open when authoring one.
- `README.md` — upstream structure/build (`pnpm build` regenerates the
  compiled guide from `rules/`; numbers auto-generated, alphabetical by title).
  Open when contributing upstream.
