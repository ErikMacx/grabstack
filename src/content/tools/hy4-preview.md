---
name: Hy4 Preview
maker: Tencent
category: frontier-models
status: open-weight
claim: Tencent's Apache 2.0 open-weight MoE, 770B parameters with 49B active and a 1M-token context, scoring 92.3 on GPQA Diamond and 85.4 on Terminal-Bench 2.1 by its model card's figures.
metrics:
- GPQA Diamond 92.3
- Terminal-Bench 2.1 85.4
- Apache 2.0
source: https://huggingface.co/tencent/Hy4-preview
updated: '2026-12-22'
reviewed: '2027-01-21'
---

Hy4 Preview is a preview of the next flagship from Tencent's Hy (Hunyuan) team: a 770B-parameter mixture-of-experts model with 49B active per token, 256 routed experts and a 1M-token context using a gated form of DeepSeek's sparse attention. Tencent's own tests put it at 85.4 on Terminal-Bench 2.1, and it reports a blind side-by-side review in which 163 internal experts compared it with GLM-5.3 and Kimi K3. What sets it apart is the licence: plain Apache 2.0, where Kimi K3, Qwen3.8-Max and GLM-5.3 each ship under their maker's own custom licence. It is still a preview, so expect changes before a final release.

Tencent launched the full Hy4 on 4 November 2026, with vision and computer-use features and the same price as the preview. TechNode reported that its weights were not yet released and the licence was not stated, so the preview remains the open-weight release. The Hugging Face card no longer lists the SWE-bench Pro figure, so it has been removed here.
