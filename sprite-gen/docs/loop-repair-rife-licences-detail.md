# RIFE licences detail

> Detail for [loop-repair-rife-detail.md](loop-repair-rife-detail.md). Open when shipping, vendoring, baking an image, or answering what may be redistributed.

## Licences by part

| Part | Licence | Source (read 2026-10-03; TNTwise and 4.25 read 2026-11-01) |
|---|---|---|
| rife-ncnn-vulkan, TNTwise's fork (code, release 20250112 binaries, the models it converted) and nihui's up to 3.14.0 | MIT, © 2020 nihui (the fork keeps nihui's licence) | `LICENSE` in github.com/TNTwise/rife-ncnn-vulkan and in each release zip |
| RIFE (the network) | MIT | github.com/hzwer/ECCV2022-RIFE; the authors add that they "respect the commercial behavior of other developers" |
| RIFE v4.x weights (Practical-RIFE), 4.25 and 4.6 among them | MIT — "The content of these links is under the same MIT license as this project." | github.com/hzwer/Practical-RIFE (README, read at bbfd2ea) |
| ncnn | BSD 3-Clause | github.com/Tencent/ncnn |
| sprite-gen's torch backend (`sprite_gen/video/rife_torch.py`) | MIT notices in `NOTICE`: the IFNets written again from Practical-RIFE `IFNet_HDv3.py` and `warplayer.py`, © 2021 hzwer; the augmentation from rife-ncnn-vulkan's `RIFE::process_v4`, © 2020 nihui | Practical-RIFE f6b5132 (2022-09-26) for 4.6, its 4.25 model zip (2024-09-19, `train_log/IFNet_HDv3.py`) for 4.25; rife-ncnn-vulkan 20221029 |
| PyTorch (the `torch` extra) | BSD 3-Clause | github.com/pytorch/pytorch |

