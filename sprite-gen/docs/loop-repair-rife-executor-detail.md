# RIFE executor detail — protocol and identity

> Detail for [loop-repair-rife-detail.md](loop-repair-rife-detail.md), which states what an executor is and the summary rules. Open when implementing or debugging `SPRITE_GEN_RIFE_EXECUTOR`, its wire format, or its identity checks.

## Calls, identity and host obligations

| Asked for | Runs on the executor | Calls of the send |
|---|---|---|
| a RIFE made (the probe) | none: the executor says what it is, loading the backend (the cold start) | 1 |
| a frame | 2 (colour and coverage), with the augmentation this host names | 1 |
| a read (the overlapped wrap) | 2, and the 32 runs of the sixteen passes, reduced there to how far they disagree | 1 |

Frames are not batched: the repairs make and judge one frame at a time. A `video-loop` makes at
most 53 calls: the probe, three flow repairs, nine eased frames and forty frames of the overlapped
wrap. A `video-cycle-align` makes one call for each frame it makes, and the probe.

A RIFE asks the executor what it is once, as it is made, and holds the answer for its life. The
answer is the torch backend's identity there (the model bytes, its network code, PyTorch, on CUDA
the GPU, its driver, CUDA, cuDNN and the determinism settings — the main document's identity list),
with the protocol. The
RIFE's identity, which `--between-cache` keys frames on (section 4), is that answer, the
executor's name and this host's own part. Every frame and read carries the identity held. An
executor that is not it any more (another GPU, driver or image) makes nothing, and the RIFE fails,
naming what differs (`gpu: Tesla T4 -> NVIDIA L4`). An answer from another identity is not handed
on. So one RIFE never hands on frames of two GPUs, and a frame it takes from the cache is the frame
it would make. The next loop or alignment makes a new RIFE, which asks again and keys its frames
anew. Containers of one image, GPU and driver are one executor: their hosts' CPU and name are no
part of the identity, so a cache directory serves every one of them.

The host keeps to four things:

- Name one GPU type for the executor, with no list to fall back on. A request a GPU of another type
  takes fails the RIFE.
- Run the same sprite-gen on both sides. A request names this host's `rife.py` by SHA-256, and an
  executor of other code is refused as the RIFE is made.
- Run one model on both sides. The executor runs the model its own environment names
  (`SPRITE_GEN_RIFE_MODEL_NAME`, else `rife-v4.25`), and one that answers with another than this host's is
  refused as the RIFE is made.
- Do not deploy the executor anew while a loop or an alignment runs: that run fails.

A send that raises, an answer that does not read (not the format, damaged or cut short on the
way, or not the frame's size), or the executor's own failure (its model not installed, its GPU out
of memory) is a RIFE that fails, in its words. Nothing is asked again, and nothing runs here or on
another device in its place.

A request and an answer are each one compressed NumPy archive (`np.savez_compressed`, read with
`allow_pickle=False`). Its `header` is JSON: `protocol` (1) and `code` (the `rife.py` SHA-256),
then `probe`, or `expect`, `t`, `modes` and `read`. Its images are RIFE's input as `rife.inputs`
makes it: the colour (H × W × 3) and the coverage (H × W) of the two frames, uint8. The answer
holds the identity, and the made colour and coverage (uint8) and, for a read, the disagreement
(float32); or an error (`protocol`, `code`, `identity` or `failed`, with what it names). Each
member of the archive is read whole, so its CRC-32 is checked before its array is read: an answer
damaged on the way does not read, and hands on no other pixels.

