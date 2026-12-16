# Chroma Key & Alpha Cleanup — sprite-gen reference

> Owns: Choosing the chroma key and diagnosing alpha cleanup after extraction · Index: [docs/README.md](README.md)

> `SKILL.md` 허브에서 분리한 시나리오 상세. 크로마 키를 고르거나(특히 소재색이 키와 인접할 때), 추출 후 소재색 손실을 진단할 때 이 문서를 따른다. 분기표 SSoT 는 image-gen SKILL.md 최상단 게이트이고, 이 문서는 그 규칙의 sprite-gen 쪽 상세다.

## Why the extractor unmixes instead of peeling (from the README, 2026-09-09)

The extractor keeps chroma cleanup deterministic: soft-alpha unmix preserves antialiased hair strands and thin outlines instead of peeling them away before coverage can be solved. Full-body illustration/pixel-art comparisons on both keys (source, v1.12.0 peel, v1.13.0 unmix/binarized) are in [chroma-examples.md](chroma-examples.md).

![chroma peel before and after — illustrated hair strand](assets/chroma-peel-illustration-before-after.png)

![chroma peel before and after — pixel-art outline](assets/chroma-peel-pixelart-before-after.png)

## Key selection

`prepare_sprite_run.py` chooses a chroma key by sampling the base image unless the request forces one. The generated character must not use the chroma color or chroma-adjacent colors.

**Choose the chroma away from the subject's dominant hue — do not blindly default to magenta.** The hard key erase is a color-distance ball (`--key-threshold`, default 96) around the key **and** around the background colour the generator actually painted (detected from the flat borders, `detect_background_key_rgb`; since 2026-09-11 — generators paint `#00FF00` as (8, 162, 24) or darker and the pure-key ball alone missed it): a subject color inside either radius is deleted no matter where it sits, so the darker the generator painted the key, the deeper into the key's dark variants (olive under green, plum under magenta) the erase reaches. Antialias fringe is not peeled; key/subject boundary blends are unmixed into despilled RGB + partial alpha near the keyed region (depths under Extraction below), deeper key-tinted *interior* subject colors (hot pink / purple under a magenta key) survive byte-identical, and small strongly key-tinted clusters buried inside the subject (generator spill) are despilled in place. Key choice still decides quality:

- Pink / purple / magenta-family subjects (꽃, 씨앗봉투) → use **green** `#00FF00`; their edge blend under a magenta key wastes real silhouette pixels.
- Deep-red / crimson / wine hair or clothing is **magenta-adjacent** (both high R). Use **green** for red/crimson/warm subjects.
- Green/teal/olive subjects → use **magenta**.
- Blue subjects → avoid cyan/blue keys; magenta or green.
- Both pink *and* green in one subject → pick the key farther from the larger/more important material, verify both survive after extraction, and prefer `--chroma-key auto` (distance-scored).

**The border and the interior answer different questions** (2026-09-12; green lean 2026-10-21). A flat border is already background evidence, so `detect_background_key_rgb` classifies border samples with the looser `is_border_key_candidate` — keyed channels lit, darkest unkeyed channel dark (< 64) and under 35 % of the brightest keyed channel, brightest unkeyed channel under half of it, no balance between keyed channels — while the interior rule `is_key_family` keeps balance ≥ 0.8. That split is what lets Grok's painted magenta (216, 46, 147) be detected as background while hot pink (250, 77, 150) and purple (213, 112, 246) inside the subject stay byte-identical (they also fail the border rule, on lit green). For green, the brightest-unkeyed-under-half bar accepts a screen leaning toward cyan (0, 200, 90) or yellow (90, 210, 0) — hue strictly between 90° and 150° — while magenta, with one unkeyed channel, is unchanged. The painted key's erase ball only reaches pixels carrying the signature or 8-connected to them through the ball (the antialiased rim); an isolated look-alike patch inside the subject is not erased. `cutout --key auto`, `video-canvas --key` and the `video-frames` residual/edge-contact split use the same border function, but the lean widens the ball/window/split only when the painted colour itself leans, and the detector reads the lean only second, only where the declared key's own cut would leave that one leaning background — everywhere else an image keys byte-for-byte as before the lean. Exact criteria, refused colours, the 12 %/2 % detector guards, bin-mean and second-colour guards, and worked colour examples: [chroma-border-lean.md](chroma-border-lean.md).

## `--chroma-key auto`

