Interactive live variant mode: select elements in the browser, pick a design action, and get AI-generated HTML+CSS variants hot-swapped via the dev server's HMR.

## Prerequisites

A running dev server with HMR (Vite, Next.js, Bun, etc.), OR a static HTML file open in the browser. If the dev server's default port is busy, the app is very likely ALREADY running; probe the default URL before spawning a second server.

Live editing requires a local checkout; injection into deployed production sites (including HTTPS) is unsupported. For production inspection, use `.agent/skills/impeccable/scripts/impeccable detect <url>` or the browser extension, not the live helper. Do not disable browser security or weaken production CSP to enable live mode.

## The contract (read once)

Execute in order. No step skipped, no step reordered. Every tool output in live mode may carry an `_instructions` field: it is the authoritative next step for that exact situation, with real ids and paths substituted; when it conflicts with your recollection of this document, `_instructions` wins. One exception: a printed `live-wrap` with an empty `--element-id` and an empty `--classes` follows the bare-element rule in [live-generate.md](live-generate.md) §2 instead (drop both, pass `--query`).

1. **Boot:** `impeccable live --allow-missing-context --dev-url --auto-config` (always all three flags; see Start). If the request names or implies a file, route, or app inside a monorepo, infer the concrete path and add `--target <path>`; then run the rest of this live session from the returned `projectRoot`. The boot resolves the app root from dev-server config files and persists it in `.impeccable/live/roots.json`; every helper re-anchors to that manifest at startup (a wrong cwd cannot fork session state), PRODUCT.md / DESIGN.md are discovered upward to the git root, and relative helper args like `--file` resolve against the app root.
2. **Open the page.** This is how to find its URL wherever the boot's `_instructions` say to open a `pageFiles` page. `devUrl` is the origin of a running dev server: append the route the request names, or the path that serves the target `pageFiles` entry; a bare `devUrl` is the root page only. When `devUrl` is null the boot says which case this is. `pageUrls` lists ready `file://` URLs for a static folder: open the one for the target page. `devCommand` names the project's dev script: the probe may simply have missed a server on an unlisted port or on HTTPS, so check the terminal output, the dev config's port, and any open tab first, and start `devCommand` in the background only when nothing is running, wait for it to print its URL, then boot again. With neither field, find the app's URL the same way before starting anything. Never use `serverPort`; it's the helper, not the app. Always tell the user the URL in one line, so they can open it themselves when you have no browser tool, and on a project's first Live session add the first move in the same breath: click anything on the page, say what to change, press Go (Pick is already on in a browser's first session; later it is the crosshair in the bar at the bottom of the page). **Cursor:** `browser_navigate` to that URL before polling; do not skip. **Other harnesses:** use the available browser tool; if no URL can be found, ask the user once.
3. **Poll** with the default long timeout (600000 ms); never pass a short `--timeout=`. Run `impeccable live-poll` again immediately after every event or `--reply`; Codex runs this one-shot poll in the foreground. The global bar's **Impeccable mark** dims with a pulsing amber dot when nothing is polling `/poll`; restart `impeccable live-poll` to reconnect.
4. **On `generate`:** read [live-generate.md](live-generate.md) and follow it — reuse `event.scaffold` when present, read the screenshot if present, load the action's reference, deliver variants, `--reply done`, poll again. Generate in this thread: you already hold the project's tokens and layout. The overlay preview IS the verification channel; do not screenshot, re-render, or QA variants between generate and accept. Apply craft-floor's contrast, spacing, and type floors by construction as you write; full verification runs once at accept on the chosen variant.
5. **On `steer`:** read the message and `pageUrl`, do the work, `--reply steer_done`, poll again. No pickup ack. Detail: [live-events.md](live-events.md).
6. **On `accept` / `discard`:** read [live-accept-fallback.md](live-accept-fallback.md) before polling again. The poll script runs `impeccable live-accept`, acknowledges delivery, and prints `_completionAck`. Plain accepts/discards are terminal immediately; carbonize accepts stay recoverable until `impeccable live-complete --id EVENT_ID` runs. Finish that cleanup before polling again.
7. **If interrupted,** run `impeccable live-status` or `impeccable live-resume` before guessing (see Recovery). The journal under `.impeccable/live/sessions/` is canonical and replays unacknowledged work after a helper restart; the injected `live.js` re-attaches when the page reopens. Fall back to the direct-edit loop only when `impeccable live-resume` reports no active session, never because disconnects felt frequent.
8. **On `exit`:** run Cleanup below.

Harness policy:

- **Claude Code**: run the poll as a **background task** (no short timeout); the harness notifies you on completion. Do not block the shell.
- **Cursor**: **one-shot** poll in a **background terminal** with notify on `"type":"(steer|generate|accept|discard|manual_edit_apply|variant_mount_failed|prefetch|exit)"`; handle, `--reply`, restart the poll. Do **not** use `--stream` on Cursor (measured ~5s pickup vs sub-second one-shot).
- **Codex**: default one-shot poll in a **yielded foreground exec session**. No `&`, no `--stream`, never leave Live without an active foreground poll, except at a Pause. Starting the poll is not enough: SERVICE it (keep reading the exec session until it returns an event). Outside a Pause, never announce "waiting for the user" and idle; a yielded poll nobody reads is a dead session, and the user's Go sits unanswered.
- **Other harnesses**: one-shot foreground unless you know stdout reliably returns when a shell exits.

Delivery policy: atomic single-edit delivery everywhere; do not switch a harness to progressive publishing unless its poll loop is known not to block on the extra calls.

Chat is overhead. No recap, no tutorial output, no pasting PRODUCT / DESIGN bodies. Spend tokens on tools and edits; on failure, one or two short sentences.

## Poll loop

```
LOOP:
  .agent/skills/impeccable/scripts/impeccable live-poll   # default long timeout; no --timeout=
  Read JSON; dispatch on "type"

  "generate"             → live-generate.md; reply done; LOOP
  "steer"                → live-events.md; reply steer_done; LOOP
  "accept"               → live-accept-fallback.md; complete carbonize cleanup if required; LOOP
  "discard"              → live-accept-fallback.md; LOOP
  "prefetch"             → live-events.md; LOOP
  "manual_edit_apply"    → live-events.md; reply done|partial|error; LOOP
  "variant_mount_failed" → fix the variant files; reply done --file <path>; LOOP
  "timeout"              → LOOP; the third in a row → Pause
  "exit"                 → break → Cleanup
```

**Pause**: three timeouts in a row mean about 30 minutes with nothing from the page, and every rerun after that costs a full turn. Stop polling: tell the user the page is still live and to tell you here once they act on it, then end your turn. Their next message resumes the loop with `live-poll`, which collects anything they did meanwhile.

`variant_mount_failed` means the browser could not render what you published (`variant`, module `url`, `error`). The user sees a persistent error card, not variants. Fix the variant files, then `--reply EVENT_ID done --file <manifest or source path>`; the browser retries on its own.

**Stream mode** (`--stream`, experimental, never on Cursor): one long-lived process, one JSON line per event, `--reply` from a separate command. Only for harnesses that read incremental stdout reliably.

## Start

```bash
.agent/skills/impeccable/scripts/impeccable live --allow-missing-context --dev-url --auto-config
```

Output JSON: `{ ok, serverPort, serverToken, configCreated, pageFiles, roots, targetPath, devUrl, pageUrls, devCommand, contextMissing, hasProduct, product, productPath, hasDesign, design, designPath, hasSurfaceBrief, surfaceBrief }`. `devUrl` is the running dev server that serves the page, or null when none answered; `pageUrls` or `devCommand` then name the next step (contract step 2). `contextMissing` lists PRODUCT.md or DESIGN.md when absent: Live never waits on init or document. Work from the page, and offer `init` or `document` after the session, not before it. `roots` is the resolved root manifest; `projectRoot` mirrors `roots.appRoot`. The surface brief rides along; do not shell out to `impeccable surface-brief` separately. Precedence for generation: **DESIGN.md wins on visual decisions; PRODUCT.md wins on durable product and voice decisions; the surface brief wins on this surface's strategy.** When DESIGN.md is missing, identity is **not** absent; extract it from CSS variables, computed styles, and sibling components ([live-generate.md](live-generate.md) Phase A). Identity preservation is the default; departure requires the user's explicit redesign intent.

`serverPort`/`serverToken` belong to the small helper HTTP server (`/live.js`, SSE, `/poll`), not your dev server; the page URL is whatever origin serves a `pageFiles` entry.

A plain page needs no setup: when the app root holds an `index.html` page shell (Vite, React, or a plain HTML folder) with no CSP, the boot writes the one-line config itself and reports `configCreated: true`. Tell the user once that `.impeccable/live/config.json` was added, and carry on.

If output is `{ ok: false, error: "config_invalid", message, path }`, the config at `path` exists but `message` names what is wrong with it: repair that field in the existing file ([live-setup.md](live-setup.md) describes each field), keep every other field as it is, and boot again. Never replace the file with a fresh common-case config.

If output is `{ ok: false, error: "config_missing", path }`, the boot could not decide alone. A static folder whose page has another name takes one step: when `.agent/skills/impeccable/scripts/impeccable detect-csp` reports `shape: null`, write `{"files":["<page>.html"],"insertBefore":"</body>","commentSyntax":"html","cspChecked":true}` at the boot's reported `path` and boot again. Anything else (another framework, a CSP, several HTML files): read [live-setup.md](live-setup.md) and follow it. If the output carries a non-null `configDrift`, tell the user once which HTML files are uncovered and suggest adding them or switching `files` to a glob; never auto-edit the config.

On `no_page`, tell the person in one sentence that there is nothing for Live to open yet. Offer to build the first page with `/impeccable craft <what they want>` and start Live on it once it exists. Do not create a page unless the person asks for one.

## Recovery commands

The append-only journal under `.impeccable/live/sessions/` is canonical durable state (not project source). When the chat was interrupted, polling was missed, the helper restarted, or the browser reloaded:

```bash
.agent/skills/impeccable/scripts/impeccable live-status      # helper state, active sessions, queued events; works with the helper down
.agent/skills/impeccable/scripts/impeccable live-resume --id SESSION_ID   # active snapshot, pending event, next safe action
.agent/skills/impeccable/scripts/impeccable live-complete --id SESSION_ID # canonical manual final acknowledgement after verified cleanup
```

Server restart rule: start `impeccable live-server` again, then poll; startup requeues unacknowledged events, so never ask the user to click Go again unless `impeccable live-resume` says no active session exists.

## Cleanup

On `exit` (user says so in chat, closes the tab — SSE drops and poll returns `exit` a minute later unless a tab reconnects — or presses the browser's exit button), kill any still-running background poll, then:

```bash
.agent/skills/impeccable/scripts/impeccable live-server stop
```

Stops the helper and runs `impeccable live-inject --remove` to strip the injected script (use `stop --keep-inject` to keep it for a quick restart; `.impeccable/live/config.json` persists as project config). Then search for and remove any leftover `impeccable-variants-start` wrappers and `impeccable-carbonize-start` blocks, stop a dev server this session started (by its own process id), and when the boot's context asked for the detector (`MANUAL_DETECTOR_REQUIRED`), run it once over the files an accept changed.

## First-time setup

Only when `impeccable live` reports `config_missing` / `config_invalid`, or `configDrift` needs explaining, or the config lacks `cspChecked`: read [live-setup.md](live-setup.md). It owns the config schema, the per-framework `files` table, injection adapters, drift healing, and the CSP detection and consent flow.

## Detail Files

- `~/workspace/custom-skills/impeccable/reference/live-generate.md` — the full `generate` flow: replace/insert event shapes, screenshot and annotation semantics, wrap (including bare elements, source-preview `sourceWritten: false`, Svelte component preview and its params sidecar, fallback errors), action references, planning three variants (identity lock, default vs departure, axes, squint test, per-action variation), freeform prompts, variant delivery markup (scoped CSS, JSX/TSX), parameter budget/schema, signalling done, and aborting. Open with `muse.read` on every `generate` event, before wrapping or planning.
- `~/workspace/custom-skills/impeccable/reference/live-accept-fallback.md` — agent-driven fallback when wrap cannot write source, every `accept` outcome (`handled`/`carbonize`/`fallback`/`error` shapes), the five-step carbonize cleanup and `live-complete` gate, and `discard`. Open with `muse.read` on `fallback: "agent-driven"` and on every `accept` / `discard` event, before polling again.
- `~/workspace/custom-skills/impeccable/reference/live-events.md` — `steer`, `prefetch`, and `manual_edit_apply` (subagent delegation, Remove badge, repair, exact reply `--data`). Open with `muse.read` when the poll returns one of those types.
- `~/workspace/custom-skills/impeccable/reference/live-setup.md` — first-time setup: config schema, per-framework `files` table, injection adapters, drift healing, CSP detection and consent. Open with `muse.read` only on `config_missing` / `config_invalid`, `configDrift`, or a config lacking `cspChecked`.
