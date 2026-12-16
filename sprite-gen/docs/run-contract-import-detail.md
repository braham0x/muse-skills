# Run Contract Detail — Import Publish and Reader Isolation

Detail for [`run-contract.md`](run-contract.md) §4. Open when implementing or debugging `--force` re-import, its input refusal, the publish/read lock, or curation load salvage. The source mapping and headline guarantees are in the main contract.

## Force re-import, input refusal, and locking

**`--force` re-import is a writer-isolated, rollback-safe, reader-atomic rebuild.** It
validates all inputs, builds the new run into a staging dir, then publishes it over the
run dir. A **successful** re-import reflects **only** the current input — removing a
`_base`/`_refs` source and re-importing leaves no stale `base-source.png` /
`references/imported/*` behind, so provenance (`unpack-source.json`) and the served view
never disagree (Idempotency/SSoT: the result never depends on the prior out-dir state).
A **failed or invalid** re-import (e.g. a bad `_refs` role) leaves the prior run
**byte-intact** — it is never cleared-then-failed (write-side Atomicity: a rebuild fully
succeeds or rolls back). The publish holds the run-dir single-writer lock in place
throughout, so a concurrent **writer** cannot preempt (writer Isolation).

**An import never touches its inputs.** An input — `--pngs-dir`, `--atlas`, `--manifest`, the
atlas a manifest names, and what the import reads in `--pngs-dir` (every frame, `_base` image,
`_refs` PNG and `meta.json`, and every folder it reads one from), any of which may be a link — that
is the run dir, lies inside it, goes through anything inside it, or holds it is refused before
anything is made, with or without `--force`: a publish replaces the run dir's whole prior content
entry by entry — a link as a link, so a path that goes through one breaks — and the run would
otherwise be written into its input. An input is followed the way the system opens it
(`runio.follow_path`): its path as given, made absolute but never resolved or folded, one entry at
a time — every link (a Windows directory junction counts as one) and every folder it looks up,
including a folder that a later `..` leaves again. The refusal names the first entry it goes
through inside the run dir, and a link loop is refused by name. A path that only passes through the
run dir itself (`run/../incoming`) is not refused: the run dir stays where it is while its content
is replaced. What is found in `--pngs-dir` is checked once all of it is found and is
named in the refusal by where it was found. Folders are compared by real path and file
identity (`runio.same_folder`, `runio.inside_folder`), so a link or a second spelling on a
case-insensitive volume is the same folder. The run is built in a staging folder of its own beside
the run dir and the prior content is moved aside into a backup folder of its own inside it
(`runio.new_stage`: `.<name>.<pid>-<random>.sg-staging`, `.sg-backup.<pid>-<random>`). A folder
that already has a staging or backup name, an input's or anyone else's, is never reused or removed:
besides those two folders the run deletes only the prior content it replaces, and a failed publish
puts every prior file back. The run dir's single-writer lock is the entry `.sprite-gen.lock` itself
(`runio.acquire_run_dir_lock`, every writer): a link or a folder at that name is refused by name and
never followed, read or removed, so reclaiming a stale lock deletes only a stale lock file. The run
carries the run dir's name (`character.id`) and path (`frames-manifest.json` `run_dir`), never the
staging folder's.

## Reader isolation (reader/writer locking)
 Every operation that
republishes frames — a `--force` re-import **and** a re-extract (`extract` builds into a
staging dir, then swaps `frames/` into place) — holds the run dir's *exclusive* publish
lock (a sidecar `.<name>.sg-rwlock` `flock`, `runio.publish_guard`) around the swap, while
`serve_curation` reads (`/api/run` **and** run-dir file requests) under the matching
*shared* read lock (`runio.read_guard`). So a webview serving that same run dir
concurrently always sees a **complete old-or-new snapshot** —
never a half-published (old/new-mixed or missing-file) state, and never a transient
`HTTP 500`. The reader blocks only for the brief swap. The rwlock is a sidecar (beside
the run dir), so it survives content swaps and is never itself published. Where `fcntl`
is unavailable or the sidecar can't be created, the guard **fails loud** (raises
`runio.RWLockUnavailable`) rather than degrading to a no-op: a no-op would be a failover
that lets canonical truth change inside a read transaction (a reader could observe a
half-published run), and the isolation contract permits an availability failover only
when it stays observable **and does not change canonical truth**. The pipeline runs on
platforms with `fcntl` advisory locks (macOS/Linux); a platform without them refuses the
publish/read rather than silently serving a partial run.

The curation **write** (`POST /api/curation`) takes the same exclusive publish lock, so
a `select`/`reorder`/`transform` autosave is serialized with a concurrent re-import; and
the POST must echo the `runRevision` (a frame-content fingerprint) it was loaded with —
a POST from a different run generation is **rejected** (`HTTP 409`). So a stale autosave
from a webview still on a pre-re-import (or pre-re-extract) run can never apply old
selections/transforms to new frames, **even when the re-import keeps the same state
names** but swaps the candidate images (Consistency — run identity, not just state
membership).

**Load** 쪽은 행 단위다: `run_revision` 이 어긋나도 각 행의 `revision`(원료 세그먼트
지문, `curation.state_revision`)이 현재의 접두면 그 행 큐레이션은 유지된다 — 같은 raw
를 새 엔진이 재유도(heal)해도 선택이 살아남는다. 드롭되는 행이 생기면 `/api/run` 의
`curationDropped` 로 웹뷰 배너에 보고된다 (조용한 소실 금지). 로드는 아무것도 쓰지
않는다 — 원문은 그대로 남아 있고, 실제로 덮이는 순간 writer 가
`curation.stale-<hash>.json` 으로 보존한다.
스키마/규칙 상세: [`curation.md`](curation.md).
