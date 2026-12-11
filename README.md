# Dictation Handset models

ONNX weights for the Dictation Handset Android app. Re-hosted from
[`CohereLabs/cohere-transcribe-2.0-nano`](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano)
(Apache-2.0) because a private repo's release assets need a token, and the phone
downloads these without one.

## Release `model-v1`

| File | Size | Purpose |
| --- | --- | --- |
| `encoder_int8.onnx` | 496 MB | FastConformer encoder + 768->1024 projector, int8 dynamic |
| `decoder_int8.onnx` | 136 MB | 4-layer decoder, no KV cache, int8 dynamic |

The log-mel front end (`features.onnx`, 40 KB), the token table and the prompt ids
ship inside the APK assets, not here.

## Provenance

Exported from the checkpoint at revision `bb5db01`, 2026-12-11, with the scripts in
`dictation-handset/onnx/`. Verified against the `transformers` reference on a 10.02 s
FLEURS clip: encoder max abs diff 6.7e-06, logits 3.8e-05, identical transcript.

Rebuild with `onnx/export_all.sh` - the graphs are deterministic.
