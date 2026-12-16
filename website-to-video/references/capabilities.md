# HyperFrames — Capabilities

What HyperFrames can do, synthesized from direct source reads of all 7 packages, 16 skills, and the full registry. This file is the WHAT; `techniques.md` (in the hyperframes skill) is the HOW — working code patterns. Read this file whole, then open a detail file below only when a beat needs that depth.

You are NOT limited to what was captured from the website. You can create shaders from scratch, search for and download registry blocks, build Three.js scenes, write custom WebGL effects, use any web API — anything a browser can render.

## Essential rules

- **Deterministic:** no `Math.random()`, no `Date.now()`, no `requestAnimationFrame`, no `repeat: -1`. The render engine seeks to exact timestamps.
- **Timeline contract:** `window.__timelines["composition-id"] = tl` must be set synchronously; the root's `data-duration` defines the composition duration.
- **Sub-compositions:** external `.html` files loaded via `data-composition-src`, with auto-nested timelines, scoped CSS, scoped scripts.
- **Linter:** 60+ rules. Run `npx hyperframes lint` before render; it catches missing timelines, overlapping clips, broken paths, GSAP errors.

## 1. Composition fundamentals

Root carries `data-composition-id`, `data-start`, `data-duration`, `data-width`, `data-height` (plus `data-composition-src`, `data-composition-variables`, `data-variable-values` when used). Every clip has `id`, `data-start`, `data-duration`, `data-track-index`, `class="clip"`. Duration comes from the root's `data-duration`, not the GSAP length; the master clock (TransportClock + WebAudioTransport) seeks the paused timeline, sub-comp timelines auto-nest, and looping is the player's job, not `repeat: -1`. Timeline construction is synchronous — no async/await/setTimeout.

Resolutions: 1920×1080 default, 1080×1920 portrait, 1080×1080 square, 4K, 1440×2560, or `--resolution` on the CLI. Full attribute list: `capabilities-authoring.md`.

## 2. Animation engines (6 adapters)

Six deterministic frame adapters, each `discover()` / `seek({time})` / `pause` / `play?` / `revert`:

- **GSAP** — primary; the paused timeline on `window.__timelines[<id>]`. TextPlugin, MotionPathPlugin, CustomEase have documented patterns; ScrollTrigger, Flip, SplitText, Draggable, Inertia, Observer, ScrambleText, CustomWiggle, CustomBounce, ScrollSmoother, GSDevTools work natively on the registered timeline with no special adapter (producer auto-injects the ScrollTrigger CDN when needed).
- **Anime.js v4** — instances pushed to `window.__hfAnime`.
- **CSS animations** — declarative `@keyframes` on any element.
- **WAAPI** — `element.animate()` objects.
- **Lottie** — `window.__hfLottie`; lottie-web and dotlottie-web.
- **Three.js** — `window.__hfThreeTime` plus a `hf-seek` CustomEvent the scene listens to.

CDN versions and per-adapter seek mechanics: `capabilities-authoring.md`.

## 3. Shader transitions (14 WebGL)

14 named fragment shaders sharing uniforms `u_from`, `u_to`, `u_progress`, `u_resolution`, `u_accent`, `u_accent_dark`, `u_accent_bright`: domain-warp, ridged-burn, whip-pan, sdf-iris, ripple-waves, gravitational-lens, cinematic-zoom, chromatic-split, swirl-vortex, thermal-distortion, flash-through-white, cross-warp-morph, light-leak, glitch. Custom GLSL from scratch works with the same uniforms.

`flash-through-white` is not a neutral default — use it only when the brand specifically calls for a white-flash beat boundary. Per-shader visuals, the `HyperShader.init` API, capture tuning, caching (max 2 textured transitions live), and the opacity fallback: `capabilities-transitions-effects.md`.

## 4. CSS scene transitions (30+)

30+ GSAP-driven patterns across 14 category files: push/slide (incl. elastic, squeeze), scale/zoom, radial/clip iris, 3D card flip and hinge door, blur/focus pull, dissolve and color dip, blinds cover (6/12/20 strips), light leak and film burn, glitch/chromatic/ripple distortion, shutter and clock wipe, grid dissolve (12 or 120 cells) and pixelate wipe, page burn, VHS tape, gravity drop, morph circle. Rejected — don't use: star iris, tilt-shift, lens flare. CSS and shader transitions don't mix in one composition.

Six timing presets: snappy 0.2s, instant 0.15s, smooth 0.4s, dramatic 0.5s, gentle 0.6s, luxe 0.7s. Pattern names and eases: `capabilities-transitions-effects.md`.

