---
name: DeepSeek V4.1-Flash / V4-Pro
maker: DeepSeek
category: frontier-models
status: open-weight
claim: MIT-licensed open-weight line with 1M-token context; the new 552B multimodal V4.1-Flash needs a quarter of the KV-cache memory and DeepSeek says it outperforms the 1.6T V4-Pro.
metrics:
- V4.1-Flash Terminal-Bench 2.1 90.6
- V4.1-Flash DeepSWE v1.1 74.2
- V4-Pro SWE-bench Verified 80.6
- $0.30/$1.20 per 1M tokens (V4.1-Flash, peak)
source: https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017
updated: '2026-12-21'
reviewed: '2027-01-20'
---

DeepSeek's V4 line reached its API on 24 April 2026; V4-Pro (1.6T parameters, 49B active) went generally available on 13 August with low, high and max thinking effort and half-price off-peak hours. On 10 September DeepSeek released V4.1-Flash, a 552B mixture-of-experts model with native image input and a new encoder-decoder design that needs a quarter of the HBM for its KV cache, and DeepSeek says tests by multiple parties put it ahead of V4-Pro on performance, cost and speed. Both models have 1M-token contexts and MIT-licensed weights on Hugging Face, and V4.1-Flash now answers to the `deepseek-flash` API name at $0.30/$1.20 per million tokens at peak. In mid-October DeepSeek published V4.1-Flash-1017, which its model card calls a minor update, also under the MIT licence. For builders this is one of the cheapest near-frontier options, and it can be self-hosted.

On 14 December DeepSeek released V4.1-Flash-1214, which replaces 1017 behind `deepseek-flash` and adds parallel tool calls and background computer use. Its notes link weights on Hugging Face and ModelScope but name no licence, so check the model card before assuming MIT (notes: https://api-docs.deepseek.com/news/news261214/). The 1017 card's weight files total 763B, against the 552B DeepSeek gave at launch, and I could not reconcile the two.
