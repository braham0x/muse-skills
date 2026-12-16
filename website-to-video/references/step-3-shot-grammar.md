# Step 3 Detail: Shot Grammar and Beat Format

Open this when writing beats in Step 3. It holds the shot-type and camera tables, the forbidden webpage patterns, and the full per-beat field format that [step-3-storyboard.md](step-3-storyboard.md) summarizes.

## Shot types

Every beat header declares its shot type in the first line. A beat is a shot, not a layout: write what the camera does and what the frame reveals, not what is positioned where on a page.

| Shot                  | Use for                                                                                  | What the frame contains                                               |
| --------------------- | ---------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| **Extreme close-up**  | a single card / number / character / cursor / button as the entire subject               | one element fills 60–90% of frame, everything else blurred or absent  |
| **Close-up**          | a small UI region (a single column, a card stack, a chart, a code block)                 | the subject fills 40–60% of frame with depth-layered context behind   |
| **Medium**            | a section of UI — kanban with 3 columns, chat with 3 messages, dashboard with 2-3 panels | the subject fills 60–80% of frame, edges of nearby UI bleed in        |
| **Wide**              | full UI assembly visible — only when the WHOLE thing is the point                        | full UI at 70–90% scale with deliberate negative space                |
| **Over-the-shoulder** | viewer "behind" the user — cursor / hands / device foreground, UI midground              | foreground element bottom 1/3, UI fills upper 2/3 with parallax depth |
| **Dutch angle**       | tension, urgency, "something's off"                                                      | the frame is tilted 4–8°, content composed to feel unstable           |

The wide-shot trap: every beat at wide framing looks like a screenshot in CSS. A product-demo video is mostly close-ups, with medium shots next, and wide and extreme close-up as the rare establishing and punctuation shots (roughly 60% close-up, 20% medium, 10% wide, 10% extreme close-up). Wide is not the default.

## Camera moves

In website thinking, elements animate in and then sit still while the user reads. In video thinking, the camera moves through the scene and the composition shifts. Every beat needs at least one camera-style move:

- **Dolly in** — composition scales 1.0 → 1.08 over the beat duration, slight x/y drift
- **Dolly out / pull-back** — composition scales 1.15 → 1.0, revealing more context
- **Push** — fast scale-up (1.0 → 1.05, ~0.5s power3.out) on a key moment
- **Parallax pan** — background drifts opposite to foreground at different speeds
- **Orbit** — the subject rotates in 3D, or the camera circles it
- **Rack focus** — blur shifts from one element to another (background blurs as foreground sharpens)

A beat with no camera move, where elements only animate inward at the start, reads as a webpage with entrance animations.

## Forbidden patterns

Refuse to write any beat that includes:

- **macOS / browser window chrome** as a frame around the content — traffic-light dots, URL bars, browser tabs, breadcrumbs — unless the beat is specifically about that chrome.
- **Sidebars, navigation rails, page headers, page footers** unless the beat demonstrates navigation as its concept.
- **Centered card / panel / window with 60–120px margin on all sides** — the standard webpage layout. Videos use the full frame and meaningful negative space.
- **"Hold with breathing" micro-animations** where elements move y: ±1–2px or scale 1.01 — invisible at video resolution.
- **Settled holds longer than 1.5s** with no continuous camera or compositional change. Fix with camera dolly, depth-layer parallax, or new sub-elements entering mid-beat.
- **Hover-state demonstrations** — videos have no hover. Show the before and after as discrete frames.
- **Tooltips and modal cards "for context"** that explain what something is. Videos communicate through visual language, not popup hint text.

## Motion verbs

Every animated element gets a motion verb, picked from the beat's concept rather than an energy bucket:

- **Impact:** SLAMS, CRASHES, PUNCHES, DROPS, SHATTERS
- **Directional:** SLIDES, PUSHES, WIPES, CUTS
- **Reveals:** DRAWS, FILLS, GROWS, ASSEMBLES, COUNTS UP
- **Organic:** FLOATS, DRIFTS, BREATHES, PULSES, ORBITS
- **Mechanical:** TYPES ON, CLICKS, LOCKS IN, SNAPS, STEPS

## Per-beat fields

Each beat is a world, not a layout: write what the viewer experiences before writing CSS specs. Specify visual sizes as frame-fill percentages, not pixels ("product screenshot fills 80% of frame", not "600px wide card").

### Concept

What this scene represents in terms of the previous and next scenes — a specific idea and logic, not "show features". The concept drives every technical decision.

