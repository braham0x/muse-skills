# FLUX Best Practices

Black Forest Labs, version 1.0.0, January 2026. Prompting and workflow guide for agents using FLUX.2 and FLUX.1: text-to-image, image-to-image editing, JSON structured prompting, hex colour, typography, and multi-reference editing. Model and pricing facts below are that January 2026 snapshot — verify current pricing at https://bfl.ai/pricing before quoting a cost. Full examples, vocabularies, and templates live in the detail files at the end; open the relevant one before doing that kind of work.

## Core principles

- **No negative prompts.** FLUX does not support them, and naming an unwanted element can make the model focus on it. Describe what you want instead: identify the unwanted thing, ask what would be there instead, and describe that. Not "a portrait of a woman, no glasses, no hat, no makeup" but "a portrait of a woman with natural skin, clear face, bare head, visible eyes".
- **Structure:** `[Subject] + [Action] + [Style] + [Context] + [Lighting] + [Technical]`. Expanded: main subject, attributes (details, clothing), action/pose, environment, style/medium, lighting, composition, technical (camera, lens, film stock).
- **Specific prose, not keyword lists.** "woman, portrait, beautiful, blonde, studio, 8k, detailed" underperforms a descriptive sentence. Specificity is the difference between "a cat sitting" and a fluffy orange tabby with green eyes on a vintage velvet armchair in golden-hour light through lace curtains, shallow depth of field, medium format film.
- **Always specify lighting** — it has the single greatest impact on quality. Name source, quality, and mood (golden hour, overcast diffusion, softbox, rim light, Rembrandt, volumetric fog, neon glow, chiaroscuro…; full vocabulary in the detail files).
- **Front-load what matters.** FLUX prioritises earlier elements: "A knight in shining armor stands in a forest, soft dappled lighting…" beats leading with the forest.
- **Length:** 30–80 words is the sweet spot (FLUX handles up to 512 tokens). Too short is generic; too long is unfocused.
- **Iterate one element at a time:** core subject and action → style and medium → lighting and atmosphere → technical details → refine from results.

## Choosing a model

| Priority | Model |
|---|---|
| Speed | FLUX.2 [klein] |
| Quality | FLUX.2 [max] |
| Balance / production | FLUX.2 [pro] |
| Typography | FLUX.2 [flex] |
| Image editing | FLUX.2 [klein], [pro], or [max] with reference images |
| Local / free | FLUX.2 [dev] |
| Inpainting | FLUX.1 Fill |

All FLUX.2 models natively do both text-to-image and image-to-image editing via reference images — provide the source image(s) as references and describe the change. Prefer FLUX.2 over FLUX.1 Kontext for editing. Rate limits: FLUX.2 allows 24 concurrent requests; FLUX.1 Kontext Max only 6.

### FLUX.2 family

| Model | Best for | Speed | Reference images |
|---|---|---|---|
| [klein] 4B/9B | Rapid prototyping, previews, high volume, quick edits | Fastest (4B), very fast (9B) | Up to 4 |
| [pro] | Production, batch, template pipelines | Medium | Up to 8 |
| [flex] | Typography, signage, posters, UI mockups | Medium | Up to 8 |
| [max] | Hero images, character consistency, complex edits, real-time grounding search | Slowest | Up to 8 via API, 10 in playground |
| [dev] | Local development, fine-tuning experiments | Varies | Varies |

- **[klein]:** sub-second generation, speed over maximum detail, and **no prompt upsampling** — be descriptive yourself. Narrative prose like a novelist, subject front-loaded, lighting emphasised heavily, 40–70 words.
- **[pro]:** quality/speed balance, consistent output, supports prompt upsampling (enable it), good for template-based prompt systems.
- **[flex]:** superior text rendering, multiple text elements, adjustable steps (1–50) and guidance (1.5–10); prompting rules under Typography below.
- **[max]:** highest detail and coherence, best editing consistency, strongest prompt following, vast world knowledge, and grounding search for current events ("news photo of [recent event]"). Pair descriptive prose with technical specification: camera and lens, aperture/focal length, film stock or sensor character (e.g. Hasselblad X2D, 90mm f/2.8 at f/4, Kodak Portra 400).
- **[dev]:** open weights on Hugging Face, ~13GB VRAM recommended, free for non-commercial use, full control and offline capability, undistilled base variants for fine-tuning; check the licence before commercial use. Prompt as for [pro].

