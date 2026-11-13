# Ruach Studio's derivative of YuE

This branch, `ruach-studio`, is [Ruach Studio](https://github.com/igrbible/Ruach_Studio)'s derivative of [multimodal-art-projection/YuE](https://github.com/multimodal-art-projection/YuE). It holds the changes we made to m-a-p's code for our own use, published as they are. We hide nothing and are not ashamed of it: what we take from upstream, and what we change in it, is here for anyone to read, use or send back.

## Base

Upstream commit `e76a875` («Release YuE2 inference, symbolic planning workflows, and agent skill»). Its `src/yue2/pipeline.py` is byte for byte the `yue2/pipeline.py` of the `yue2_infer` 0.1.5 wheel that Ruach Studio uses and that our change was written against. The other branches of this fork are upstream's, untouched.

## What it changes

| commit | HERESY | change |
|---|---|---|
| `pipeline: decode with a YuE2-VAE-RS decoder file…` | 2280, 2282 | `YuE2Pipeline.decode(vae=...)` also takes a single YuE2-VAE-RS `.safetensors` decoder file, and tiled decoding asks the decoder for the halo it needs: Standard keeps 16 frames, VAE-RS x3 needs 60. Any other `vae` loads as before. Tested to 2e-5 against a whole decode. |

HERESY numbers are entries of Ruach Studio's numbered patch log (`docs/HERESY.md` in the Studio). The change needs `yue2_vae_rs.py` from the YuE2-VAE-RS integration kit, published with the decoders at [goldhub/YuE2-RS-Finetunes, VAE-RS/](https://huggingface.co/goldhub/YuE2-RS-Finetunes/tree/main/VAE-RS), with its [programmers' guide](https://huggingface.co/goldhub/YuE2-RS-Finetunes/blob/main/docs/VAE-RS-x3-integration.md).

Rebasing onto upstream's current `main` (`yue2_infer` 0.1.6) and testing it again comes with the pull request.

## Licence

Upstream's code stays under its own licence (Apache-2.0, see `LICENSE`); m-a-p's model weights are not in this repository. Our change is part of the YuE2-VAE-RS integration kit and is licensed, as the kit is, under the Apache License 2.0 with this notice:

> YuE2-VAE-RS integration code. Copyright 2026 Viktor Zhuromskyy, Ruach Studio. https://github.com/igrbible/Ruach_Studio. Under section 4 (d) of the License, any redistribution of this code or of a work derived from it must include this notice, and must credit "Ruach Studio and Viktor Zhuromskyy" in its NOTICE file, in its documentation, or where such third-party notices normally appear.

The YuE2-VAE-RS decoder weights are adaptations of m-a-p's YuE2-Vae and are licensed under CC BY-NC 4.0, as m-a-p's YuE2-3B and YuE2-Vae. Ruach Studio itself is AGPL-3.0-or-later.
