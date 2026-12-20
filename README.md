# VideoCue models

Model packages that the VideoCue iOS app downloads on demand for on-device search. Each release is one package:
`manifest.json` lists every file with its size and SHA-256, and the app verifies each file before installing.

## siglip2-base-224-v1

- Source model: [google/siglip2-base-patch16-224](https://huggingface.co/google/siglip2-base-patch16-224) by Google, Apache License 2.0.
- Changes from the source: converted to Core ML and compiled for iOS 17. The image encoder uses 16-bit float weights;
  the text encoder uses 8-bit linear-quantised weights. Both return the pooled embedding scaled to length 1.
- `tokenizer.json` is the source model's tokenizer, unchanged.

Files in this repository and its releases are distributed under the Apache License 2.0 (see `LICENSE`).