Use-case picks: ideation/mood boards → [klein]; production marketing → [pro]; hero/premium → [max]; typography → [flex]; character consistency → [max] or [pro]; retouching/style transfer → [klein]/[pro]/[max]; real-time information → [max]; local testing → [dev].

Pipelines worth reusing: editorial with typography — [max] base image, then [flex] text pass. Character series — [max] reference, [max]/[pro] variations from references, [klein] for quick iteration. E-commerce — [pro] bulk generation, [pro]/[klein] colour/angle variations from references, [flex] promotional text.

### Pricing (January 2026 snapshot)

1 credit = $0.01. FLUX.2 is megapixel-priced: cost in cents = `(firstMP + (outputMP-1) × mpPrice) + (inputMP × mpPrice)`.

| Model | 1st MP | +MP | 1MP text-to-image | 1MP image-to-image |
|---|---|---|---|---|
| FLUX.2 [klein] 4B | 1.4¢ | 0.1¢ | $0.014 | $0.015 |
| FLUX.2 [klein] 9B | 1.5¢ | 0.2¢ | $0.015 | $0.017 |
| FLUX.2 [pro] | 3¢ | 1.5¢ | $0.03 | $0.045 |
| FLUX.2 [max] | 7¢ | 3¢ | $0.07 | $0.10 |
| FLUX.2 [flex] | 6¢ | 6¢ | $0.06 | $0.12 |
| FLUX.2 [dev] | — | — | Free | Free (local, non-commercial) |

FLUX.1 per image: Kontext [pro] $0.04, Kontext [max] $0.08, FLUX1.1 [pro] $0.04, 1.1 [pro] Ultra $0.06 (ultra high-resolution), 1.1 [pro] Raw $0.06 (candid photography feel), Fill [pro] $0.05, FLUX.1 [pro] $0.05.

### FLUX.1 family (legacy)

- **FLUX1.1 [pro]:** text-to-image, strong prompt adherence, production-grade; FLUX.2 [pro] improves on it.
- **FLUX.1 Kontext:** context-aware editing; preserves unedited regions, style transfer, object modification. Simple direct instructions, be explicit about what must not change, start simple and build complexity, specify style preservation.
- **FLUX.1 Kontext Max:** up to 10 reference images, complex composition and character consistency; reference images by number, state which elements come from which image, plan references carefully.
- **FLUX.1 Fill:** inpainting — clean object removal, background completion, texture-aware seamless blending. Describe what fills the masked area plus surrounding context, texture/pattern continuation, and lighting consistency.

## Text-to-image

Apply the core structure, then add craft detail only where it serves the image: subject attributes and materials (weathered brass, patina, snow-dusted fur), style/medium (80s film grain and warm cast; anime cel shading), portrait lighting (Rembrandt 45° key, butterfly overhead, split 90°, loop), camera bodies (Hasselblad X2D medium format, Canon 5D Mark IV, Leica M10, iPhone 15 Pro computational look), lenses (85mm f/1.4 portrait bokeh, 24mm f/2.8 environmental, 50mm f/1.2, 135mm f/2 compression, macro, tilt-shift), settings (f/1.4 shallow to f/16 maximum sharpness; ISO 100 clean, ISO 3200 grain), framing (extreme close-up → establishing shot), angle (eye level, low = imposing, high = diminished, Dutch = tension, bird's/worm's eye), and composition (rule of thirds, centred symmetry, leading lines, frame within frame, negative space). Worked examples for editorial portrait, product, landscape, and architecture are in `~/workspace/custom-skills/flux-best-practices/rules/t2i-prompting.md`.

## Image-to-image editing

Pass source images as references — URLs directly in `input_image` (and `input_image_2`, etc.) are preferred over base64; the API fetches them. Reference limits are in the FLUX.2 table above.

