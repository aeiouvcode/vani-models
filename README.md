# Vani model assets

Static, immutable model files served over GitHub Pages so the Vani app
(https://aeiouvcode.github.io/vani/) can fetch them same-origin.

## stream-zipformer-en-20m-int8

sherpa-onnx-streaming-zipformer-en-20M-2023-02-17, int8, apache-2.0.
Exported from desh2608/icefall-asr-librispeech-pruned-transducer-stateless7-streaming-small,
trained on LibriSpeech. Upstream archive
https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-streaming-zipformer-en-20M-2023-02-17.tar.bz2
(sha256 9c559283e8498d3fe95913c79ca1cb454bb26281ac2b102b41306c7d752765d9).

| file | bytes | sha256 |
| --- | --- | --- |
| encoder.onnx | 42845182 | 3810755ce7c3ab26b42a8bcf39d191308fa27fb0f53358823ba46141d03b7eb3 |
| decoder.onnx | 539499 | 21e2a2acd961b3ac72f55be2f10f1a285e1b0b0ba010d7c0b6eab141411b163c |
| joiner.onnx | 259572 | e085d73b593cf9b0707f370dbd656d58327d3fe36d80d849202ef81df02cb01e |
| tokens.txt | 5048 | 49e3c2646595fd907228b3c6787069658f67b17377c60aeb8619c4551b2316fb |

Renamed from the upstream `*-epoch-99-avg-1.int8.onnx`; bytes unchanged.
A version bump is a new directory name, never an overwrite.