When unsure, let `--chroma-key auto` sample the base. It excludes the detected flat opaque chroma background from subject scoring, then scores candidates by distance from the remaining subject pixels. `auto` refuses a key whose nearest subject pixel falls inside the erase radius when a safer candidate exists, records candidate `score`, `min_subject_distance`, `clears_erase_radius`, and `background` metadata in the request, and warns (stderr) when no candidate clears the subject — so a small but critical feature (eyes, a gem, an ear lamp) under 1% of the pixels is not silently deleted. Only force a key when you know the subject hue is safely far from it. Verify after extraction that the dominant subject color survived — a black-where-it-should-be-colored frame means the key was adjacent to the subject.

## Extraction-side alpha cleanup

`extract_sprite_row_frames.py` owns alpha cleanup for sprite rows. Three passes, in order, then optionally `decontam` (below; on by default in `video-frames`/`video-set`, off elsewhere):

1. **Hard key cut** — pixels within `--key-threshold` of the key *or* of the painted background colour detected on the borders (`detect_background_key_rgb`; `background_key=` pins it explicitly) — and already-transparent input — are erased; alpha=0 pixels get their RGB cleared to `(0,0,0)` (no halo).
2. **Soft-alpha unmix** — key-tinted blends near the keyed region are separated into despilled RGB + **partial alpha**: `observed = (1-k)·subject + k·key` is solved from the key-tint score, so antialiased silhouettes keep their coverage ramp instead of collapsing into a binary staircase. In-band blends (inside `--fringe-key-threshold`) are eligible only at key-distance `<= 2`; out-of-band blends use `--fringe-unmix-reach` (default 4). This preserves deeper key-tinted material while fixing trapped blend pockets between hair strands.
3. **Trapped-spill despill** — a small connected cluster of key-tinted pixels (≤ `--spill-max-fraction` of the subject, default 0.005) containing at least one strongly tinted pixel is generator spill, wherever it sits: its color is corrected in place with alpha kept (no pinholes). Large key-tinted regions are intentional material and are never touched; marginally warm subject colors (skin) never qualify.

The unmix/spill tunables live in the run's `sprite-request.json` under `chroma` (`unmix_reach`, `spill_max_fraction`) — the extractor reads them from there, CLI flags override, and the effective values are written back to the request so every run records what produced it. Then it extracts connected components and writes fresh transparent cells. The pixel-unfake path is unaffected: it binarizes alpha downstream (α ≥ 128 → opaque), so soft-alpha input degrades gracefully. This is intentionally closer to hatch-pet than to simple `magick -transparent`.

If component extraction cannot find the declared frame count, the row is blocked. `--allow-slot-fallback` exists for explicit debugging only; it must be reported as `slots-explicit` and is not the default path.

## `chroma.mode: "ycbcr"` — chrominance-plane matting (opt-in)

Port of perfectpixel-studio's `chroma.go` (MIT, see NOTICE). The default RGB path classifies by RGB distance to the key, so a *shaded or gradient* key background (dark green under a green key) or JPEG 4:2:0 chroma noise can drift past the erase radius and survive. The ycbcr path ignores luma and separates on the CbCr plane, where shading does not move the key cluster:

