# Run Contract Detail — Curation-View Payload

> Detail for [`run-contract.md`](run-contract.md) §3. Open when implementing `GET /api/run` or a view that consumes it. The display elements and their rules are in the main contract §3; this file holds the payload shape and scale arithmetic.

## Payload

`GET /api/run` payload — the display-relevant subset below (the full snapshot,
including non-display fields like `states[].action`, is assembled by
`build_run_state`):

```jsonc
{
  "characterId": "demo-hero",
  "runDir": "<abs path>",
  "baseUrl": "/run/base-source.png",        // base reference row; null when no base-source.*
  "cell": { "width": 256, "height": 256 },
  "pixelUnfake": { "logicalHeight": 48, "scale": 5, "source": "request", "label": "48px" },
                                            // or { "source": "auto", "label": "auto", "scale": <min measured k, ≥1> } — never null
  "fitPixelUnfake": true,                   // request opted into the deterministic pixel-unfake path
  "runRevision": "9f3c1a0b7e2d4c58",         // frame-content fingerprint of this generation; POST /api/curation echoes it (stale ⇒ 409)
  "hasAtlas": true,
  "iso": null,                               // sibling meta.json iso tile/anchor → ground-grid overlay
  "lang": "ko",
  "schemaVersion": 1,
  "states": [
    {
      "name": "down_walk",
      "pixelScale": 5,                       // request scale, or exact measured k — always ≥1, never null (k=1 = identity)
      "refs": [                              // generation-material chips
        { "role": "anchor", "name": "down_idle#2 · picked",  // live bake of the curated anchor frame
          "url": "/api/anchor?direction=down&v=9f3c1a0b7e2d4c58", "anchorFrame": true },
        { "role": "guide",  "name": "down_walk.png", "url": "/run/references/layout-guides/down_walk.png" }
      ],
      "fps": 8, "loop": true, "requestFrames": 6, "extractOk": true,
      "frames": [
        { "index": 0, "url": "/frames/down_walk/frame-0.png",
          "plainUrl": "/frames/down_walk/orig/frame-0.png",    // hi-res orig/ twin (else cell-sized .plain.png); present ⇒ toggle available
          "present": true, "label": "step-1",
          "size": [256, 256], "contentSize": [120, 210] }      // contentSize = alpha bbox, for size-parity review
      ]
    }
  ],
  "contract": { "base": true, "refs": true, "refsStates": 1, "grid": true, "sourceless": false },
                                            // self-report (§3): grid is always true (measurement cannot fail); sourceless=true when base+refs are both absent → server warns at startup
  "curation": { /* current sidecar snapshot, or empty */ }
}
```

`pixelUnfake.scale` is `cell.height // fit.logical_height` (integer floor), so the
example's `256 // 48 = 5` (not 5.33 — floor); `label` is `"<logical_height>px"` and
`logicalHeight` echoes `fit.logical_height`. `states[].pixelScale` mirrors that scale
on a `fit.pixel_unfake` run, or carries the per-row auto-measured block pitch on a
run with no pixel-unfake contract (import/plain), never `null` — an unmeasurable pitch is the identity grid, k=1 (see §3). Real runs are usually smaller than this synthetic 256 example — the
synthetic fixture anchor is `cell 56 / logical 48 → 56 // 48 = 1`.
