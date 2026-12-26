---
name: MiniMax M3
maker: MiniMax
category: frontier-models
status: open-weight
claim: Open-weight model combining frontier-level coding, a 1M-token context and native image and video input, with per-token compute at 1M context cut to 1/20 of MiniMax's previous generation.
metrics:
- SWE-bench Pro 59.0%
- Terminal-Bench 2.1 66.0%
- $0.30/$1.20 per 1M tokens
source: https://www.minimax.io/blog/minimax-m3
updated: '2026-12-26'
reviewed: '2027-01-25'
---

MiniMax M3, released on 1 June 2026, has weights (about 428B parameters, 23B active) on Hugging Face under MiniMax's community licence. MiniMax has since launched MiniMax M4 (2.74T parameters, 66B active, 1M context) through its API and paid plans in December 2026. MiniMax says M4's weights will follow after safety evaluations, with no date given, and lists M4 at $0.80/$3.10 per million tokens. MiniMax's site also lists M3.1 Flash, whose details were not confirmed. M3 stays the open-weight option today. MiniMax's page says calls up to 512K input tokens bill at the standard rate, and the $0.30/$1.20 price was not re-confirmed on that page. Newer Chinese open-weight models now post higher coding scores, but M3 remains one of the cheapest ways to get 1M-token context with vision.