- Simple, direct, single-change instructions work best: "Add snow to the ground", "Age the person to appear 20 years older", "Swap the coffee mug for an ornate teacup with floral pattern".
- State what changes **and what stays**: "Transform the daytime photo to nighttime, maintaining the exact composition, colors of the subject's outfit, and lighting direction"; preserve style explicitly ("…while preserving the painting's impressionist brushwork and color palette").
- Be specific about scope and quality: not "make it look better" but "increase contrast, add warm color grading, sharpen details"; not "change the background" but name the replacement and what is maintained.
- For dramatic transformations, edit sequentially rather than in one mega-prompt (e.g. modern office → Victorian library: furniture, then fireplace, then candlelit lighting, then vintage sepia photograph).
- Start simple, reference existing elements, iterate in small edits, preserve deliberately.

## Multi-reference editing

Describe relationships naturally and index precisely: "The person from image 1 is sitting at the cafe table from image 2, wearing the outfit from image 3, with the warm lighting style of image 4." Give each image a clear role (identity, pose, style, environment) and specify exactly how elements relate — do not assume. Patterns: character consistency ("the same person from image 1, now…", including sequential scenes), style transfer, pose guidance, object composition, background replacement with matched lighting, two characters and group shots arranged left to right, selective attribute transfer (face/hairstyle/outfit/pose from different images), and collage inputs for layout guidance.

Use high-quality, clear, well-lit, lightly processed references. Keep lighting direction consistent across combined elements. Watch total resolution: on [pro] API the limit is 9MP total (input images + output), so a 1MP output comfortably allows up to 8 references.

Troubleshooting: elements not transferring → be more specific, index explicitly, reduce reference count/complexity. Inconsistent blending → specify lighting consistency, element interaction, and a unifying style reference. Identity drift → emphasise key identifying features, use "maintaining exact likeness", supply multiple angles of the subject.

## JSON structured prompting

Use JSON as the planning/template layer for multiple characters with distinct attributes, precise spatial positioning, complex composition, reproducible template-based prompts, programmatic generation with variable substitution, and production workflows. Define explicit spatial relationships; keep scene, subjects, style, and technical separate; give interacting subjects IDs; use consistent terminology; specify everything rather than assuming; version templates for reproducibility; then **flatten the JSON into flowing prose** for the actual prompt. Templates for subjects/scene/technical and composition (layout, focal point, foreground/midground/background depth layers with focus) are in `~/workspace/custom-skills/flux-best-practices/rules/json-structured-prompting.md`.

## Hex colour

FLUX supports `#RRGGBB` for brand-accurate colour. Rules: always pair the code with a colour name (`#FF6B6B (coral pink)`, never the code alone); bind each colour to a specific object ("smartphone with a #1DA1F2 (Twitter blue) case on a #14171A (near black) matte surface"); keep the palette to 3–5 colours; specify gradients by start and end colours; name the scheme when it helps (complementary, analogous, triadic, monochromatic).

Troubleshooting: inaccurate colour → add the name, bind to the exact object, use fewer colours. Colour bleeding → delineate objects spatially ("the LEFT chair in #…"). Muddy colours → check the hex, choose lighting that will not shift colour, emphasise with "maintaining exact color #XXXXXX". Example palettes and a brand-colour reference list (verify against current brand guidelines before use) are in `~/workspace/custom-skills/flux-best-practices/rules/hex-color-prompting.md`.

## Typography and text

Use FLUX.2 [flex] when text must be readable. Always quote the exact text (`"HELLO WORLD"`, not HELLO WORLD); specify font style (bold sans-serif, elegant cursive, classic serif, monospace, display lettering — be as specific as "bold geometric sans-serif similar to Futura", never "a nice font"); describe size hierarchy (large headline above smaller subtext); indicate placement (centred in window, above doorway, bottom right, upper third); and front-load the text description early in the prompt.

[flex] parameters: higher steps (30–50) improve text quality, lower (10–20) are faster; higher guidance (6–10) follows the prompt strictly, lower (1.5–4) is more creative. Clean typography: steps=50, guidance=7. Artistic text: steps=30, guidance=4.

