# Step 3: Storyboard + Script

Marketing videos are made concept-first. **The order is: message → narrative arc → beats that serve the arc → which assets and techniques bring each beat to life.** Do not start from the asset inventory ("we have these screenshots, let's build a slideshow"). Start from the message, then weave in the right captured assets and composed elements per beat. Captured assets — the brand's real logo, illustrations, hero art, gradients — are what make the video feel like this brand and not a generic template; a captured asset can carry a beat as its primary visual or accent a composed beat, whichever the concept calls for.

The storyboard is the creative north star: exactly what to build per beat — mood, camera, animations, transitions, assets, appearance, sound — briefed as if to a motion designer who has never seen the website. Incorporate the user's specific requests ("a 3D MacBook reveal" goes in); "surprise me" means go ambitious within the style direction. Save as `STORYBOARD.md` in the project directory.

**Before writing beats, read:**

- `capture/extracted/asset-descriptions.md` — what is in the capture.
- **DESIGN.md** — palette, fonts, components, Do's/Don'ts. "White backgrounds with purple accent" means light scenes, not dark moody ones.
- [capabilities.md](capabilities.md), [techniques.md](../../hyperframes/references/techniques.md) (13 primitive patterns, adapt not copy), and [text-effects.md](../../hyperframes/references/text-effects.md) (24 effect IDs from `pixel-point/animate-text`; assign a specific ID to every headline, label, and copy element, never generic "fades in").
- [video-composition.md](../../hyperframes/references/video-composition.md) — density, color, scale, frame composition. DESIGN.md is brand truth, not a layout spec.
- [step-3-asset-audit-and-sfx.md](step-3-asset-audit-and-sfx.md) and [step-3-shot-grammar.md](step-3-shot-grammar.md) — audit/SFX procedure; shot grammar and per-beat format.

## First decision: CONCEPT

Before pacing or beats, write the concept block at the top of `STORYBOARD.md`, carrying forward Step 2's brief:

```markdown
**Message:** [the ONE thing this video must communicate — one sentence]
**Arc:** [Problem→Solution / Reveal / Demonstration / Vibe / Comparison — and a one-sentence shape of how it unfolds]
**Audience:** [who's watching, where — TikTok scrollers, LinkedIn viewers, embedded on landing page]
**Brand voice:** [confident / playful / clinical / urgent / premium — pulled from DESIGN.md]
**Why this matters now:** [GTM context if relevant — launch, feature ship, brand reposition, ongoing demo]
```

If any row is blank, the storyboard cannot land. Go back to the brief; do not substitute "show the kanban" for a message.

**The single-sentence test:** "What makes this video different from a generic [video type] for any [industry] brand?" If the rows above cannot answer it, sharpen the concept before writing pacing or beats.

**Research check:** research when the market is competitive (competitor presentation, industry visual language, trends), the company is unfamiliar (reviews, press, users, history), the field has strong benchmarks (fintech against Stripe, Ramp, Mercury), or real-world data beyond the website is needed. Skip it for a straightforward reel/social ad, very specific user direction, or a website already holding the needed features, stats, and testimonials.

## Second decision: PACING

Pacing serves the concept and determines beat count, beat duration, and architecture. Map the message, arc, and Step 2 style direction to one row:

| User says                                                   | Pacing       | Beat count | Beat duration | Architecture                                               |
| ----------------------------------------------------------- | ------------ | ---------- | ------------- | ---------------------------------------------------------- |
| "fast", "punchy", "rapid cuts", "energetic", "social ad"    | **Fast**     | 8–15       | 0.7–1.8s      | Single-file stacked beats, hard cuts                       |
| "demo", "walkthrough", "product tour", "show features"      | **Moderate** | 4–6        | 3–5s          | Sub-compositions, CSS crossfades                           |
| "cinematic", "premium", "slow", "let it breathe", "elegant" | **Slow**     | 3–4        | 5–8s          | Sub-compositions, long crossfades                          |
| "launch", "announcement", "story", "narrative"              | **Arc**      | 5–7        | varies        | Slow opener → building middle → fast peak → resolved close |

Write the choice at the top of `STORYBOARD.md`, e.g. `**Pacing: Fast** — 12 beats, stacked divs, hard cuts.` "Dark cinematic feel" is Slow, not Fast; "rapid cuts, bold typography" is Fast. Do not default to Moderate when the prompt gives a clear signal.

## Global direction

Every `STORYBOARD.md` carries global settings after the concept and pacing:

```markdown
**Format:** 1920×1080
**Audio:** [TTS provider] voiceover + underscore + SFX
**VO direction:** [voice character — e.g. "mid-age male, calm confident delivery, Apple keynote register — economy of words, silence between sentences is a feature"]
**Narration start:** [e.g. 0.8s, after hero intro settles]
**Style basis:** DESIGN.md (brand colors, fonts, components from the captured site)
```

**Narration start is decided here, not in Step 5.** VO over the visual intro creates urgency; VO after the intro settles creates drama; a few seconds of music-only visual first is a third option. None is a default — pick from the brand and opening beat, state the time explicitly, and Step 5 wires it as the audio element's `data-start`.

**Underscore direction (if applicable):** mood, reference artists, where it swells or drops — e.g. a warm pad under everything, swelling in the flex section, dropping to near-nothing for the comparison, resolving on a final chord.

**Technique variety is per beat, not per video.** Beyond fade/scale/opacity, mix SVG path drawing, HTML-in-canvas, shaders, scrolling/movement, CSS 3D, typing, counters, and canvas procedural art. Each beat is its own visual world.

## Required capabilities discovery

Before writing any beats, run these commands and paste the output below the Global Direction section:

```bash
# 1. Check available shader transitions (installed in registry/blocks/)
ls registry/blocks/ 2>/dev/null | grep -E 'chromatic|cinematic|cross-warp|domain-warp|flash|glitch|gravitational|light-leak|ridged|ripple|sdf|swirl|thermal|whip' || echo "No shader transitions installed"

# 2. Check available VFX blocks
ls registry/blocks/ 2>/dev/null | grep vfx || echo "No VFX blocks installed"

# 3. Browse what's available to install
npx hyperframes catalog --type block 2>/dev/null | head -40
```

VFX blocks (vfx-liquid-glass, vfx-iphone-device, vfx-shatter, vfx-portal) give hero treatments instead of a basic tilt; install with `npx hyperframes add <name>`. Use 1–2 shader transitions per video (typically hero + CTA), at most 2 unless the user wants more. Omit `shader` on a HyperShader transition entry to make it a CSS crossfade.

**Block name ≠ shader name.** `domain-warp-dissolve` runs as HyperShader name `domain-warp`. After installing, open the showcase HTML (`compositions/<block-name>.html`), take the name from `HyperShader.init()` for the storyboard, then delete the showcase file — a demo that pollutes `compositions/` with lint warnings.

## Asset audit — required before beats

Use the brand's captured assets, not CSS rebuilds. A storyboard ending with only the logo used has failed — the signature visuals are absent and the video reads generic. Full procedure and formats: [step-3-asset-audit-and-sfx.md](step-3-asset-audit-and-sfx.md). The gate:

