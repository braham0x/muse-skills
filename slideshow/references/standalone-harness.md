# Standalone HyperFrames Slideshow Harness

## Why this exists

A **temporary workaround** for a standalone deck opened via the bare player bundle, without `hyperframes present`. The durable solution is engine-hosted (`hyperframes preview --slideshow` / studio present mode): it will host the composition over the real engine, drive seek-timelines frame-by-frame, own the gesture frame, and read the island from the composition. When that ships, most of this collapses. Not the blessed authoring model.

Until then, work around three facts:

1. The composition must expose a seekable `window.__timelines.root` timeline. Anything outside that seek path (Three.js loops, imperative entrances) must be self-driving.
2. `<hyperframes-slideshow>` reads the slideshow island from its **own innerHTML**, not from the composition the player loads. Duplicate the island into the wrapper.
3. The composition runs in the player's **iframe**; keypresses and pointer events land on the **parent page**. Wrapper-owned SFX/global audio lives in the parent, where the activation token is reliable. Normal slide media stays in the composition; the slideshow player stops it on slide exit.

## The parent wrapper

For a deliverable, make the wrapper the root `index.html` so opening the project runs the slideshow, and put the raw composition at e.g. `composition/index.html`. Repo examples may call the wrapper `demo.html`; that is a reference pattern, not the preferred handoff name. The wrapper hosts both dist bundles (global builds register the custom elements; no import map), duplicates the island, and owns wrapper audio. The built-in nav capsule renders Present — do not add a wrapper-level button.

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My Deck — Slideshow Demo</title>
    <script src="../../../packages/player/dist/hyperframes-player.global.js"></script>
    <script src="../../../packages/player/dist/slideshow/hyperframes-slideshow.global.js"></script>
    <style>
      *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
      html, body { width: 100%; height: 100%; overflow: hidden; background: #111; }
    </style>
  </head>
  <body>
    <!-- tabindex="0" is critical: the element binds keydown
         (ArrowLeft/Right, Space, Backspace) to itself and cannot
         receive focus without it; arrow keys are dead. -->
    <hyperframes-slideshow tabindex="0" style="display:block;position:relative;width:100vw;height:100vh">
      <hyperframes-player interactive style="position:absolute;inset:0" src="composition/index.html"></hyperframes-player>
      <!-- DUPLICATED ISLAND — keep in sync with the composition's island.
           Update this copy whenever slides/fragments/hotspots/sequences change. -->
      <script type="application/hyperframes-slideshow+json">
        {
          "slides": [
            { "sceneId": "scene-one", "notes": "..." },
            { "sceneId": "scene-two", "notes": "...", "fragments": [8.3, 8.6] }
          ],
          "slideSequences": [
            { "id": "branch-one", "label": "Branch label",
              "slides": [{ "sceneId": "branch-scene", "notes": "..." }] }
          ]
        }
      </script>
    </hyperframes-slideshow>
    <!-- Wrapper audio player lives here — see Audio/SFX. -->
  </body>
</html>
```

`interactive` is required for decks with clickable page content or media controls. Without it, iframe pointer events are disabled by the player shell and a click on the composition can read as a player play/pause toggle instead of a slide interaction.

### Per-slide `autoplay`

`"autoplay": true` on a slide plays that slide's first `<video>` from the start when the presenter lands on it. The slideshow still holds — it never auto-advances; the presenter clicks Next when ready. Use it only when the video **is** the slide's primary content and its natural end is the cue to advance (a cold-open promo, a demo clip). Not for background/ambient loops or footage talked over — those start on the presenter's own cue (a click via `interactive`). One autoplay clip per slide.

### Presenter media, visualizers, notes

Presenter/audience mode syncs slide position over a deck-scoped `BroadcastChannel`. If the presenter will play/pause/seek/mute/rate media inside the composition, mirror the native media events over the same channel; the media element is the source of truth, never a custom button's private state. A `BroadcastChannel` message carries no user activation into the audience window, so audience playback tries muted first, may still reject `media.play()` while accepting `currentTime` updates, and then needs an audience-side unlock control that retries the stored play intent after a click/key gesture — do not chase presenter `timeupdate` messages meanwhile. Publish media events only from presenter mode; audience muted autoplay is a local workaround, not shared state. Full bridge code: `presenter-media-and-notes.md`.

Custom waveform/beat-grid/canvas/timeline visualizers likewise wire to the native media element's events and `currentTime` (one path for native controls, custom controls, presenter sync, slide-exit cleanup, global mute) — never an independent timer. No `requestAnimationFrame` in compositions for media sync (lint rejects wall-clock loops); prefer `requestVideoFrameCallback()`, with `timeupdate`/seek events as fallback. Use a dedicated marker such as `data-media-sync-wired`; reusing one `data-wired` flag for both "timeline DOM rendered" and "listeners attached" makes pre-rendered HTML skip listener setup. Code: `presenter-media-and-notes.md`.

The shared presenter already renders notes as an editable textarea stored in `localStorage`; do not add a deck-specific editor when it is available. A custom wrapper without that chrome must use the exact storage contract in `presenter-media-and-notes.md` so notes migrate cleanly (prefix `hf-slideshow:presenter-notes:v1:`, deck key from `notes-storage-key` or page/title/player-src, clearing saves an empty string rather than removing the value).

## Playhead-driven scene visibility

Without the engine, a `root` GSAP timeline on its own clock drives scenes: the visibility controller reads `window.__timelines.root.time()` in the timeline's `onUpdate` and shows only the active scene. Scene backgrounds must be `transparent` if a Three.js canvas sits behind them; body/html background and scene inline `background` set the visual fill.

Converting a source page: preserve its design, motion, interaction, media behaviour, and affordances; port widgets exactly where practical (canvas players, waveform/timeline decorations, rings, playheads, hover states, wiring are source material, not polish). Audit atypical movement (scroll-scrubbed cameras, parallax, pinned/horizontal sections, snapping, translated/scaled layers, zoom-to-element) and re-host it on navigation via timeline positions, fragments, or harness hooks: extract scroll stops, easing, and camera states, translate into camera travel/zoom between focus areas — never literal page-scroll in a slide. Recurring mechanisms belong in the player/harness, not a fragile one-off.

One trap there: navigation seeks straight to each slide's hold frame, bypassing in-timeline interpolation at the boundary, so correct camera positions can still appear to jump. Converted scroll/camera decks need an explicit standalone navigation-camera transition for manual slide changes, disabled for measurement, initial load, resize, and render/validation seeks, while timeline seeks stay static and deterministic. Pattern: `navigation-camera-transitions.md`.

Before validation, resolve source font variables: lint accepts concrete stacks (`system-ui, sans-serif`, `ui-monospace, monospace`) or real local `@font-face`, not `font-family: var(--f-body)` / `var(--f-mono)`.

```html
<!-- Composition (composition/index.html). All scenes start hidden;
     opacity:0 alone still lets invisible frames block clicks. -->
<style>
  .scene-frame { position:absolute; top:0; left:0; width:1920px; height:1080px;
    overflow:hidden; opacity:0; visibility:hidden; pointer-events:none; }
</style>
<!-- First scene's elements carry their final non-hidden state
     (content-visible-at-rest) so the deck is not blank before the
     controller fires. Transparent bg lets a 3D canvas show through. -->
<div id="scene-cover" class="scene-frame clip" data-composition-id="cover"
     data-start="0" data-duration="9" style="background:transparent">…</div>
<div id="scene-problem" class="scene-frame clip" data-composition-id="problem"
     data-start="9" data-duration="9" style="background:transparent">…</div>

<script>
  (function () {
    window.__timelines = window.__timelines || {};
    var tl = gsap.timeline({ paused: true });
    tl.to({}, { duration: 108 }); // full composition seconds; establishes seekable range
    window.__timelines["root"] = tl;
  })();
</script>
<script>
  (function () {
    var scenes = [ // every scene, including branch scenes
      { id: "scene-cover", start: 0, end: 9 },
      { id: "scene-problem", start: 9, end: 18 },
    ];
    var lastActiveId = null;
    function updateVisibility(t) {
      for (var i = 0; i < scenes.length; i++) {
        var s = scenes[i], el = document.getElementById(s.id);
        if (!el) continue;
        var active = t >= s.start && t < s.end;
        el.style.opacity = active ? "1" : "0";
        el.style.visibility = active ? "visible" : "hidden";
        el.style.pointerEvents = active ? "auto" : "none";
        if (active && lastActiveId !== s.id) { lastActiveId = s.id; fireEntrance(el); }
      }
      // fragment reveals here (next section)
    }
    window.__hfSetTime = updateVisibility;
    updateVisibility(0); // synchronously — no blank first slide
    var root = window.__timelines && window.__timelines["root"];
    if (root) root.eventCallback("onUpdate", function () { updateVisibility(root.time()); });
  })();
</script>
```

## Imperative entrances and fragments

Seek-timeline tweens never fire without the engine, so fire imperative `gsap.from()` on scene-activate; they run on GSAP's own ticker, independent of the playhead. Fragment reveals use playhead-crossing in the visibility controller, firing on first crossing; bunch fragment hold-times within the first 300–500 ms of the scene so successive ArrowRight presses feel like snappy sequential reveals. Fragment items start `opacity: 0` in CSS and the entrance driver does not touch them until crossing; reset them on scene re-entry.

```js
function fireEntrance(sceneEl) {
  var animEls = sceneEl.querySelectorAll("[data-anim]"); // eyebrows, headlines, subheads, card grids
  if (!animEls.length) return;
  gsap.from(animEls, { opacity: 0, y: 28, duration: 0.4, stagger: 0.07,
    ease: "power2.out", overwrite: true }); // overwrite cancels in-flight on rapid changes
}
var fragments = [ // absolute composition seconds, bunched near scene start
  { time: 9.3, id: "prob-item1", revealed: false },
  { time: 9.6, id: "prob-item2", revealed: false },
];
function revealFragment(id) {
  var el = document.getElementById(id);
  if (el) gsap.fromTo(el, { opacity: 0, x: -24 },
    { opacity: 1, x: 0, duration: 0.35, ease: "power2.out", overwrite: true });
}
// Inside updateVisibility(t):
for (var f = 0; f < fragments.length; f++)
  if (!fragments[f].revealed && t >= fragments[f].time) {
    fragments[f].revealed = true; revealFragment(fragments[f].id);
  }
// On that scene's re-entry, reset: fragments[f].revealed = false and
// gsap.set(el, { opacity: 0, clearProps: "transform" }) for each.
```

## Scenes bootstrap postMessage

`<hyperframes-slideshow>` needs each scene's time range to map `sceneId` to a playhead position; without the engine injecting it, the composition posts it manually ~300 ms after load. Post from the composition, not the wrapper, and include **every** scene — main line, branch, and hotspot-only — or the component cannot seek to the omitted one. `id` matches `data-composition-id`; start/duration in seconds.

```js
(function () {
  var FPS = 30, totalSeconds = 108; // match data-duration
  var scenes = [
    { id: "cover", start: 0, duration: 9 },
    { id: "problem", start: 9, duration: 9 },
    { id: "market-sizing", start: 99, duration: 9 }, // branch, last; not in island slides
  ];
  function postTimeline() {
    parent.postMessage({ source: "hf-preview", type: "timeline",
      durationInFrames: totalSeconds * FPS, scenes: scenes }, "*");
  }
  if (document.readyState === "complete") setTimeout(postTimeline, 300);
  else window.addEventListener("load", function () { setTimeout(postTimeline, 300); });
})();
```

## Audio/SFX

Wrapper-owned SFX lives in the parent: browsers require user activation for `AudioContext`/`HTMLAudioElement.play()`, an iframe the user never clicked in is often autoplay-blocked, and the keypress lands on the parent. Normal slide media stays in the composition; on slide/sequence change the player calls `hyperframes-player.stopMedia()`, pausing iframe `<video>`/`<audio>`, runtime WebAudio, and parent proxies adopted from iframe media. Same-slide fragment reveals do not stop media, and global/deck-level parent audio such as `audio-src` is left alone. Do not hand-roll per-slide cleanup for regular players.

Every copied `<video>`/`<audio>` with a `src` must be timed: `data-start`, `data-duration`, and `data-has-audio="true"` only when audible (muted autoplay loops omit it); never leave `preload="none"` (e.g. `<video src="assets/demo.mp4" controls playsinline preload="metadata" data-start="0" data-duration="96" data-has-audio="true">`). Parent/player fallback code must not test iframe nodes with the parent's `el instanceof HTMLMediaElement` — that fails across realms and leaves videos audible; use `el.ownerDocument.defaultView.HTMLMediaElement` or a tag/duck-type guard.

Mute is built-in chrome: add `sound` to `<hyperframes-slideshow>` and it renders a speaker/speaker-muted SVG button as the leftmost nav-capsule item, styled like the prev/next ghost buttons, tracks `muted` (default `false`, exposed as a getter, reflected as `data-hf-muted`), applies it to child player media and top-level page `<audio>`/`<video>`, and dispatches `CustomEvent("hf-sound", { detail: { muted }, bubbles: true, composed: true })` on toggle. Without `sound`, the control is hidden. Verify in the browser that every composition media element reports `muted: true` after clicking it. No mute button inside the composition (the old `#sfx-mute` pattern is removed).

The composition posts cues unconditionally and never tracks mute; the parent gates:

```js
function playSfx(name) { try { parent.postMessage({ type: "hf-sfx", name: name }, "*"); } catch (e) {} }
// playSfx("advance" | "back" | "branch-enter" | "fragment") at transition points
```

Detached `new Audio(...)` clips are not in the DOM, so the parent player mirrors `hf-sound` onto each clip and skips play while muted; it also primes clips (muted play, pause, reset) on the first parent keydown/pointerdown/click so later plays are instant. Full parent player: `audio-sfx-parent-player.md`.

Source SFX with `npx hyperframes media-use resolve --type sfx --intent "<whoosh | click | transition>" --project .` (Openverse CC0/CC BY, bundled library offline; CC BY credits land in `CREDITS.md` beside the files), copy them to a local `sfx/` next to the wrapper, and reference by relative path. Never fetch SFX at render time — determinism forbids runtime network requests; pre-download and commit.

## Three.js (optional)

Ambient 3D behind the slides: own `requestAnimationFrame` loop, never integrated with the seek timeline; one persistent canvas, geometry/materials updated in place per scene; renderer creation guarded in try/catch (WebGL may be unavailable headless) with `console.error` silenced during creation and restored in `finally` — on failure hide the canvas, expose no-op stubs, do not start the loop. Canvas fixed at `z-index: 0`, `pointer-events: none`, behind scene frames at `z-index: 1`; scene backgrounds `transparent`, with a radial-gradient scrim on the text container (not the frame) for legibility. Expose `window.__threeApplyMood(sceneKey)` so the visibility controller can switch colours/sub-objects/clear colour per scene. Full setup and scrim CSS: `threejs-background.md`. Keep the bottom-right ~360×140 px nav-capsule zone clear of prominent 3D/content, or add a background-matching gradient overlay where a mood is bright in that corner.

## Foot-gun checklist

| Failure | Symptom | Fix |
|---|---|---|
| Island not duplicated in wrapper | No chrome, counter, or prev/next | Copy the island `<script>` verbatim into `<hyperframes-slideshow>` |
| Wrapper SFX in the iframe | Transition sounds silent | SFX + unlock in the wrapper; post `{type:'hf-sfx',name}` from the composition |
| No self-clock in composition | Scenes stacked / wrong slide at load | Root timeline + `onUpdate` visibility controller |
| Content `opacity:0`, no engine | Blank slides | `updateVisibility(0)` synchronously on load |
| No `tabindex="0"` | Arrow keys dead | Add it to `<hyperframes-slideshow>` |
| Opaque scene background | 3D never visible | `background: transparent`; fill on the text scrim |
| WebGL creation spams headless console | Noise, rAF starts anyway | Silence `console.error` in try, restore in `finally`, guard loop on `renderer !== null` |
| Branch scene missing from manifest | Hotspot navigates to blank | Every scene in the `postTimeline()` `scenes` array |
| Bright content in nav-capsule zone | Element bleeds behind the pill | Keep bottom-right ~360×140 px clear / gradient overlay |
| Visualizer on its own timer | Canvas drifts from video/controls | Drive from media events + `media.currentTime` |
| One `data-wired` flag, two meanings | Pre-rendered HTML skips listeners | Separate markers (`data-timeline-rendered`, `data-media-sync-wired`) |
| Presenter media not bridged | Audience follows slides, not play/seek/mute | Mirror native events over `BroadcastChannel("hf-slideshow:" + location.pathname)` |
| Audience remote play blocked | Time jumps, video never plays | Muted first; on reject, unlock button, stop chasing `timeupdate` |
| Audience muted autoplay publishes back | Presenter audio mutes/cuts | Publish media events from presenter mode only |
| Copied media untimed | Lint errors, preview/render diverge | `data-start`/`data-duration`/`data-has-audio`; no `preload="none"` |
| Font CSS variables as families | StaticGuard font errors | Concrete stacks or local `@font-face` |
| Converted camera source jumps | Focal points right, navigation snaps | Standalone camera transition; off for measure/load/resize/validation |

## Detail Files

- `~/workspace/custom-skills/slideshow/references/presenter-media-and-notes.md` — full presenter/audience media bridge, media-driven visualizer wiring, and editable-notes storage contract. Open with `muse.read` when a standalone deck has interactive media to sync, a custom visualizer, or a custom wrapper without shared presenter chrome.
- `~/workspace/custom-skills/slideshow/references/navigation-camera-transitions.md` — navigation camera transition CSS/JS for converted scroll/camera pages. Open with `muse.read` when manual slide navigation snaps between focal points.
- `~/workspace/custom-skills/slideshow/references/audio-sfx-parent-player.md` — composition SFX cues and the full parent audio player (clips, unlock priming, mute gating). Open with `muse.read` when wiring wrapper-owned SFX.
- `~/workspace/custom-skills/slideshow/references/threejs-background.md` — full Three.js setup, mood hook, render loop, and scrim CSS. Open with `muse.read` when adding an ambient 3D canvas behind slides.