1. **Key detection** — CbCr histogram *mode* of corner patches + thin borders (never a mean — a mean drifts on gradients); when enough border samples sit in the declared key's chroma family, that cluster wins outright.
2. **Soft matte** — Hermite smoothstep alpha ramp over CbCr distance (24 → 72).
3. **Despill** — subtracts only the key-direction chroma component inside the despill band; colors orthogonal to the key keep their saturation.
4. **Border flood fill** — 4-connected from the borders through lenient key-chroma pixels; interior key-family pixels (gems, highlights) never connect and survive.
5. **Self-diagnostic rematte** — an opaque-fraction spike (subject erased) or declared-key residue spike (background survived) triggers a rematte with the declared pure key; the better result wins and the fallback is reported via extraction warnings (never silent).
6. **Dots and pinholes** — on the winning matte, a lone pixel (opaque, no opaque pixel among its eight neighbours: `isolated_dots`) is erased and a clear pixel with seven or more opaque neighbours is filled; soft edges are left as they are. A pixel touching another only at a corner is joined to it, as in every component the engine reads. `isolated_dots` is the one judgment of a lone pixel: [`pixel-draw`](pixel-draw.md#gates)'s G5 counts a drawn grid's stray pixels by it.

Select with request `chroma.mode: "ycbcr"` or `--chroma-mode ycbcr`. **The default stays `"rgb"`**: on clean flat-key raws the RGB path's exact-solve unmix already removes key tint completely, while ycbcr's fixed-scale despill leaves a small tinted soft-edge halo — ycbcr is for degraded sources (shaded/gradient backgrounds, JPEG chroma noise), not a general upgrade.

## `decontam` — give the edge the subject's own colour back

The unmix assumes the subject's own colour carries no key tint (grey, white). A saturated subject breaks that: a crimson strand blended a third into green scores barely tinted, stays opaque and olive, and where the full spill pass reaches it the `1/(1-k)` gain of `despill_color` turns it orange. Video adds a second loss: H.264 4:2:0 has averaged the key into the chroma of every strand one or two pixels wide, though its luma survives at full resolution.

`decontam: "palette"` re-explains the edge after either matte. It learns a 32-colour palette from the subject's confident interior (opaque, deeper than 6 px) and fits every subject pixel within 6 px of the keyed background (the still fit also fits keyed pixels within 3 px of the subject, recovering a strand's faint flanks; the video fit fits subject pixels only and recovers no flank) as `observed = alpha · P + (1 − alpha) · B`, where B is the key background measured locally (mean of keyed pixels within 12 px), P is the palette colour whose line through B passes closest to the observation, and alpha is the projection onto that line. The colour written is P's chroma at the observation's luma: hue from the subject, light and shade from the pixel. When the subject owns no key-hued material (≤ 0.5 % of its interior carries the key hue, the same test `video-frames --spill auto` runs on its reference still), the palette is key-free, so the output cannot carry the key's hue and no channel is amplified. Interior pixels are never touched, `off` returns the engine's output byte for byte, and everything is deterministic (integer-exact or fixed float64; histogram k-means, greedy weighted farthest-point seed, fixed iterations, no new dependency).

Per pixel, in short: unexplained/proven subject colour keeps the engine's bytes (key-free palette caps leftover key hue, never raises it); a proven blend within the unmix reach (`chroma.unmix_reach`, default 4) gets alpha and colour, deeper in the 6 px band colour only; the still fit restores source colour/coverage where the matte changed the subject's own colour (notably gold/yellow since v2.10.2, which the RGB matte misreads as a green blend) and recovers keyed flank coverage chaining to the subject; the video fit keeps keyed pixels transparent, guards key-coloured parts and material behind the edge, and holds/blends/settles calls across frames so still edges do not sparkle. In `video-frames`' 4 px edge band a matte-transparent pixel stays transparent, so the pass adds no edge contact a clip would be refused for. The exact per-pixel table, hold/blend/settle constants, frame-edge and gold reasoning, licensing, measurements, warnings, performance and limitations are in [chroma-decontam-detail.md](chroma-decontam-detail.md). Headline measurement (procedural ground truth, green key): still key contamination 22.5 % → 0.03 % (RGB engine + still fit), strand recall 84.3 % → 99.0 %; video is less decisive and was benchmarked on green only, with no blocking defect known.

Three modes: `palette` runs the pass and fails loud where it cannot (no key hue, or no subject pixel deeper than 6 px to learn from); `auto` runs it wherever it applies and records why not elsewhere; `off` leaves the matte as it is.

| Entry point | Default | Flag |
|---|---|---|
| `sprite-gen cutout IMAGE` | `off` | `--decontam off\|auto\|palette` (chroma routes; on the white matte `auto` records that it has no key colour and `palette` is refused) |
| `sprite-gen gen … --transparent` | `off` | `--decontam off\|auto\|palette` (chroma strategy; `auto` leaves native alpha alone, `palette` is refused before the provider is called when it cannot apply) |
| `sprite-gen video-frames`, `video-set` | `auto` | `--decontam off\|auto\|palette` (where `auto` cannot run it leaves frames as keyed and records the reason; with brightness alpha `auto` means off and `palette` is refused) |
| row extractor (`extract`, `inspect`) | `off` | request `chroma.decontam`, or `--decontam` to override; written back to the request once in play |

Why those defaults: video defaults to `auto` because 4:2:0 chroma mixes the key into every 1–3 px strand (an olive rim on red hair over green with the pass off); stills stay `off` because the still measurements use a green key; the row extractor stays `off` because its frames are a derived cache `heal` re-derives from raw, so a changed default would silently rewrite every existing run, and pixel-art rows binarize alpha downstream anyway. Pass `--decontam off` on video when the subject owns key-coloured material that matters — its palette then includes that colour and edges may be repainted in it. Reports record what the pass did under `decontam`: mode, whether it applied (and why not), fit, the palette and its material spread, and changed / refit / tint / recovered / unexplained / restored pixel counts (video adds held/blending/settled and key-part/behind counters; `recovered_px` is 0 in video).

