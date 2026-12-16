# Step 3 Detail: Asset Audit, Brand Accents Table, and SFX

Open this before writing beats in Step 3. It holds the full asset-audit procedure, the brand-accents table format, and the SFX placement rules that [step-3-storyboard.md](step-3-storyboard.md) summarizes.

## Asset Audit — required procedure

The audit exists because logo-only storyboards ship videos indistinguishable from a generic dark-mode SaaS launch: the signature illustrations, diagrams, and hero art that make a brand recognizable get left unused. It is non-skippable and happens before beats are written.

1. View every page of `capture/assets/contact-sheet-*.jpg` and every page of `capture/assets/svgs/contact-sheet-*.jpg`, cell by cell. Do not skim. If a thumbnail is too small to judge resolution or fine detail, open the individual file. Also read `capture/extracted/asset-descriptions.md` for one-line summaries, but never decide from that file or from filenames alone.
2. For each contact-sheet page, paste this block into `STORYBOARD.md` under an "Asset Audit" section. Pages × 5 is the candidate asset pool.

```
Contact sheet: capture/assets/contact-sheet-1.jpg (page 1 of N)
  5 most visually distinctive assets I see (filename + one-sentence description of what the image shows):
  1. <filename>: <what's actually pictured — not the filename, the content>
  2. <filename>: <description>
  3. <filename>: <description>
  4. <filename>: <description>
  5. <filename>: <description>
```

3. As beats are written, decide USE or SKIP for each candidate asset against the beat list; the brand-accents table below records the final call:
   - **USE** means the asset appears in a beat's HTML at build time (`<img src=...>`, inline SVG, or `background-image: url(...)`). Reference it as `capture/assets/<filename>`.
   - **SKIP** requires a one-sentence reason naming which storyboard moment failed to find a use for it. "Doesn't fit storyboard" is not a reason.
4. **Floor:** at least one beat uses the brand's signature visual — hero illustration, hero photograph, or signature diagram, not the logo. Naming 5+ candidate hero illustrations and using none of them is the failure this gate catches. If the concept genuinely excludes the signature visual, say why in the audit instead of silently skipping it.

Forbidden:

- Writing SKIP for every asset except the logo without per-asset justification.
- Deciding from `asset-descriptions.md` or filenames without opening the contact sheets.
- Rebuilding in CSS a diagram or illustration whose real captured SVG sits in `capture/assets/`. Use the real asset.
- Using contact sheets or scroll screenshots in the video itself. Contact sheets have grid labels baked in and scroll screenshots are raw browser captures; both are for browsing the site, not for compositions.

If the final beat list uses under ~30% of relevant captured assets (anything except the favicon and tiny UI icons), revisit the beats: the brand is carried by its own art, and rebuilding it from divs erases what makes it recognizable.

The counterweight: product UI is composed, not pasted. Dashboards, kanban boards, chat, terminals, file trees, calendars, and pricing cards are SKIP candidates when a composed equivalent with the brand's real data (project names, real metrics, real copy — never screenshot placeholder labels) does the job better. Real brand art and diagrams are used as captured; product UI is rebuilt.

## Brand accents table

After beats are written, print this table in `STORYBOARD.md` and update each beat's Accents section from it. Most beats stay accent-free; the few that earn one get a single line with file, position, opacity, treatment, and motion.

| Asset                          | Type     | Where (beat #)  | Role                                                                             |
| ------------------------------ | -------- | --------------- | -------------------------------------------------------------------------------- |
| stripe-logo.svg                | SVG      | Beat 1 + Beat N | Brand mark (opener stroke-draw, closer hold)                                     |
| wave-fallback-desktop.png      | Gradient | Beat 3 bg layer | Ambient depth wash behind composed dashboard                                     |
| datavizstatic3x.png            | Data viz | SKIP            | Compose the stats from divs + counter animations instead                         |
| enterprise-accordion-hertz.png | Photo    | SKIP            | Compose the customer-story UI from divs with the brand's testimonial card style  |
| icon-3.svg                     | Icon     | SKIP            | Decorative, too small to matter                                                  |

## SFX assignment

SFX are assigned in the storyboard, not in Step 5; Step 5 implements what is specified and makes no SFX decisions. Before writing beats, read the SFX manifest. Locate it from the current directory:

```bash
find "$HOME" -path '*/website-to-video/assets/sfx/manifest.json' -maxdepth 10 2>/dev/null | head -1
```

If SFX were already copied into the project, read the local `sfx/manifest.json` instead. Each entry has a filename, duration in seconds, and description.

Per beat, specify exact file, time, volume, and the visual moment:

- `sfx/impact-bass-1.mp3` at `0.2s`, volume `0.35` — on the hero image snapping into frame
- `sfx/chime.mp3` at `3.8s`, volume `0.5` — on the logo appearing

Less is more. Most beats need zero SFX; one per beat is typical, multiple only for genuinely distinct punctuation moments. Never place SFX on shader transitions directly — a shader transition is already an audio-visual event.

Placement by sound type:

- **Impact/hit sounds** (`impact-bass-1`, `ping`, `pop`, `glitch-*`): the peak is at the start of the clip. Trigger exactly at the visual moment and let the decay tail bleed into the next scene — that J-cut sounds professional. `data-duration` is the full manifest duration, never trimmed.
- **Riser/build-up sounds** (`riser`, `whoosh-cinematic`): the peak is at the end of the clip. Trigger at `climax_time - sfx_duration` so the peak lands on the transition or reveal. For `riser.mp3` (10.03s) peaking at a t=20s transition, trigger at t=9.97s.
- **Short accents** (`click`, `click-soft`, `chime`, `sparkle`, `ping`): trigger at the exact visual punctuation moment; the duration is short, with no tail concern.

Volume under narration: HyperFrames has no automatic audio ducking. An SFX playing under spoken narration gets volume 0.2–0.3 max, not 0.5+. Specify this in the storyboard entry so Step 5 wires it correctly.

`data-duration` always equals the manifest's duration field exactly. Never shorten it to fit the remaining beat time; truncating an impact mid-decay produces cut-off sounds.
