# Run Contract Detail — Atomic Extract and Guarantee Boundary

> Detail for [`run-contract.md`](run-contract.md) §6–§7. Open when implementing extract publish, manifest/failure-evidence validation, a finished-generation consumer's isolation strategy, or the run-dir lock. The headline guarantees and deliberate out-of-scope boundaries are in the main contract.

## 6. Failed extract is atomic — no partial generation in `frames/`

Canonical `frames/` only ever holds a **complete** generation. A failed extract — the
**first** extract on a fresh run *or* a re-extract — publishes **nothing** to `frames/`
(strict whole-generation Atomicity: the operation fully succeeds or leaves canonical state
untouched). A failed re-extract additionally leaves the prior complete generation
byte-intact, and the frames publish stays reader-atomic under `publish_guard` (§4).

The per-state failure signal is **not** discarded — it is written **outside** `frames/` as
`extract-failure.json` in the run-dir root, so it stays observable (No Silent Fallback) and
still drives the automatic correction loop:

- `extract-failure.json` holds the **union of the run's currently-unresolved per-state
  failures** — `ok:false`, per-state `errors`/`warnings` — and the CLI exits `1`.
- The **automatic correction loop** consumes it: `inspect._manifest_state_notes` reads the
  per-state `errors` from `extract-failure.json` (alongside the published
  `frames/frames-manifest.json` row) to drive inspect → score → correction-hint →
  regeneration. So error-driven regeneration keeps its *which state failed, and why* signal
  even though `frames/` holds only complete generations.
- The evidence is maintained **per state**, because a subset `--states` extract (the formal
  single-row / auto-correction path) only determines the outcome of the states it targets: a
  target state that succeeds is removed, a target state that fails is (re)recorded, and states
  the attempt did not touch keep their prior failure. So a `walk` success never erases an
  unresolved `idle` failure, and an `idle` failure never overwrites a `walk` one. The file is
  deleted only once **no** per-state failure remains (Consistency — never re-flag a now-good
  state, never silently drop a still-broken one).
- Advancing the two canonical surfaces is **one transaction**: `extract` swaps `frames/`
  and (re)writes/removes `extract-failure.json` under a single `publish_guard`, rolling
  **both** back together on any **in-process** I/O failure (a raised exception), so a reader
  never sees a new generation beside a stale failure record. Readers that combine them
  (`inspect` / the correction loop, via `inspect_run`) hold the matching `read_guard` for the
  whole read. (This rollback covers raised exceptions; a hard **process kill** mid-swap is a
  known durability gap — see the guarantee boundary in §7.)
- A **complete generation** is enforced beyond JSON schema: a finished-generation consumer
  (`compose_*` / `export_pngs` / `preview`) calls `extract.require_frames_manifest`, and
  `serve_curation` / `inspect` call `extract.load_consistent_frames_manifest`, which verify the
  manifest AGREES with the physical frame tree and the request — every request state has exactly
  one row, no physical frame dir is an orphan the manifest omits, and every row's canonical
  frames exist on disk. `{"ok":true,"rows":[]}` over real frames, a deleted frame, or frames with
  **no** manifest (an orphan, distinct from a fresh scaffold) all fail loud; `compose_gif` /
  `export_pngs` likewise fail on a missing selected frame instead of silently skipping it. A run
  with no generation at all (no manifest, no frames) still serves the request/state
  scaffold (`serve_curation` empty row set; `curation.run_revision` empty fingerprint).
- A **corrupt** canonical record fails loud on **every** path — the writer *and* every reader.
  Extract's subset-seeding + commit, `inspect._manifest_state_notes`, and every
  finished-generation consumer (`compose_atlas` / `compose_cycle` / `compose_gif` /
  `export_pngs` / `preview` via `extract.require_frames_manifest`, and `serve_curation` via
  `extract.load_frames_manifest`) go through the shared typed loaders
  (`extract.load_frames_manifest` / `load_failure_evidence`) that refuse an unreadable /
  unparseable / broken-schema record (must be a `dict`; `errors`/`warnings`/`rows` lists whose
  entries are non-empty strings / `state`-bearing objects; a frames manifest must be `ok:true`,
  failure evidence `ok:false` with non-empty `state`-scoped `errors`) rather than treating it as
  empty. Absence still returns empty (a run with no generation yet); only an existing-but-broken
  record fails loud. Silently reading a corrupt `extract-failure.json` as "no failures", or a corrupt
  `frames/frames-manifest.json` as "no prior rows" (then publishing an incomplete manifest that
  disagrees with the carried frame tree), is exactly the No-Silent-Fallback violation this
  forbids. A corrupt prior manifest fails a subset re-extract loud **before** it stages
  anything, so the prior generation stays byte-intact.
- `compose_atlas` requires a complete generation: it fails loud if
  `frames/frames-manifest.json` is absent (a failed extract published none) and refuses a
  non-`ok` manifest, so a partial never becomes an atlas.

## 7. Guarantee boundary — atomicity & concurrency (honest scope)

To avoid claiming guarantees the code does not provide (No Silent Fallback), this is the exact
boundary of the run-dir's atomicity and concurrency guarantees. What is **in force today**:

- **In-process transaction rollback.** The `frames/` + `extract-failure.json` commit (§6) and
  the `--force` re-import publish (§4) roll back on any raised exception, leaving the prior
  generation byte-intact. `atomic_write_text` / `os.replace` make each file write torn-free.
  `atomic_write_set` extends the same mechanism to a **set** that only means anything
  together — the layer bake's sheets, manifests and the report naming them: everything is
  staged before anything is renamed in, so a write error partway through publishes nothing
  (a `SIGKILL` between renames stays out of scope, below).
