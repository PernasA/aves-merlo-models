# aves-merlo-models

Sound-identification model files used by the Android app **Aves de Merlo San Luis**
(birds of Merlo, San Luis, Argentina). The app downloads them at build time and checks
their SHA-256.

This is an independent project. It is not affiliated with or endorsed by the BirdNET team,
the K. Lisa Yang Center for Conservation Bioacoustics (Cornell Lab of Ornithology) or
Chemnitz University of Technology.

## Files (release assets)

| File | What it is | SHA-256 |
|---|---|---|
| `aves-merlo-sound-k238-fp16.tflite` | Pruned fp16 TFLite model, 238 classes, 48,686,784 bytes | `ad097be46e954c0ccff9ac2996a1d37ec686087479b8cab66ba4edf2a77964a8` |
| `labels_merlo_en_us.txt` | 238 labels, `Scientific name_Common name`, line index = output index | `ec1e6f1d405313a9fce2a7e754622766a4125cb150138607e0a0e853b2608ccf` |
| `labels_merlo_es.txt` | Same labels with Spanish common names | `583ac599a6713707e249aa02a96e844994bfce8effdcc252f84881256ac9dc7f` |
| `manifest.json` | Source model hash, kept classes and their original indices | `581d66802356230f03c901e7a7e55a7a9943131a055497c3f63faa7c62eeb62e` |

Model input: mono float32 audio at 32 kHz, shape `[1, 96000]` (3 s; the input tensor is
dynamic and must be resized). Outputs: per-class scores `[1, 238]` (already in 0..1) and
embeddings `[1, 1280]`.

## Origin and modifications

The model is a modified version of the **BirdNET+ V3.0** acoustic model (fp16 TFLite,
version 3.0.1):

> Lasseck, M., Eibl, M., Klinck, H., & Kahl, S. (2026). BirdNET+ V3.0 model files
> (Version 3.0.1). Zenodo. https://doi.org/10.5281/zenodo.24362980

Modification: the per-class output layers were cut down from 11,725 classes to the 238
classes that match the app's birds. All other weights and operations are unchanged, and the
kept classes produce the same scores as the original model. The source model's SHA-256 and
the list of kept classes are in `manifest.json` (the `manifest.json` names the file by its
build-time name, `BirdNET_3.0_Merlo_K238_FP16.tflite`; the bytes are identical to
`aves-merlo-sound-k238-fp16.tflite`).

## License

The model weights are licensed under the Apache License 2.0; see [LICENSE](LICENSE)
(copied unchanged from the original model distribution) and [NOTICE](NOTICE).
The original authors' acceptable-use guidance is in [ACCEPTABLE_USE.txt](ACCEPTABLE_USE.txt).
