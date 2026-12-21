# Pricing Sources

All prices are in **USD per 1M tokens** (standard short-context paid API tier), checked on **2026-12-21**.
Total catalog: **18 models across 6 providers**.

> **Honesty & modeling notes:**
> - **Prompt caching** varies by provider: Anthropic charges a write surcharge (1.25× for 5-min TTL) plus discounted reads, whereas OpenAI, Mistral, DeepSeek, and Groq auto-cache without an explicit write surcharge. Google Context Caching applies a discounted read rate (~0.1×) plus an hourly storage fee.
> - **Batch stacking:** Anthropic and Google stack Batch API (50% off) with caching discounts. **Groq explicitly does not stack** Batch (50% off) with prompt caching.
> - **DeepSeek** currently exposes 2 active API models (legacy `deepseek-chat` / `deepseek-reasoner` aliases are retired). We include 4 Anthropic models (Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5) so the full catalog stays at 18 models.

---

## OpenAI

Official pricing docs: https://openai.com/api/pricing/

- `gpt-6.3-astra` (flagship): input $8.00 / output $40.00 per 1M tokens — https://openai.com/api/pricing/ — checked 2026-12-21
  - Prompt caching: write $0.00 surcharge (automatic; base input applies on write) / read $0.40 per 1M tokens (5% of input)
  - Batch API: 50% off input & output ($4.00 / $20.00 per 1M tokens)
  - Notes: Standard tier applies up to 272K input tokens; >272K incurs long-context multipliers (2× input/cache, 1.5× output). Fast mode is 2×; regional residency adds 10%.
- `gpt-6.1-terra` (mid-tier): input $1.00 / output $5.00 per 1M tokens — https://openai.com/api/pricing/ — checked 2026-12-21
  - Prompt caching: write $0.00 surcharge (automatic) / read $0.05 per 1M tokens (5% of input)
  - Batch API: 50% off input & output ($0.50 / $2.50 per 1M tokens)
- `gpt-6-luna` (smallest): input $0.10 / output $0.50 per 1M tokens — https://openai.com/api/pricing/ — checked 2026-12-21
  - Prompt caching: write $0.00 surcharge (automatic) / read $0.01 per 1M tokens (10% of input)
  - Batch API: 50% off input & output ($0.05 / $0.25 per 1M tokens)

---

## Anthropic

Official pricing docs: https://docs.anthropic.com/en/docs/about-claude/pricing

- `claude-fable-5-2` (flagship): input $8.00 / output $40.00 per 1M tokens — https://docs.anthropic.com/en/docs/about-claude/pricing — checked 2026-12-21
  - Prompt caching: write $10.00 (5-min TTL, 1.25×) or $16.00 (1-hr TTL, 2×) / read $0.20 per 1M tokens (0.025× input)
  - Batch API: 50% off input, output, cache write, and cache read (stacks with caching; best-effort cache hit rate in async batches)
- `claude-opus-5-5` (frontier / heavy agentic): input $4.00 / output $20.00 per 1M tokens — https://docs.anthropic.com/en/docs/about-claude/pricing — checked 2026-12-21
  - Prompt caching: write $5.00 (5-min TTL, 1.25×) or $8.00 (1-hr TTL, 2×) / read $0.20 per 1M tokens (0.05× input)
  - Batch API: 50% off (stacks with caching)
- `claude-sonnet-5-5` (mid-tier): input $2.00 / output $10.00 per 1M tokens — https://docs.anthropic.com/en/docs/about-claude/pricing — checked 2026-12-21
  - Prompt caching: write $2.50 (5-min TTL, 1.25×) or $4.00 (1-hr TTL, 2×) / read $0.10 per 1M tokens (0.05× input)
  - Batch API: 50% off (stacks with caching)
- `claude-haiku-5-5` (smallest, ≤100K input tokens): input $0.10 / output $0.50 per 1M tokens — https://docs.anthropic.com/en/docs/about-claude/pricing — checked 2026-12-21
  - Prompt caching: write $0.125 (5-min TTL, 1.25×) or $0.20 (1-hr TTL, 2×) / read $0.01 per 1M tokens (0.1× input)
  - Batch API: 50% off (stacks with caching)
  - Notes: Prompts >100K input tokens jump to $0.50 input / $2.50 output per 1M tokens.

---

## Google (Gemini)

Official pricing docs: https://ai.google.dev/gemini-api/docs/pricing

- `gemini-4-carbon` (flagship): input $4.00 / output $20.00 per 1M tokens — https://ai.google.dev/gemini-api/docs/pricing — checked 2026-12-21
  - Prompt caching (Context Caching): read ~$0.40 per 1M tokens (policy ~0.1× base input) + hourly cache storage fee ($1.00–$4.50 / 1M tokens / hr depending on model) — verify exact per-model storage fee on the live pricing page before billing projections
  - Batch API: 50% off input & output ($2.00 / $10.00 per 1M tokens)
  - Notes: Output prices include thinking/reasoning tokens where enabled.
- `gemini-3.8-flash` (mid-tier): input $0.75 / output $3.75 per 1M tokens — https://ai.google.dev/gemini-api/docs/pricing — checked 2026-12-21
  - Prompt caching (Context Caching): read ~$0.075 per 1M tokens (policy ~0.1× base input) + hourly storage fee
  - Batch API: 50% off input & output ($0.375 / $1.875 per 1M tokens)
  - Notes: **Introductory rate through 2026-12-31.** Standard rate shifts to **$1.50 input / $7.50 output** per 1M tokens on **2027-01-01**. Update the catalog value after Jan 1, 2027.