### VO cue

Which narration line plays over this beat, written with the whole narration's flow in mind.

### Visual description

What the viewer sees, described cinematically with camera language (pan, zoom, drift, settle), in foreground / midground / background layers happening simultaneously. When a captured asset is the primary visual (logo opener or closer, hero illustration with parallax, hero photograph with motion treatment, gradient as full-bleed background), specify the asset, its frame-fill percentage, and where text and labels go relative to its safe zones. Do not center text over busy product UI. Never paste a product-UI screenshot as full-bleed beat content; captured logos, illustrations, hero art, and photography are fine as primary visuals when the concept calls for them.

### Composition + Accents

**Composed (load-bearing — what carries the beat):** the UI, element, or scene built from scratch — markup structure, the techniques powering it (cite [capabilities.md](capabilities.md) sections and [techniques.md](../../hyperframes/references/techniques.md) entries), and key animation events. Brand-inflect it: brand colors from DESIGN.md, real product data (project names, real metrics, real copy — not placeholder labels), narration-sync moments.

**Accents (decoration only):** optional; most beats need 0–1. Format: `capture/assets/<filename>` — position, opacity, treatment, motion (for example `capture/assets/logo.svg` — top-left, 60×60, fades in at 0.4s, breathes during hold). Common uses: brand logo stamped on a UI beat, hero illustration as a depth layer behind kinetic type, gradient image as ambient background wash. When the captured asset is the primary visual, document it under Composition, not here. If a beat has no obvious accent need, leave Accents blank.

Write this section for the project's actual brand and audited assets, not from memory.

### Text Animations

Every text element names a specific effect ID from [`../../hyperframes/references/text-effects.md`](../../hyperframes/references/text-effects.md) (locate it with `find "$HOME" -path '*/hyperframes/references/text-effects.md' -maxdepth 10 2>/dev/null | head -1` if the relative path fails). The catalog lists 24 effect IDs from the separate `pixel-point/animate-text` skill; pick what fits the brand and the beat's mood, and do not default to the same effect every beat.

```
- main headline: [effect-id]
- eyebrow label: [effect-id]
```

At build time the sub-agent loads `/animate-text` and reads each named effect's spec from `.agents/skills/animate-text/assets/effects/<id>.json`. No creative decisions at build time — just spec retrieval and implementation.

### Beat Timing

Two numbers Step 5 needs for `data-start` and `data-duration`:

- **HyperShader transition in at:** `[time]s` — the `time:` value in the transitions array for the transition into this beat, or 0 for beat 1.
- **GSAP timeline duration:** `[duration]s` — how long the beat's internal animations run, when the last tween ends.

Example: `Transition in at: 4.2s · GSAP duration: 5.5s` → Step 5 sets `data-start="4.2" data-duration="5.5"`.

### Animation Sequence

The sequence spans the entire beat. A beat is a scene with internal life, not a single entrance followed by a static hold: new elements appear, existing elements transform, the camera drifts, details reveal, sub-moments unfold. Events only in the first 2 seconds of a longer beat leave dead air. Nothing sits unchanged for more than ~2 seconds; anything on screen gets continuous motion (drift, breathe, pulse, parallax).

Describe the feel precisely so the easing follows: "snappy overshoot bounce settling into place" → back.out; "slow heavy drift" → power1.inOut. Vague adjectives are useless.

## Production architecture

Include this file tree at the bottom of the storyboard:

```
project/
├── index.html                    root — VO + underscore + beat orchestration
├── DESIGN.md                     brand reference (from Step 1)
├── SCRIPT.md                     narration text (from Step 3)
├── STORYBOARD.md                 THIS FILE — creative north star
├── transcript.json               word-level timestamps (from Step 4)
├── narration.wav                 TTS audio (from Step 4)
├── capture/                      captured website data (from Step 0)
│   ├── screenshots/
│   ├── assets/
│   │   ├── svgs/
│   │   ├── fonts/
│   │   ├── lottie/
│   │   └── videos/
│   ├── extracted/
│   │   ├── tokens.json
│   │   ├── design-styles.json
│   │   ├── visible-text.txt
│   │   ├── asset-descriptions.md
│   │   ├── animations.json
│   │   ├── assets-catalog.json
│   │   └── detected-libraries.json
│   ├── AGENTS.md
│   └── CLAUDE.md
└── compositions/
    ├── beat-1-hook.html
    ├── beat-2-features.html
    ├── ...
    └── captions.html
```
