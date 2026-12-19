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
| `aves-merlo-sound-k241-fp16.tflite` | Pruned fp16 TFLite model, 241 classes, 48,719,088 bytes | `dda23b2b9c6471c62ac7be9a76702019a499be15ba56cf4575dfa5278a494ee1` |
| `labels_merlo_en_us.txt` | 241 labels, `Scientific name_Common name`, line index = output index | `2be9654466a8fb3ac9ab7b592e9e3739a3460d44ec81f685e2e34dda816c8aed` |
| `labels_merlo_es.txt` | Same labels with Spanish common names | `a3663d749c552c0673e3f462b6475c7cb73da6957b2c3e1ec9a362ed6735c7c5` |
| `manifest.json` | Source model hash, kept classes and their original indices | `ebc8b20b94887c90381051c381e2e5626c27650bce66b5a18e23d145b695599c` |

Model input: mono float32 audio at 32 kHz, shape `[1, 96000]` (3 s; the input tensor is
dynamic and must be resized). Outputs: per-class scores `[1, 241]` (already in 0..1) and
embeddings `[1, 1280]`.

## Origin and modifications

The model is a modified version of the **BirdNET+ V3.0** acoustic model (fp16 TFLite,
version 3.0.1):

> Lasseck, M., Eibl, M., Klinck, H., & Kahl, S. (2026). BirdNET+ V3.0 model files
> (Version 3.0.1). Zenodo. https://doi.org/10.5281/zenodo.24362980

Modification: the per-class output layers were cut down from 11,725 classes to the 241
classes that match the app's birds. All other weights and operations are unchanged, and the
kept classes produce the same scores as the original model. The source model's SHA-256 and
the list of kept classes are in `manifest.json`.

## License

The model weights are licensed under the Apache License 2.0; see [LICENSE](LICENSE)
(copied unchanged from the original model distribution) and [NOTICE](NOTICE).
The original authors' acceptable-use guidance is in [ACCEPTABLE_USE.txt](ACCEPTABLE_USE.txt).