## 5. Visual effects + textures

Text markers: highlight (bar wipes behind text), circle (hand-drawn ring), burst (12 radial spikes), scribble (wavy SVG underline), sketchout (cross-hatch x-out). Grain via the grain-overlay component (SVG feTurbulence, default opacity 0.15) or the preferred layered radial-gradient grain (no SVG, no canvas taint). Light leaks, overexposure burn, film burn, vignette, paper texture, shimmer sweep, radial glow backgrounds. Caption glow goes on active words only, never parent containers.

## 6. Caption techniques

Baseline is per-word karaoke highlight at every energy level. Intensity tiers run from accent + glow + 15% scale (high energy) to 3% scale (low). Exits by energy: scatter, drop, collapse, fade+slide, fade. Tone mappings: scale-pop `back.out(1.7)`, fade+slide `power3.out`, typewriter, bounce, `elastic.out`, word-by-word. Per-word styling triggers: brand/product names, ALL CAPS, numbers/stats, emotional keywords, CTAs, marker modes.

Word-level timing comes from local whisper transcription, OpenAI/Groq `verbose_json`, manual JSON, or the tts→transcribe chain; SRT/VTT are phrase-level only. Position: bottom 80–120px landscape, ~600–700px from bottom portrait; `window.__hyperframes.fitTextFontSize` sizes dynamically.

## 7. Audio-reactive animation

Pre-extracted band data only — no Web Audio at render time. `window.AUDIO_DATA` holds per-frame bands normalized 0–1 across the track (index 0 = bass). Documented mappings: bass→scale pulse, mid→borderRadius/width, treble→textShadow/boxShadow glow, overall amplitude→opacity/y/backgroundColor. Any GSAP-tweenable property works, including clipPath, filter, SVG attrs, CSS variables.

Banned: EQ bars, spectrum UI, generic waveforms, note clip-art, generic particles, rainbow cycling, white strobe on beats, abstract pulsing orbs. Data shape and extraction script: `capabilities-transitions-effects.md`.

## 8. HTML-in-canvas

Chrome's experimental `layoutSubtree` + `drawElementImage` rasterizes live DOM into canvas as a GPU texture (feature-detect with `isHtmlInCanvasCaptureSupported()`). Shader transitions use it for scene textures; combined with Three.js `CanvasTexture` and post-processing it gives HTML on a 3D plane (displacement, distortion, liquid sim), HTML inside shaders, and recursive HTML-in-canvas-in-shader-in-HTML. Seven VFX blocks use it: vfx-iphone-device, vfx-liquid-background, vfx-liquid-glass, vfx-magnetic, vfx-portal, vfx-shatter, vfx-text-cursor.

## 9. Three.js / WebGL custom scenes

Full 3D, deterministic via the `hf-seek` event: derive every frame from `e.detail.time` (`mixer.setTime(time)`, shader `u_time`), never `requestAnimationFrame` or `Date.now()`. AnimationMixer, custom GLSL, post-processing, GLTF models, lights, cameras, materials all work. Pattern and CDN: `capabilities-authoring.md`.

## 10. SVG / canvas / variable fonts

SVG path drawing (`strokeDasharray` + `getTotalLength()`), Canvas 2D procedural art (seeded hash + proxy `{time}` onUpdate), CSS 3D card (`rotationY`, perspective 900), per-word kinetic type, variable font axes animated through CSS vars into `font-variation-settings`, character typing (`tl.call` text mutation + `steps(1)` cursor), velocity-matched cuts, MotionPathPlugin curve tweens.

## 11. Media: video, audio, TTS

Video: `<video muted playsinline>` with timed data attributes; frames are extracted with FFmpeg and injected at render (headless `<video>` playback is unreliable). Audio is always a separate `<audio>` element — the linter forbids video with its own audio. Multi-track audio mixes with per-track delay and volume, AAC 192kbps out. HDR video (PQ/HLG) is detected and encoded x265 with mastering metadata.

TTS is Kokoro-82M, local, no API key: 54 voices (American/British English, Spanish, French, Hindi, Italian, Japanese, Brazilian Portuguese, Mandarin), default `af_heart`, speed 0.1–3.0, WAV out; non-English needs system espeak-ng. Transcription: local whisper.cpp (tiny to large-v3, default small), Groq, or OpenAI, all word-level; SRT/VTT/JSON import. Background removal: u2net ONNX → transparent WebM, ProRes MOV, or PNG sequence. Details: `capabilities-media-registry.md`.

