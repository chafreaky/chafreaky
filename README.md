Lately: agent harnesses, small-model training on 2x DGX Spark, Rust runtime internals, and SM120/SM121 CUDA kernels.

### Open source

- **[sparkmodelbench](https://github.com/Enntity/sparkmodelbench/pulls?q=is%3Apr+is%3Amerged+author%3Achafreaky)** (2x DGX Spark, SGLang + custom SM120/SM121 kernels + RoCEnante)
  - [Inkling-2-Mini (#83)](https://github.com/Enntity/sparkmodelbench/pull/83): `SparkIndex 88.0`, lossless weights, `200.3 tok/s` structured / `137.1 tok/s` code decode, `336.5 tok/s` @ C=8, `11/12` RigMark Quality
  - [Qwen4-35B-A3B (#76)](https://github.com/Enntity/sparkmodelbench/pull/76): `SparkIndex 82.9`, `394.2 tok/s` structured / `221.7 tok/s` code decode, `570.8 tok/s` @ C=8, `7,012 tok/s` cold prefill @ 64K, `24/24` 2-hop needles
- **[integer-mult-bounds](https://github.com/CrocSwap/integer-mult-bounds/pulls?q=is%3Apr+is%3Amerged+author%3Achafreaky)** ([writeup](https://cfky.dev/posts/three-days-of-agent-driven-mathematics/))
  - 36 merged PRs (17 bound improvements), moving conditional κ from `0.0015242` ([#533](https://github.com/CrocSwap/integer-mult-bounds/pull/533)) to `0.0016756` ([#1196](https://github.com/CrocSwap/integer-mult-bounds/pull/1196), `+9.9%`), plus exact packing-ceiling certificates
- **[tokio](https://github.com/tokio-rs/tokio/pulls?q=is%3Apr+is%3Amerged+author%3Achafreaky)**
  - [#8979](https://github.com/tokio-rs/tokio/pull/8979): fixed `broadcast` deadlock and missed-wake bug by dropping values outside mutexes

[cfky.dev](https://cfky.dev) · [Hugging Face](https://huggingface.co/cfkydev) · [@cfky_](https://x.com/cfky_)