- **Reader isolation.** A publish holds the exclusive `publish_guard` for its swap; a reader
  sees a complete old-or-new snapshot, never a mix (§4). Where advisory locks are unavailable the
  guard **fails loud** (`RWLockUnavailable`), never a silent no-op. Every finished-generation
  consumer has exactly one named isolation strategy against a concurrent extract/import publish:
  - **shared `read_guard`** wrapping the whole manifest + curation + frame read —
    `serve_curation` (`/api/run` + static), `inspect`, `preview`, run-dir `compose_gif`,
    `compose_cycle`. They block only for the brief swap, then read a complete generation.
  - **writer exclusion** via the run-dir single-writer lock (`acquire_run_dir_lock`) —
    `compose_atlas`, `export_pngs`. They serialize with the extract writer, so they never overlap
    a publish at all.
  A consumer that only calls the manifest gate once but then reads the frame tree unguarded would
  leave a TOCTOU window; the full read must be inside the strategy.
- **Cross-process single-writer.** `.sprite-gen.lock` blocks a second **process** from writing
  the same run dir (a link or a folder at that name is refused, never followed: §4). A process
  removes only the very lock entry it made, or judged stale to reclaim, and only while it still holds
  it — same device, inode and content, and `release_run_dir_lock` withdraws that lock's exit
  cleanup — while making, reclaiming and removing the entry queue on a kernel lock on the run dir
  itself, so among sprite-gen processes on one host, on a file system that locks folders, neither a
  released writer's exit nor a late reclaimer removes a lock another writer took meanwhile. A lock that
  names its holder's pid is reclaimed only when that process has ended on this host, asked without
  sending it anything: signal 0 on POSIX; on Windows, where `os.kill(pid, 0)` is `CTRL_C_EVENT` — a Ctrl+C to the
  console — the process is opened only to see whether it has ended, and one that cannot be opened (a
  system or another user's process) counts as alive, never as dead. Removing
  and holding belong to the process that made the entry: a hold is bound to the pid that took it, so a
  forked child never re-enters, releases or removes its parent's lock and is refused by it like any
  other writer. Where `os.register_at_fork` exists, a child forgets its parent's holds and exit
  cleanups and closes its copies of the run dir's kernel-lock descriptors at the fork, and the parent
  never locks a descriptor a Python fork may have copied before it was recorded: a fork that runs the
  hooks between reading the fork count and recording the descriptor (on any thread, a signal handler on
  the same thread included) makes the parent open another, and the parent opens none while another
  thread's fork that already ran the hooks has not returned — it waits for that fork, and fails loudly
  when the fork is still marked in progress after ten seconds. A release that fails that way keeps its
  lock: the process can release it again, and its exit cleanup still tries to (an entry it leaves when it
  ends is a dead holder's, reclaimed by the next writer). The parent unlocks a
  descriptor before taking it out of the record, even when an exception skipped the first unlock. So a
  holder killed inside that kernel lock, or thrown out of it by an exception, leaves it to no child that
  Python's fork hooks ran in and that does not return into the code the fork interrupted. Every guarantee
  in this paragraph holds except at three boundaries. A child forked by C code that skips Python's fork
  hooks: the pid check still keeps it from removing or re-entering the parent's lock, but it keeps any
  kernel-lock descriptor it inherited until it ends or execs, and a writer waits for it. A child forked
  in a signal handler that returns from the handler and goes on with the code the signal interrupted: it
  is a copy of the parent's flow, so the lock cannot tell it from the parent — there is always a bytecode
  boundary between the helper's last check and the system call it guards. Inside the lock helper it can
  remove whatever is at the lock name, a lock another writer took meanwhile included, and after the lock
  is taken it goes on writing the run dir as the parent; such a child must not return into code that uses
  the lock (a caller's contract). An exception that a signal handler raises inside runio's fork hooks:
  CPython reports it and goes on with the fork, so that fork may go unseen by a parent opening its
  kernel lock, or leave a mark that makes the process's other threads fail loudly as above. The pipeline's
  **one worker owns one character folder** rule (§2, SKILL.md)
  is what excludes concurrent writers on the same run dir in the first place. Same-process
  re-entry is intentionally allowed so one interpreter can run prepare → extract → compose in
  sequence.

What is **intentionally out of scope** for this local, single-user, re-runnable tool — and so
not claimed here (a decision, not a deferral: maintainer 2026-07-12):

- **Process-kill durability.** A hard `SIGKILL` *between* the commit's rename steps can leave a
  new generation beside a stale `extract-failure.json` plus an orphan `.sg-backup`. This is **not
  silent corruption**: the consistency gate (§6) catches the mixed state and fails loud, and a
  re-run fixes it (the next extract's cleanup reconciles the leftover `.sg-backup` / `.sg-staging`).
  A journal / self-heal replay protocol would auto-heal it instead, but that is database-grade
  durability that a local sprite-curation tool does not need — observable-fail-loud + re-run is
  the deliberate design. In-process rollback (above) still covers every raised-exception case.
- **Thread-level write isolation.** `.sprite-gen.lock` re-entry is keyed per process, not per
  thread. This is a **non-scenario** under the pipeline's one-worker-owns-one-folder rule (§2,
  SKILL.md): concurrent writers on the same run dir are already excluded, and same-process
  re-entry is the *intended* path for one interpreter to run prepare → extract → compose in
  sequence. A thread-aware per-run mutex would only matter for a multi-threaded server host, which
  is not this tool.

Both are deliberate boundaries, not TODOs; §4/§6's atomicity claims are scoped to the in-process
cases above and do not contradict this. If sprite-gen is ever re-homed as a multi-user or server
service, revisit both here.