## 12. Registry (51 blocks + 4 components + 8 examples)

Install blocks/components with `npx hyperframes add <name>`, examples with `hyperframes init <dir> --example <name>`.

- **Social overlays (8):** instagram-follow, tiktok-follow, yt-lower-third, x-post, reddit-post, spotify-card, macos-notification, blue-sweater-intro-video.
- **Showcases (5):** app-showcase, north-korea-locked-down, apple-money-count, vpn-youtube-spot, nyc-paris-flight.
- **Data viz (2):** data-chart, flowchart (+ flowchart-vertical).
- **Logo/branding (1):** logo-outro.
- **3D/VFX (8):** ui-3d-reveal plus the seven `vfx-*` blocks in §8.
- **Shader transitions (14):** one block per shader in §3 (two block names differ: domain-warp-dissolve, chromatic-radial-split).
- **Transition galleries (13):** `transitions-*` showcase pieces for the CSS categories in §4.
- **Components (4):** grain-overlay, shimmer-sweep, grid-pixelate-wipe, texture-mask-text (66 mask PNGs).
- **Examples (8):** warm-grain, play-mode, swiss-grid, vignelli, decision-tree, kinetic-type, product-promo, nyt-graph.

## 13. CLI (25 commands)

init, add, catalog, play (port 3003), preview (Studio, port 3002), publish, render, lint, validate, inspect/layout, info, compositions, benchmark, browser, remove-background, transcribe, tts, docs, doctor, upgrade, skills, telemetry, snapshot, capture. Render outputs MP4/WebM/MOV/PNG sequence at 24/30/60 fps, draft/standard/high quality, with HDR, GPU encoding, parallel workers, variable overrides, and resolution presets.

`hyperframes capture <url>` pulls site assets, screenshots, and design tokens (Puppeteer + optional Gemini vision) and detects GSAP/ScrollTrigger, Three.js, Lottie, Anime.js, PixiJS, Babylon.js, Rive, Matter.js, Lenis, Framer Motion, Tailwind, and WebGL on the captured site — the input to the website-to-video workflow. Every command's flags: `capabilities-cli-linter-player.md`.

## 14. Linter (60+ rules)

Rule groups: core (composition-id, dimensions, timeline registry, non-deterministic code), media (muted video, no base64, no imperative play/pause/seek), GSAP (overlapping tweens, exit hard-kill, no animating `.clip`, unscoped selectors, `repeat: -1`), captions (exit kill, overflow, inline transcript, glow on words not parents), composition (file size, `class="clip"`, deprecated `data-layer`/`data-end`, RAF), adapters (missing Lottie/Three script), textures, fonts (no Google Fonts import — use `@font-face`). Plus async HEAD checks on media/script URLs.

`onUpdate` callbacks and `tl.call()` are NOT banned — canvas/WebGL rendering and character typing require them. Its determinism bans are: `Math.random`, `Date.now`, `new Date`, `setTimeout`, `setInterval`, `requestAnimationFrame`, `repeat: -1`. Full rule table: `capabilities-cli-linter-player.md`.

## 15. Player web component

`<hyperframes-player>` embeds a composition with seek/play/pause API, 11 events (ready, timeupdate, play, pause, ended, volumechange, ratechange, shadertransitionstate, playbackerror, error, audioownershipchange), parent media mirroring with drift correction, and runtime auto-inject when timelines exist but the runtime is missing. Attributes and API: `capabilities-cli-linter-player.md`.

## 16. Engine + Producer (rendering)

Output MP4, WebM, MOV, PNG sequence; HDR (PQ/HLG) or SDR; transparency via ProRes MOV/WebM/PNG; GPU encoding (NVENC, VideoToolbox, VAAPI, QSV); parallel workers and up to 10 concurrent renders; `--crf` or `--video-bitrate`; `--docker` for reproducible renders. Internals — frame capture, video frame injection, chunk/streaming encoders, HDR compositing, layer compositor: `capabilities-rendering-studio.md`.

## 17. Studio (in-browser NLE)

Timeline editor with drag-to-move, resize, track reassignment, asset browser, render queue, lint modal, caption editor with word-level sync, media preview with audio waveform, and a click-to-inspect element picker. Component inventory: `capabilities-rendering-studio.md`.

## 18. Determinism guarantees