## The measured background: any flat colour, one matte

Owns the rule; the code is `sprite_gen/frames/measured_matte.py`, routed from `cutout.py`.

A model asked for a key background rarely paints the key (muted/deep green, off-cyan, grey; noise, gradient, shade round the subject, thin dark edge strips), and the chroma engine recognises only `is_border_key_candidate` or the pure key — before this matte such a background keyed against the pure key, nothing came off, and `cutout` still exited 0. No colour gets a route of its own; the measured matte reads the background off the image:

1. **Ring.** The colour is the mode of a ring just inside where an edge strip may reach (3 % of the short side, at least 2 px), refined to the mean of ring pixels within 24 of it; its spread is their largest channel deviation. A background holding under 20 % of the ring is refused.
2. **Background-like.** Within `max(26, 4 x spread)` on every channel of the colour, or, on a saturated background (chroma 40 and over), its hue in shade: within 30 degrees of its hue, at half its saturation or more, chroma over `max(20, 0.15 x its chroma)` at any brightness. A model shades green toward a deeper, purer green, not along the same RGB line, so shade is read in hue. Near-black lineart (chroma 10) is never shade.
3. **Edge strips.** A run of lines from an edge that are 60 % one colour and not background is a strip; its colour's pixels are keyed, a subject drawn over it keeps its own.
4. **Keyed.** Background-like pixels connected to the edges, read twice — the second time against the background's own colour nearby, so a gradient is followed. On a saturated background, enclosed pockets at least 5 px across (between arm and body, between hair strands) are keyed too; on a pale background they are not (they may be highlight or skin, the white matte's rule).
5. **Edge.** Within 2 px of the keyed set each pixel is unmixed between the local background and the nearest solid subject colour: alpha is its projection on that line, its colour the unmixed one (falling back to the subject colour as alpha drops). Subject pixels farther in are byte-identical.

Routing (`cutout`): a pure or recognised magenta/green background still goes to the chroma engine, a bright achromatic corner to the white matte, everything else to the measured matte; `--key measured` forces it. A magenta/green request whose background the engine does not recognise (`cutout.key_recognised`) is measured inside `extract_route`, so `video-canvas` repaints such a still to the exact key and `cutout` keys each frame of such a clip on its own; stats say `route: measured` with `chroma_key_painted` the measured colour. `video-frames` does not measure (`measure_unrecognised=False`): a clip is keyed from one exact key, so it still refuses a clip whose background the engine does not recognise and sends its still to `video-canvas`, which now normalises it. `cutout` fails when it made nothing transparent (`refuse_empty`; `video-frames` refuses such a frame itself).

Report fields (`route: measured`): `background`, `background_spread`, `background_ring_share`, `shade`, `tolerance`, `edge_strips` (depth per side), `keyed_pixels`, `pocket_pixels`, `edge_pixels`, `band`, and `key_residue_px` (opaque pixels in the edge band still within tolerance of the local background colour — the visible key left on the cut). `--decontam palette` refuses this route (no key colour to remove); `auto` records that the matte unmixed its own edge.

## Related

- [`../SKILL.md`](../SKILL.md) — 필수 게이트 (크로마 키 소재색 분기 + 변환 후 소재색 보존 검증)
- [`architecture.md`](architecture.md) — `remove_chroma_background` 추출 내부 단계

## Detail Files

- `chroma-border-lean.md` (same folder) — exact border-vs-interior criteria and the 2026-10-21 leaning-green rule: refused colours, detector 12 %/2 % guards, bin/second-colour guards, worked examples. Open with `muse.read` when changing or debugging `detect_background_key_rgb`, the painted-key ball, or a surviving/erased border colour.
- `chroma-decontam-detail.md` (same folder) — `decontam` per-pixel outcome table, hold/blend/settle constants, frame-edge and gold/yellow reasoning, licensing, benchmark and scene measurements, warning lines, performance/memory, limitations. Open with `muse.read` when changing the pass, diagnosing an edge pixel or frame-to-frame behaviour, or citing its numbers.
- `chroma-examples.md` (same folder) — full-body unmix-vs-peel comparison images (illustration and pixel art, magenta and green keys). Open with `muse.read` for the visual evidence behind v1.13.0 unmix replacing the v1.12.0 peel.
