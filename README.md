Trying to make popular open-source libraries faster. Also working on agent harnesses, small-model training on two DGX Sparks, and SM120/SM121 CUDA kernels.

Recently:

- Contributing to [tokio](https://github.com/tokio-rs/tokio/pulls?q=is%3Apr+is%3Amerged+author%3Achafreaky) across sync and I/O internals (recently eliminated a deadlock and missed-wake bug in broadcast via [#8979](https://github.com/tokio-rs/tokio/pull/8979)).
- Took Qwen4-35B-A3B on dual DGX Sparks from ~46 to 280.6 tok/s code decode (6.1x), 1,111.5 tok/s at C=16 (5.6x), and 64K to 1M verified context with exact BF16 KV ([weights & kernels](https://huggingface.co/cfkydev/Qwen4-35B-A3B-NVFP4-DGX-Spark), [benchmark](https://github.com/Enntity/sparkmodelbench/pull/76)).
- Built a lossless SGLang stack for Inkling-2-Mini on 1x/2x DGX Spark hitting SparkIndex 88.0 (+7.3% decode and +11.7% prefill on 1x, +26–43% prefill on 2x, exact BF16 KV to 1M) ([stack](https://huggingface.co/cfkydev/Inkling-2-Mini-DGX-Spark), [benchmark](https://github.com/Enntity/sparkmodelbench/pull/83)).
- Contributed 36 merged PRs to [integer-mult-bounds](https://github.com/CrocSwap/integer-mult-bounds/pulls?q=is%3Apr+is%3Amerged+author%3Achafreaky), moving the conditional κ bound up 9.9% (0.0015242 to 0.0016756) alongside exact packing-ceiling certificates ([writeup](https://cfky.dev/posts/three-days-of-agent-driven-mathematics/)).

[cfky.dev](https://cfky.dev) · [Hugging Face](https://huggingface.co/cfkydev) · [@cfky_](https://x.com/cfky_)
