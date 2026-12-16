# RIFE detail — backends, install, costs, licences

> Detail for [loop-repair.md](loop-repair.md) section 1: SHA-256 pins, torch backend and executor, install roots, without-RIFE behaviour, costs, licences. Measurements, executor protocol, binary runs and licence sources are in the detail files at the end.

## 1. RIFE — what runs, where, and what it costs

### What

[rife-ncnn-vulkan](https://github.com/TNTwise/rife-ncnn-vulkan), TNTwise's fork of nihui's, release
**20250112**, model **`rife-v4.25`** (Practical-RIFE 4.25, shipped inside the release zip) with no
test-time augmentation. The engine calls the binary as an external tool, like `ffmpeg` and `img2webp`;
nothing is vendored into the package. Each image goes to the binary padded with zeros, at its top left, to
a multiple of 128 each way, and the frame that comes back is cut to the pair's size (`rife.MODELS`):
Practical-RIFE pads 4.25 to 128 at scale 1, and the binary pads it only to 64 itself, which took fewer
frames on one of the cuts measured (measurements detail, "Which model").

`rife-v4.6` (3.14.0's model and before) ships in the same zip and runs where named
(`SPRITE_GEN_RIFE_MODEL_NAME=rife-v4.6`, or `SPRITE_GEN_RIFE_MODEL` naming its directory), as it ran:
`-x -z` augmentation (measurements detail, "Which setting"), image handed as it is, frames 3.14.0's to
the byte on the three public cuts of `tests/fixtures/rife-cuts`. `SPRITE_GEN_RIFE_TTA` names another
augmentation for it (`-x`, `-z`, both, empty); anything else is refused. For `rife-v4.25` naming either
is refused (TNTwise marks them deprecated with it; none is what was measured), so a→b is not b→a.
Unknown model names, a directory not named as the model it holds (the binary reads the version from
the directory name), and name/directory disagreement are refused. The zip's forty-odd other models are
not kept.

| Release zip, [TNTwise 20250112](https://github.com/TNTwise/rife-ncnn-vulkan/releases/tag/20250112) | Size | SHA-256 (measured 2026-11-01) |
|---|---|---|
| `macos.zip` | 830.6 MB | `543bf845a6160d8ad29a10c2b7a0713e78781dc2505c62185f7d14c3265bb4c0` |
| `ubuntu.zip` | 825.9 MB | `a4166da15a9839350a3695c35d9e19288c5c48c0fc9afc5aacb766d3d7f8ab62` |
| `windows.zip` | 826.9 MB | `42ed35e115b026f222386648920218cb8a9c7ae1e23698a7363bdd2e1455aba3` |

| Model file (measured 2026-11-01) | macOS, Ubuntu | Windows (its `flownet.param` has CRLF line ends) |
|---|---|---|
| `rife-v4.25/flownet.param` | `6ba231fb00e4ae82b120f938d9b2df91db32fbf322bd110f29450efaf61848d6` | `99d0f49866ff06f170c08e570e3e1b67b89019e3d11a87c8f0e7908fa50ab4c1` |
| `rife-v4.25/flownet.bin` | `10de487a095e61cb2971c39e3b5e17005a70fba6201c77fb96e063f4423b583f` | the same |
| `rife-v4.6/flownet.param` | `724569596bcd1e7b9fa50455c604777ebed99746d2ef40aa86e31b5725f1053c` | `28df14d57a225725ee5386f52eba422488450d37c9f40800ed4f62e8ba846692` |
| `rife-v4.6/flownet.bin` | `f334ed2260149ce0188a6dcf049844e8b0cdd912e01cbcfb63553157d2508958` | the same |

`rife-v4.6`'s two files on macOS and Ubuntu are 20221029's, the same bytes.

#### The torch backend: `SPRITE_GEN_RIFE_BACKEND=torch`

The binary is the default. `SPRITE_GEN_RIFE_BACKEND=torch` runs the same model in PyTorch instead
(`sprite_gen/video/rife_torch.py`), for a GPU the binary cannot run on: rife-ncnn-vulkan needs Vulkan,
and a GPU offered for compute alone (CUDA with no Vulkan driver) has none. It is the same RIFE:

- the network is the model's IFNet (Practical-RIFE `IFNet_HDv3`), written again with its parameter
  names: for `rife-v4.25` an encoder run on each image and five blocks at scales 16 to 1, each image
  padded with zeros to a multiple of 128 as the engine hands the binary it; for `rife-v4.6` four blocks,
  padded to 32 as the binary pads it;
- its weights are read from the binary's own model files above, SHA-256-checked first (float16 widened
  as the binary widens it; no other download, no pkl mirror, no Google Drive file). For `rife-v4.25`
  they are Practical-RIFE's published `flownet.pkl` (SHA-256
  `6615790efd627772917205db291f51cd392528a157ecbb2ecaeec3bff8eb6de2`, 4.25 zip of 2024-09-19, also in
  `NOTICE`) cut to float16; on CPU the network makes Practical-RIFE's own frame from them, byte for
  byte (against its `train_log/IFNet_HDv3.py`, not vendored);
- `rife-v4.25` runs once a frame, with no augmentation, and an augmentation named is refused; for
  `rife-v4.6` one run does what one call of the binary does with `-x -z`: the pair turned its eight ways
  and run both ways in time, every way's flows turned back and averaged at each of the network's four
  levels, the frames averaged and rounded as the binary rounds them; `SPRITE_GEN_RIFE_TTA` means the same;
- a frame is the same two runs (colour, coverage) and a read the same sixteen passes (section 4), the
  engine's part of them done by the same code for either backend (`rife.frame_runs`, `rife.pass_runs`).

| Variable | Values | Default |
|---|---|---|
| `SPRITE_GEN_RIFE_BACKEND` | `ncnn` (the binary), `torch` | `ncnn` |
| `SPRITE_GEN_RIFE_DEVICE` | `cuda`, `cpu` (the torch backend's device) | `cuda` |
| `SPRITE_GEN_RIFE_MODEL_NAME` | `rife-v4.25`, `rife-v4.6` | `rife-v4.25` |
| `SPRITE_GEN_RIFE_MODEL` | a model directory, named as its model | the model named, beside the binary (`ncnn`); the install root's (`torch`) |
| `SPRITE_GEN_RIFE_TTA` | `-x`, `-z`, both, or empty (`rife-v4.6`; `rife-v4.25` takes empty only) | none for `rife-v4.25`, `-x -z` for `rife-v4.6`, for both backends |
| `SPRITE_GEN_RIFE_EXECUTOR` | `module:attr`, the host's send to a GPU elsewhere (torch backend; below) | unset: in this process |

Nothing falls back: with torch chosen the binary is neither looked for nor run, and a device is never
traded for another — `cuda` with no CUDA found is refused naming why (CPU-only PyTorch, or CUDA with
no GPU), not run on CPU; `mps` is refused (no release lane measures it; on a Mac the binary uses the
GPU). PyTorch missing or no model found is RIFE not installed ("Without RIFE"); a wrong backend/device
name, unpinned model files, or a device failing on load or mid-frame (OOM, driver, CUDA) is a RIFE
that fails, in PyTorch's own words.

On CUDA every frame runs with cuDNN deterministic, benchmark off, convolutions in IEEE float32
(`torch.backends.cudnn.conv.fp32_precision = "ieee"`; PyTorch defaults TF32 on), so the same frame
twice is the same bytes on one GPU, driver and PyTorch. On the CPU it is the same bytes at any thread
count, but not across CPU architectures (an x86 frame differs from an Apple CPU's; its torn reading
does not). PyTorch promises no same bytes across GPUs or releases, so what made a frame — backend,
model and loaded bytes, network code, PyTorch, on CUDA the GPU/driver/CUDA/cuDNN/settings as read
back, on CPU its instruction set — is the RIFE's identity, and a cached frame is never taken for
another identity (section 4, `--between-cache`). Reports name it: `interpolator.kind`
(`rife-ncnn-vulkan` or `rife-torch`), `interpolator.model`, and the wrap counts `binary_calls` or
`runs`.

PyTorch sizes its threads by the host's cores, not a container's share (one measured container saw 18):
a container names its share (`OMP_NUM_THREADS`).

#### A GPU elsewhere: `SPRITE_GEN_RIFE_EXECUTOR`

A GPU-less host can have torch frames made elsewhere: it names `SPRITE_GEN_RIFE_EXECUTOR=module:attr`,
a bytes-to-bytes function reaching `sprite_gen.video.rife_torch.serve` on the GPU machine (same
sprite-gen, PyTorch and model there; the host needs neither). The engine knows nothing of the
transport. It sets `SPRITE_GEN_RIFE_BACKEND=torch` and no `SPRITE_GEN_RIFE_DEVICE` (the executor's; naming
one, or an executor with the binary backend, is refused). Full protocol in the executor detail file; in short:

One send per probe, frame or read, never batched (the repairs judge one frame at a time): a
`video-loop` makes at most 53 calls, a `video-cycle-align` one per frame plus the probe. A RIFE asks
the executor what it is once, as it is made, and holds that identity for its life — `--between-cache`
keys on it, a changed executor fails the RIFE naming what differs, and containers of one image, GPU
and driver are one executor. The host names one GPU type with no fallback, runs the same sprite-gen
and one model on both sides, and does not redeploy mid-run; every breach or failure fails the RIFE,
with no retry and no local substitute. Reports name the executor (`interpolator.executor`, its
`device` and `gpu`; the wrap counts `runs` and `executor_calls`).

### Install — `sprite-gen rife install`

```bash
sprite-gen rife install            # once per machine
```

It downloads the zip for this platform (macOS, universal; Linux and Windows, x86-64), checks
the SHA-256 above before anything is unpacked, and keeps only what the engine runs — the
binary, `rife-v4.25/`, `rife-v4.6/`, `LICENSE` and `README.md` (and the DLLs on Windows), about 45 MB of
the 830 MB zip. It lands in the user data directory:

| | Install root |
|---|---|
| any platform, when set | `$SPRITE_GEN_DATA_DIR/rife` |
| macOS, Linux | `$XDG_DATA_HOME/sprite-gen/rife`, else `~/.local/share/sprite-gen/rife` |
| Windows | `%LOCALAPPDATA%\sprite-gen\rife` |

It unpacks into a staging directory and renames it into place, so an interrupted install leaves
nothing half-written. A finished install of the same zip is left alone (`--force` unpacks again). It
ends with a check frame (half way between two discs, through the installed binary; `--no-check`
skips it), so a Linux machine with no Vulkan driver finds out at install time. `--zip FILE` installs
from a zip already downloaded (behind a proxy, in an image build), checked the same way; `--dir DIR` installs elsewhere and prints the
`SPRITE_GEN_RIFE=…` line then needed. Other platforms (Linux on ARM) have no release build: build it
from the repository and set `SPRITE_GEN_RIFE`. Either backend's install checks both models' files
against the SHA-256 above and installs nothing where they differ; the check frame runs the model the
engine runs and the report names it (`model`). A 20221029 install is left where it is.

The engine finds the binary by `SPRITE_GEN_RIFE`, then `rife-ncnn-vulkan` on `PATH`, then the install
root; the model is `SPRITE_GEN_RIFE_MODEL` or the named model's directory next to the binary. nihui's
20221029 binary on `PATH` holds no `rife-v4.25/`, so it counts as not installed until the install is
run, `SPRITE_GEN_RIFE` names this one, or `SPRITE_GEN_RIFE_MODEL_NAME=rife-v4.6` names its model. When an
earlier place holds another RIFE, the install says which one the engine runs.

For the torch backend:

```bash
pip install "sprite-gen[torch]"           # PyTorch 2.13 or later
sprite-gen rife install --backend torch    # the model, and a check frame through PyTorch
```

`--backend torch` (default where `SPRITE_GEN_RIFE_BACKEND=torch`) installs the same zip, check frame through PyTorch
on `SPRITE_GEN_RIFE_DEVICE` (name `cpu` for a GPU-less image); it reads the model only, so Linux ARM
is not refused. The backend reads the model from `SPRITE_GEN_RIFE_MODEL`, else the install root's
named-model directory, never beside a `PATH` binary. PyPI's Linux PyTorch wheel is the CUDA build
(527 MB plus CUDA libraries); a CPU-only host installs the CPU build first (192 MB):
`pip install torch==2.13.0 --index-url https://download.pytorch.org/whl/cpu`.

### Without RIFE

RIFE is located only when a frame is to be made, so a smooth walk never needs it. If none is found,
nothing fails by default — a walk that cut before RIFE existed still cuts — and nothing is unsaid:

| Where | Default without RIFE | Asked for by name |
|---|---|---|
| `video-loop` jump repair (section 2) | `--repair auto`: a jump is cut as filmed, each filmed ghost given way to the clean frame beside it (its own `warning:` line). Where a jump is left, `jump_repair` reads `why`, `rife` (what was not found), `install`, `unmade` (frames, neighbours and `off` of the group the flow search stopped at); one `video-loop: warning:` line says the jump frame was not repaired; `applied` is false only where nothing was replaced. Seam bridge: wrap cut as filmed, `unmade` reads `frames`, `anchors`, `line`; one warning says no frame was made round the wrap and names `sprite-gen rife install`. | `--repair on`: fails with the install line |
| `video-set` cycle alignment (section 4) | `--align-cycles auto`: the state is skipped and every loop keeps its own length; `cycle_align.<state>` reads `applied: false` with `why`, `rife`, `install`; the set report lists it under `warnings`; one `video-set: warning:` line | `video-cycle-align`: fails with the install line |

With `SPRITE_GEN_RIFE_BACKEND=torch`, PyTorch not installed or no model where the backend looks is RIFE
not installed in the same way: the records' `rife` names what was missing and `install` gives the torch
backend's line (`pip install "sprite-gen[torch]" && sprite-gen rife install --backend torch`); the
binary is not run in its place.

A RIFE that is found and then fails (a binary that cannot reach Vulkan, say) is an error in every
mode: the install is there and broken, which a warning would hide. A jolt gate passed to a loop
whose repair could not run (section 3) reads the loop as filmed, and its failure says the
repair did not run.

RIFE reads three colour channels and no alpha. A frame is therefore interpolated as two
images — its colour, and its coverage as a grey image — and put back together
(`sprite_gen/video/rife.py`). Coverage below 2/255 is dropped, so no faint halo is invented
around the body.

The two runs disagree where the picture is hard to follow (two legs passing): coverage says body
where the colour run still carries what lay around it. So the colour image holds the body's own
colour around the body (`rife.bleed`: colour from 0.8 % of the body's height inside its solid edge,
past a drawn outline, pushed out over the transparent area coarse to fine) and a disagreement reads
as body fill, not the black smear premultiplying over black left before 2.24. Covered colour is its
own, outline included, taken as it comes out (no division by coverage). A limb RIFE cannot follow
comes out pale and soft, never black; drawings too far apart for the flow (legs crossing a long way,
as a clip on twos gives) come out as one fill shape with no outline between or around them.
`rife.smear` measures all three; a set alignment takes the nearer source frame where a made frame
melted (section 4).

### Runs started together, and layers left out

The binary is called once per run (a frame is two runs, a read 2 + 32), and process startup is most of
each run on a GPU, so `rife.Binary` starts up to `rife.RUNS_AT_ONCE = 2` runs at a time, capped by the
CPUs the process may use, each in its own temporary folder with the exact command it ran alone — output
bytes unchanged, folder mode unused. `rife.binary_env()` also leaves Vulkan implicit layers (overlays,
capture hooks, shader recorders) out of every run while keeping GPU-choosing layers, with a Windows
manifest step for elevated processes; on the measured Windows desktop that halved a run, and on an
Apple M1 Max it changed nothing. Full mechanism, numbers and tests:
[loop-repair-rife-binary-detail.md](loop-repair-rife-binary-detail.md).

### Decision

**RIFE runs where the engine runs.** On a Mac that is the Apple GPU. In the app it is the
Modal job container itself, on CPU through llvmpipe — no GPU function and no second service.
llvmpipe gives the same frame as the Apple GPU; the binary's own CPU path (`-g -1`) is fast and wrong
with this model on both platforms, and the engine never passes it (measurements detail, "Where"):

```
apt_install("libvulkan1", "mesa-vulkan-drivers")    # the Vulkan loader + llvmpipe
curl -fsSL -o /tmp/rife.zip https://github.com/TNTwise/rife-ncnn-vulkan/releases/download/20250112/ubuntu.zip
echo 'a4166da15a9839350a3695c35d9e19288c5c48c0fc9afc5aacb766d3d7f8ab62  /tmp/rife.zip' | sha256sum -c -
unzip -q /tmp/rife.zip 'ubuntu/rife-ncnn-vulkan' 'ubuntu/rife-v4.25/*' 'ubuntu/rife-v4.6/*' 'ubuntu/LICENSE' -d /opt/rife
chmod +x /opt/rife/ubuntu/rife-ncnn-vulkan && ln -s /opt/rife/ubuntu/rife-ncnn-vulkan /usr/local/bin/
```

`sprite-gen rife install` (after the package, as the image's own user) does the same download and
hash, unpacks the same files plus `README.md`, checks the models' files, and adds the check frame;
CI installs RIFE that way. The zip is
830 MB to download, 45 MB kept.

Costs below are `rife-v4.6`'s (2026-10-03/15); `rife-v4.25` was not timed on Modal when it became
the default (no paid run), and took about 1.4 s a frame tried on the public cuts on an M4 Max GPU.

Cost on Modal (prices read 2026-10-03: CPU $0.0000131/core/s, memory $0.00000222/GiB/s), `rife-v4.6`
with augmentation: a repaired 280 × 520 frame is 12–30 s (120–370 CPU seconds), a fifth to half a
cent; a loop makes at most three, under two cents. Aligning cycles (section 4) is larger: 44–61 s
(600–870 CPU seconds) and about a cent a 960 × 960
frame, so 20 made frames take 15–20 minutes — a CPU deployment names a lighter augmentation for that
job (`SPRITE_GEN_RIFE_TTA=` is 4–6 s a frame, `-z` 7–10 s). On a Mac, under two seconds either way;
that is why section 4 keeps every frame that lands on a source frame. One call is stopped at 600 s
(`rife.CALL_TIMEOUT_SECONDS`) and reported as a RIFE that failed.

**The torch backend is for a GPU the binary cannot use; the binary stays the default.** Elsewhere it
adds PyTorch, hundreds of megabytes, for the same model — on a Mac the binary already uses the GPU,
and on CPU, though torch is faster than llvmpipe, its frames are not the binary's bytes, so a
deployment names it explicitly. Measured 2026-10-21 and 2026-11-01, both backends give the same
verdicts on the recorded walker pairs, frames as close as two GPUs' (measurements detail). For a
release, torch tests run on CUDA in the GPU lane on the maintainer's NVIDIA host where the change
reaches RIFE (docs/release.md).

### Licences

Everything RIFE here is MIT or BSD 3-Clause: rife-ncnn-vulkan (TNTwise's fork and nihui's), the RIFE
network and its v4.x weights are MIT; ncnn and PyTorch are BSD 3-Clause; sprite-gen's torch backend
carries MIT notices in `NOTICE` for the sources it was written again from. sprite-gen ships none of
the binaries, weights or PyTorch, and a deployment that bakes the release zip into an image ships the
zip's `LICENSE` with it. Per-part sources and dates:
[loop-repair-rife-licences-detail.md](loop-repair-rife-licences-detail.md).

## Detail Files

- `~/workspace/custom-skills/sprite-gen/docs/loop-repair-rife-measurements-detail.md` — where/setting/model measurements with tables and dates, known limits of `rife-v4.25`, and the torch-versus-binary verdicts and timings. Open with `muse.read` when changing the model, augmentation, backend or a bound these numbers justify, or quoting a timing.
- `~/workspace/custom-skills/sprite-gen/docs/loop-repair-rife-binary-detail.md` — run concurrency (`RUNS_AT_ONCE`), why folder mode is unused, and the Vulkan implicit-layer environment with its Windows manifest step and measured times. Open with `muse.read` when touching `rife.Binary` or `rife.binary_env()`, or a run is slower than its frame.
- `~/workspace/custom-skills/sprite-gen/docs/loop-repair-rife-licences-detail.md` — per-part licence, source and read date for the binary, weights, ncnn, torch backend and PyTorch. Open with `muse.read` when shipping or baking an image.
- `~/workspace/custom-skills/sprite-gen/docs/loop-repair-rife-executor-detail.md` — `SPRITE_GEN_RIFE_EXECUTOR` call counts, identity rules, host obligations, failure semantics and the compressed-archive wire protocol. Open with `muse.read` when implementing or debugging an executor.