1. View every page of `capture/assets/contact-sheet-*.jpg` and `capture/assets/svgs/contact-sheet-*.jpg`, cell by cell, and name 5 specific assets per page (filename + what is actually pictured) in the storyboard's Asset Audit section. Never decide from `asset-descriptions.md` or filenames alone, and never use contact sheets or scroll screenshots in the video itself — they are for browsing, with grid labels and raw captures baked in.
2. As beats are written, mark each candidate asset USE (it appears in a beat's HTML) or SKIP with a one-sentence reason naming the storyboard moment that failed to find a use for it. "Doesn't fit" is not a reason. If the final beat list uses under ~30% of relevant captured assets (anything except the favicon and tiny UI icons), revisit before proceeding.
3. At least one beat uses the brand's signature visual — hero illustration, hero photograph, or signature diagram, not the logo — unless the concept genuinely excludes it and the audit says why.
4. Never rebuild in CSS a diagram or illustration whose real captured SVG is in `capture/assets/`. The reverse holds for product UI: dashboards, kanban, chat, terminals, file trees, calendars, and pricing cards are composed from divs with the brand's real data, not pasted from screenshots.

## Technique-pick checklist — before writing beat copy

For every planned beat, name **2–4 techniques** it will use, picked from [capabilities.md](capabilities.md) and [techniques.md](../../hyperframes/references/techniques.md). A beat with one technique is a slideshow frame; if you cannot name two, redesign the beat. **Customize is the deliverable** — brand colors, real content, narration-sync timing. Generic "show the kanban" with no techniques, no customize plan, and no brand-specific data is lazy thinking. A worked example is in [step-3-examples.md](step-3-examples.md).

## Per-beat direction

Each beat is a shot, not a layout: write what the camera does and what the frame reveals. Shot types, camera moves, forbidden webpage patterns, motion verbs, and the full field format are in [step-3-shot-grammar.md](step-3-shot-grammar.md). Every beat specifies:

1. **Shot type** in the header (extreme close-up / close-up / medium / wide / over-the-shoulder / Dutch). Wide is the rare establishing shot; most beats are close-ups.
2. **Camera move** with start and duration (dolly, push, parallax pan, orbit, rack focus). Elements that only animate in and sit still make a webpage.
3. **Depth** — foreground / midground / background and their parallax.
4. **Magnitudes that read at video scale** — 30px+ moves, scale ≥0.05, opacity ≥0.5; sizes as frame-fill percentages, not pixels.
5. **Purpose** — what the viewer feels or notices.
6. **Concept, VO cue, visual description** — relation to previous/next beats, narration line, cinematic layered description. A primary captured asset is named with frame-fill % and text placed in its safe zones.
7. **Composition + Accents** — composed load-bearing scene (markup, cited techniques, key events, brand colors, real data) plus any accent (`capture/assets/<filename>`, position, opacity, treatment, motion; most beats 0–1). A primary asset goes under Composition, not Accents.
8. **Text Animations** — specific effect ID per element. **Beat Timing** — transition-in time (0 for beat 1) and GSAP duration, becoming `data-start`/`data-duration` in Step 5.
9. **Animation Sequence spanning the whole beat** — nothing unchanged >~2s; continuous drift/breathe/pulse/parallax; precise feel mapped to easing ("snappy overshoot" → back.out, "slow heavy drift" → power1.inOut).

Standing rules for beats:

- **Transitions:** shader for hero reveals, logo unveils, and wow moments; CSS crossfade for continuous motion and editorial pacing; hard cut for rapid-fire lists, percussive edits, and comedy timing.
- **Rhythm:** declare it before implementing (e.g. fast-fast-SLOW-fast-SHADER-hold), from the brand and content, not a template. Beat count, duration, and architecture come from the pacing decision.
- **Cut to the narration:** 22 seconds of audio means a 24-second video with a 2-second CTA hold, not 30 seconds with dead silence.
- **Layer primitives freely** — HTML/CSS, SVG, WebGL/canvas, Three.js, captured art and photography, kinetic type, Lottie — alive in every frame, like a physical world. Narrow no-go: a product-UI screenshot as load-bearing/full-bleed content (the slideshow pattern).
- **Opener default: a punch that stops scrollers.** Even a cinematic video starts with a flash, shader bloom, logo strike, kinetic word build, or particle burst landing inside the first 1.0–1.5 seconds. Plan the opener as the most ambitious beat, not the gentlest; slow intros are for prestige trailers.
- **CTA beats are not "logo + tagline + done."** Make the logo entrance an event (SVG path draw, scale with overshoot), keep continuous background motion, and hold only 2–3 seconds after the last spoken word.

### Architecture constraints

Except Fast pacing's stacked beats, each beat is an independent composition (`compositions/beat-N.html`) sharing no state, WebGL context, Three.js scene, or DOM. Nothing persists across beats: an apparently continuous MacBook is recreated by each beat at the same position/rotation, and the storyboard says so. Each Three.js beat has its own renderer, scene, and camera. Shader transitions happen between beats in `index.html`, never inside one.

**Device mockups use the registry block.** For a MacBook or iPhone, install `vfx-iphone-device` (`npx hyperframes add vfx-iphone-device`): iPhone 15 Pro Max and MacBook Pro GLTF models with live HTML-in-canvas screens, camera choreography, and glass lens morphing. Do not hand-code a Three.js device scene; hand-coded versions consistently produce broken screen textures, wrong UV flipping, and path resolution bugs.

**HTML-in-canvas is planned here, built in Step 5.** `drawElementImage` captures live HTML/CSS as a 60fps GPU texture for 3D geometry, WebGL shaders (liquid glass, shatter, portal, noise), and post-processing (bloom, depth-of-field, grain, grading). Name the beats that deserve it over standard GSAP; Step 5 reads [`html-in-canvas-patterns.md`](../../hyperframes/references/html-in-canvas-patterns.md). No API details here.

### SFX assignment

SFX are assigned in the storyboard; Step 5 implements them and makes no SFX decisions. Read the manifest first (`find "$HOME" -path '*/website-to-video/assets/sfx/manifest.json' -maxdepth 10 2>/dev/null | head -1`, or a local `sfx/manifest.json` if already copied), then specify per beat the exact file, time, volume, and visual moment. Most beats need zero SFX, one is typical, and SFX never sit on shader transitions. Placement by sound type (impact peaks at the start, riser peaks at the end, volume 0.2–0.3 under narration, `data-duration` always the full manifest duration) is in [step-3-asset-audit-and-sfx.md](step-3-asset-audit-and-sfx.md).

## Brand accents pass — last creative decision

After beats are written, decide which assets accent beats carried by another primitive. Last on purpose: assets serve concept-defined beats and do not seed them. Wanting a beat because an asset looks cool means the asset is storyboarding — rewrite from the message.

Two defaults, each skippable when the concept calls for it: **brand mark in opener and closer** (skip a deliberate delayed reveal or redundancy against hero art), and **the signature visual somewhere** — gradient, illustration, UI mark, wordmark, color, or photograph a brand-knower would call "that's them," found in Step 0. If absent, ask whether the video still feels like this brand.

Beyond the defaults, 2–4 accents across the whole video, each answering "more this brand, or filler?" Print the accents table (format in [step-3-asset-audit-and-sfx.md](step-3-asset-audit-and-sfx.md)), SKIP where a composed equivalent wins, update each beat's Accents, and put the production file tree ([step-3-shot-grammar.md](step-3-shot-grammar.md)) at the storyboard's bottom.

## Write the narration script — same step

Script and storyboard are one step: as each beat is written, write its narration line, then assemble the VO cues into `SCRIPT.md` in the project directory. The script serves the storyboard — words fit the visual plan, not the reverse. Reference real features, stats, and components from `capture/extracted/visible-text.txt` with exact numbers.

Length follows the creative direction, not a formula: a cinematic video might carry 40 words across 30 seconds, a rapid feature showcase 100 words in 30 seconds. Some beats are narrated, some pure visual. The constraint is no dead silence where nothing is happening; a beat without narration needs visuals carrying the viewer's attention.

- ~2.5 words/sec at natural pace: 15s ≈ 37 words, 30s ≈ 75 words.
- Contractions ("it's", "you'll"); read it aloud and rewrite anything robotic.
- Numbers as spoken: `$1.9T` → "nearly two trillion dollars", `API` → "A P I", `10x` → "ten times".
- Hook first — bold claim, provocative question, contrast, or shocking number. Never "Welcome to..." or "Introducing...".
- Structure: Hook → Story → Proof → CTA. 15s ads can skip Story.

## User review gate

Present the storyboard and script together; they are coupled and the user judges them as one plan. Summarize rather than dumping `STORYBOARD.md` — a beat-by-beat overview scannable in 30 seconds:

> **Here's what I've planned for your [duration] [type]:**
>
> **Beat 1 (0:00–0:04):** [one sentence — what happens visually + what the narration says]
> **Beat 2 (0:04–0:10):** [one sentence]
> **Beat 3 (0:10–0:18):** [one sentence] _(hero beat — 3D MacBook reveal with bloom effect)_
> ...
> **Beat N (closing):** [one sentence — CTA/logo]
>
> **Style:** [dimension summary — e.g. "Cinematic pacing, dark mood, dramatic transitions for hero, clean for the rest"]
> **Narration:** [first and last line of the script]
> **Total duration:** [X]s with [N] beats
>
> **Does this match what you envisioned?** I can adjust beats, pacing, specific effects, or the script tone. Or if this looks good, I'll proceed to voice generation.

Approval proceeds to Step 4. Specific feedback ("make beat 3 longer", "faster opening", "no typing effect") updates both files and is re-presented. A major direction change ("more playful, not cinematic") revisits Step 2's brief and rewrites the storyboard. Iterate until the user is satisfied; this is the cheapest place to change anything.

**Gate:** both `STORYBOARD.md` and `SCRIPT.md` exist and the user has explicitly approved the plan. **Autonomous mode exception:** if the user signaled it in Step 2 ("surprise me", "decide for me", "just build it"), skip the approval wait, present the summary as a heads-up, and proceed straight to Step 4.

## Detail Files

- `~/workspace/custom-skills/website-to-video/references/step-3-asset-audit-and-sfx.md` — full asset-audit procedure and audit block, brand-accents table format, and SFX placement/volume/duration rules; open with `muse.read` before writing beats and again for the accents pass.
- `~/workspace/custom-skills/website-to-video/references/step-3-shot-grammar.md` — shot-type and camera-move tables, forbidden webpage patterns, motion verbs, full per-beat field format, and the production file tree; open with `muse.read` when writing beats.
- `~/workspace/custom-skills/website-to-video/references/step-3-examples.md` — worked technique-pick example and two full production beats (light-ball opener, orbital-letters close) showing the expected specificity; open with `muse.read` when a beat spec needs a concrete model, without copying their concepts.