Seeded PRNGs (mulberry32 is the pattern) instead of `Math.random()`; no `Date.now()`/`new Date()`; no `setTimeout`/`setInterval` in timeline construction; no `requestAnimationFrame`; no `repeat: -1` — calculate exact repeats, `Math.ceil(duration / cycleDuration) - 1`; synchronous construction. `onComplete`/`onStart`/`onRepeat` callbacks don't fire under the engine — but `onUpdate` and `tl.call()` are supported and required for canvas/WebGL and typing (§10, §14). Use `tl.set(selector, vars, position)`, never `gsap.set` on clips from later scenes.

## 19. Variables / parameterization

Typed runtime variables declared on the root — string, color, number, boolean, enum — read via `window.__hyperframes.getVariables()` and overridden at render: `--variables '<json>'`, `--variables-file vars.json`, `--strict-variables` to error on unused/mismatched. Declaration format: `capabilities-authoring.md`.

## 20. Sub-compositions

External file (`data-composition-src="compositions/act-1.html"`) or inline `<template id="<id>-template">`. Each has its own composition-id and timeline, auto-nests into the root, gets scoped CSS and wrapped scoped scripts, and reads `data-variable-values` merged with its defaults. External script load failures surface as diagnostics, not silent blanks.

## 21. Global runtime APIs

`window.__timelines`, `__hyperframes` (`fitTextFontSize`, `getVariables`), `__player`, `__hfAnime`, `__hfLottie`, `__hfThreeTime`, `__hfVariables` / `__hfVariablesByComp`, `__hf.transitions`, ready flags, virtual-time and picker hooks, before/after timeline and render hooks, plus library globals `gsap`, `THREE`, `anime`, `lottie`. Full table: `capabilities-authoring.md`.

## 22. Skills (16)

hyperframes (core authoring), hyperframes-cli, hyperframes-media, hyperframes-registry, hyperframes-contrast (WCAG audit), hyperframes-animation-map, website-to-video (capture → DESIGN.md → brief → storyboard+script → VO → build → validate), remotion-to-hyperframes, gsap, animejs, css-animations, waapi, lottie, three, tailwind, contribute-catalog.

## 23. References

In skills/hyperframes/references/: text-effects (24 named effects; specs live in the upstream `pixel-point/animate-text` skill, not this repo), transitions + catalog + 14 category files, css-patterns, dynamic-techniques, html-in-canvas-patterns, motion-principles, typography (banned-font list, pairing, variable fonts), narration, captions, audio-reactive, transcript-guide, techniques, beat-direction, design-picker, prompt-expansion, video-composition, visual-styles (8 named styles via the `visual-style` skill: Swiss Pulse, Velvet Standard, Deconstructed, Maximalist Type, Data Drift, Soft Signal, Folk Frequency, Shadow Cut).

## 24. Documentation

27 mdx pages: guides (4k-rendering, claude-design, common-mistakes, deploy, gsap-animation, hdr, html-in-canvas, hyperframes-vs-remotion, open-design, performance, prompting, remove-background, rendering, timeline-editing, troubleshooting, video-editor-cheatsheet, website-to-video, etc.) and package docs (cli, core, engine, player, producer, studio).

## Detail Files

All in this directory (`references/`); open with `muse.read` when a beat or task needs the depth.

- `capabilities-authoring.md` — §1, §2, §8–§10, §18–§21 in full: every data attribute, adapter CDN versions and seek mechanics, GSAP plugin notes, HTML-in-canvas patterns, the Three.js `hf-seek` pattern, SVG/canvas/font techniques, determinism, variable declaration format, sub-composition loading, and the full `window.*` globals table. Open when building a composition or debugging the timeline contract.
- `capabilities-transitions-effects.md` — §3–§7 in full: per-shader visuals and the `HyperShader.init` API, CSS transition pattern names and timing-preset eases, marker/grain/glow implementations, caption styles and timing sources, audio-reactive data shape and extraction. Open when choosing a transition, effect, caption style, or audio mapping.
- `capabilities-media-registry.md` — §11–§12 in full: video/audio compositing mechanics, Kokoro voice prefixes and languages, transcription models, background-removal options, and every registry block/component/example by name. Open when wiring media or picking a registry block.
- `capabilities-cli-linter-player.md` — §13–§15 in full: all 25 CLI commands with flags and ports, capture library detection, the linter rule table by file, and player attributes/API/events/media-mirror. Open when running commands, fixing lint, or embedding the player.
- `capabilities-rendering-studio.md` — §16–§17 and §22–§24 in full: encoding controls and engine subsystems, Studio components, and the skills/references/docs inventories. Open when choosing render settings or looking up a skill, reference, or docs page.