Troubleshooting: misspellings → keep text short (1–4 words), common words, repeat the exact text. Illegible → larger text, simpler sans-serif, high contrast, [flex]. Text missing → front-load it, quote it, specify placement, reduce other prompt complexity. Font styles, treatments (neon, metallic 3D, embossed, outlined, gradient), layouts, and worked poster/book/magazine/signage/business-card examples are in `~/workspace/custom-skills/flux-best-practices/rules/typography-text.md`.

## Positive alternatives (quick reference)

| Instead of | Use |
|---|---|
| no people / crowds | empty, deserted, solitary, quiet, secluded, isolated subject, clean background |
| no makeup / blemishes / wrinkles | natural skin, bare/fresh-faced, clear smooth complexion, healthy glow, youthful skin |
| no glasses / hat / jewelry | visible eyes, unobstructed gaze, bare head, visible hair, minimal/unadorned |
| no colour / bright colours | monochrome, black and white, grayscale, muted/subdued/desaturated, earth tones, soft pastels |
| no text / watermark / logos | clean unmarked surfaces, text-free, pristine, unbranded, plain |
| not modern / no CGI / not cartoonish | traditional, classical, vintage, historical, photorealistic, natural, lifelike |
| no blur / noise / artifacts | sharp focus, crisp, tack-sharp, clean image, smooth gradients, low ISO, pristine, flawless |
| no cars / buildings / furniture | pedestrian walking street, car-free zone, open landscape, wilderness, empty bare room, minimalist interior |
| no rain / clouds / dark | clear blue cloudless sky, dry sunny day, well-lit, bright daylight, illuminated, luminous |
| no distractions / clutter / busy | clean focused composition, solid background, isolated subject, organised, minimal, streamlined, focused |
| no artificial | natural, organic, authentic |

Full tables with worked rewrites are in `~/workspace/custom-skills/flux-best-practices/rules/negative-prompt-alternatives.md`.

## References

- https://docs.bfl.ai
- https://bfl.ai
- https://bfl.ai/pricing

## Detail Files

- `~/workspace/custom-skills/flux-best-practices/rules/core-principles.md` — core principles with lighting vocabulary and worked prompt examples; open when drafting or fixing a general prompt.
- `~/workspace/custom-skills/flux-best-practices/rules/model-selection-guide.md` — model selection by speed, quality, cost, and use case, with pipelines; open when choosing a model or estimating cost.
- `~/workspace/custom-skills/flux-best-practices/rules/flux2-models.md` — per-variant FLUX.2 characteristics, prompting styles, and examples; open when prompting a specific FLUX.2 model.
- `~/workspace/custom-skills/flux-best-practices/rules/flux1-models.md` — FLUX.1 [pro], Kontext, Kontext Max, and Fill detail; open for legacy models or inpainting.
- `~/workspace/custom-skills/flux-best-practices/rules/t2i-prompting.md` — text-to-image framework, subject/style/lighting/camera/composition vocabularies, worked examples; open when building a generation prompt.
- `~/workspace/custom-skills/flux-best-practices/rules/i2i-prompting.md` — image-to-image edit types, preservation phrasing, sequential editing; open when editing an existing image.
- `~/workspace/custom-skills/flux-best-practices/rules/multi-reference-editing.md` — multi-reference patterns, roles, resolution limits, troubleshooting; open when combining reference images.
- `~/workspace/custom-skills/flux-best-practices/rules/json-structured-prompting.md` — JSON templates for subjects, scene, technical, and composition; open for complex or templated scenes.
- `~/workspace/custom-skills/flux-best-practices/rules/hex-color-prompting.md` — hex colour examples, schemes, brand-colour reference, troubleshooting; open for brand-accurate colour.
- `~/workspace/custom-skills/flux-best-practices/rules/typography-text.md` — font styles, text treatments, layouts, [flex] settings, worked examples; open when the image contains text.
- `~/workspace/custom-skills/flux-best-practices/rules/negative-prompt-alternatives.md` — full positive-rewrite tables and examples; open when a prompt contains "no…" phrasing.
- `~/workspace/custom-skills/flux-best-practices/rules/_sections.md` — section ordering and impact levels for the rule files; open when maintaining this skill.