- `gemini-3.1-flash-lite` (smallest): input $0.25 / output $1.50 per 1M tokens — https://ai.google.dev/gemini-api/docs/pricing — checked 2026-12-21
  - Prompt caching (Context Caching): read ~$0.025 per 1M tokens (policy ~0.1× base input) + hourly storage fee
  - Batch API: 50% off input & output ($0.125 / $0.75 per 1M tokens)

---

## Mistral

Official pricing docs: https://docs.mistral.ai/platform/pricing/

- `mistral-large-4` (flagship): input $0.70 / output $2.10 per 1M tokens — https://docs.mistral.ai/platform/pricing/ — checked 2026-12-21
  - Prompt caching: write $0.00 surcharge (automatic, 64-token cache blocks) / read $0.07 per 1M tokens (10% of input)
  - Batch API: 50% off input & output ($0.35 / $1.05 per 1M tokens)
  - Notes: Global/EU standard inference endpoints; regional residency adds ~10%.
- `mistral-small-4` (mid-tier): input $0.15 / output $0.60 per 1M tokens — https://docs.mistral.ai/platform/pricing/ — checked 2026-12-21
  - Prompt caching: policy states 10% of input ($0.015 per 1M tokens) on supported models; not explicitly broken out on the model card snippet — verify before relying on caching savings for this model
  - Batch API: 50% off input & output ($0.075 / $0.30 per 1M tokens)
- `ministral-3-3b` (smallest): input $0.10 / output $0.10 per 1M tokens — https://docs.mistral.ai/platform/pricing/ — checked 2026-12-21
  - Prompt caching: same caveat as `mistral-small-4` (10% policy rule = $0.01 per 1M tokens; verify model-level support)
  - Batch API: 50% off input & output ($0.05 / $0.05 per 1M tokens)

---

## DeepSeek

Official pricing docs: https://api-docs.deepseek.com/quick_start/pricing

> **Peak vs. Off-Peak pricing:** DeepSeek bills **Peak** hours (01:00–04:00 & 06:00–10:00 UTC, Mon–Fri, excluding Chinese public holidays) at 2× **Off-Peak** rates. All other times (incl. weekends and full holidays) are Off-Peak. Our cost engine uses **Peak rates as the conservative baseline**, and models async/deferrable traffic as **Off-Peak (50% off)** since DeepSeek has no dedicated Batch API.

- `deepseek-v4-pro` (flagship, served by `DeepSeek-V4-Pro-0813`): input $1.32 (peak) / $0.66 (off-peak) | output $3.96 (peak) / $1.98 (off-peak) per 1M tokens — https://api-docs.deepseek.com/quick_start/pricing — checked 2026-12-21
  - Prompt caching: write $0.00 surcharge (automatic) / read $0.044 (peak) or $0.022 (off-peak) per 1M tokens
  - Batch API: Not supported (use Off-Peak scheduling for 50% off deferrable workloads)
- `deepseek-flash` (mid/small, served by `DeepSeek-V4.1-Flash-1214`): input $0.30 (peak) / $0.15 (off-peak) | output $1.20 (peak) / $0.60 (off-peak) per 1M tokens — https://api-docs.deepseek.com/quick_start/pricing — checked 2026-12-21
  - Prompt caching: write $0.00 surcharge (automatic) / read $0.006 (peak) or $0.003 (off-peak) per 1M tokens
  - Batch API: Not supported (use Off-Peak scheduling for 50% off deferrable workloads)

---

## Groq (Open-Weight Meta Llama)

Official pricing docs: https://console.groq.com/docs/models and https://groq.com/pricing/

> **No stacking rule:** Groq explicitly does **not** stack Batch API (50% off) and prompt caching (50% off). Tokens processed via Batch are billed strictly at the Batch rate regardless of cache status.

- `llama-3.3-70b-versatile` (flagship open-weight): input $0.59 / output $0.79 per 1M tokens — https://console.groq.com/docs/models — checked 2026-12-21
  - Prompt caching: write $0.00 surcharge / read $0.295 per 1M tokens (50% off input; cached tokens also excluded from TPM rate limits)
  - Batch API: 50% off input & output ($0.295 / $0.395 per 1M tokens; **does not stack with caching**)
- `llama-4-scout-17b-16e-instruct` (mid-tier open-weight): input $0.11 / output $0.34 per 1M tokens — https://console.groq.com/docs/models — checked 2026-12-21
  - Prompt caching: write $0.00 surcharge / read $0.055 per 1M tokens (50% off input)
  - Batch API: 50% off input & output ($0.055 / $0.17 per 1M tokens; **does not stack with caching**)
- `llama-3.1-8b-instant` (smallest open-weight): input $0.05 / output $0.08 per 1M tokens — https://console.groq.com/docs/models — checked 2026-12-21
  - Prompt caching: write $0.00 surcharge / read $0.025 per 1M tokens (50% off input)
  - Batch API: 50% off input & output ($0.025 / $0.04 per 1M tokens; **does not stack with caching**)
