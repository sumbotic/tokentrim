# Model Quality Tiers

Quality tiers drive deterministic downgrade recommendations in the cost engine.
Each user workload line specifies a required quality bar:

- **`frontier`** → `"must stay frontier"` (only `frontier`-tier models qualify for that task)
- **`mid`** → `"good enough is fine"` (`frontier` and `mid` models qualify)
- **`budget`** → `"cheapest that works"` (all three tiers qualify: `frontier`, `mid`, `budget`)

> **Why per-task tiers?** A small model is rarely right for multi-step agentic tool calling, but it's often *more* than enough for ticket tagging (`classification/extraction`). Assigning tiers per task type prevents naive global rankings and keeps recommendations defensible.

### Primary public sources referenced
- **LMArena (Chatbot Arena Elo):** https://arena.ai/
- **SWE-bench (Verified & Pro):** https://www.swebench.com/ and https://scale.com/leaderboard/swe_bench_pro
- **LiveBench (contamination-free reasoning, coding, agentic):** https://livebench.ai/
- **Artificial Analysis Intelligence Index:** https://artificialanalysis.ai/leaderboards/models
- **Provider model docs:** OpenAI, Anthropic, Google AI, Mistral, DeepSeek, Groq (linked in [PRICING_SOURCES.md](./PRICING_SOURCES.md))

---

## `chat`

| Tier | Models | Source / Evidence |
| --- | --- | --- |
| `frontier` | `gpt-6.3-astra`, `claude-fable-5-2`, `claude-opus-5-5`, `gemini-4-carbon`, `mistral-large-4`, `deepseek-v4-pro` | Top preference / Intelligence Index cluster on LMArena (https://arena.ai/) & Artificial Analysis (https://artificialanalysis.ai/leaderboards/models); `deepseek-v4-pro` & `mistral-large-4` sit in upper competitive tier directly behind #1–#3. |
| `mid` | `gpt-6.1-terra`, `claude-sonnet-5-5`, `gemini-3.8-flash`, `deepseek-flash`, `llama-3.3-70b-versatile`, `mistral-small-4` | Strong conversational quality and instruction following per LMArena / Artificial Analysis / provider model overviews, tuned for speed and everyday chat. |
| `budget` | `gpt-6-luna`, `claude-haiku-5-5`, `gemini-3.1-flash-lite`, `llama-4-scout-17b-16e-instruct`, `llama-3.1-8b-instant`, `ministral-3-3b` | High-throughput, latency-sensitive small models designed for simple FAQ/chat and routing (provider docs). |

**Judgment note:** Placed `mistral-large-4` and `deepseek-v4-pro` in `frontier` for general chat because human-preference gaps at the top are narrow for everyday dialogue, even though proprietary leaders edge them out on specialized reasoning/coding benchmarks.

---

## `classification/extraction`

| Tier | Models | Source / Evidence |
| --- | --- | --- |
| `frontier` | `gpt-6.3-astra`, `claude-fable-5-2`, `claude-opus-5-5`, `gemini-4-carbon`, `gpt-6.1-terra`, `claude-sonnet-5-5`, `gemini-3.8-flash`, `mistral-large-4`, `deepseek-v4-pro` | Structured output reliability and instruction-following benchmarks (LiveBench https://livebench.ai/ & provider JSON-schema docs). |
| `mid` | `deepseek-flash`, `mistral-small-4`, `llama-3.3-70b-versatile`, `gpt-6-luna`, `claude-haiku-5-5`, `gemini-3.1-flash-lite` | Anthropic explicitly positions Haiku for high-volume classification/extraction/routing; OpenAI/Google position mini/nano/lite tiers similarly. |
| `budget` | `llama-4-scout-17b-16e-instruct`, `llama-3.1-8b-instant`, `ministral-3-3b` | Cost-floor open-weight / edge models suited for high-volume tagging, sentiment, and simple JSON extraction with strict schema validation. |

**Judgment note:** Intentionally promoted `gpt-6.1-terra`, `claude-sonnet-5-5`, and `gemini-3.8-flash` to `frontier` for this task (and `gpt-6-luna` / `claude-haiku-5-5` / `gemini-3.1-flash-lite` to `mid`). For bounded labeling/extraction, accuracy saturates well below the most expensive reasoning flagships — recommending a `$8/$40` model to tag support tickets would be wasteful.

---

## `summarisation`

| Tier | Models | Source / Evidence |
| --- | --- | --- |
| `frontier` | `gpt-6.3-astra`, `claude-fable-5-2`, `claude-opus-5-5`, `gemini-4-carbon`, `claude-sonnet-5-5`, `mistral-large-4`, `deepseek-v4-pro` | Long-context synthesis & nuance rankings across Artificial Analysis (https://artificialanalysis.ai/leaderboards/models) and provider 1M-context specs. |
| `mid` | `gpt-6.1-terra`, `gemini-3.8-flash`, `deepseek-flash`, `llama-3.3-70b-versatile`, `mistral-small-4`, `llama-4-scout-17b-16e-instruct` | Reliable multi-document condensation with strong cost/quality balance per provider docs and LiveBench language/data suites. |
| `budget` | `gpt-6-luna`, `claude-haiku-5-5`, `gemini-3.1-flash-lite`, `llama-3.1-8b-instant`, `ministral-3-3b` | Fast nightly digest and short-text summary tiers where occasional stylistic flatness is acceptable. |

**Judgment note:** Kept `claude-sonnet-5-5` in `frontier` for summarisation because its faithfulness and long-context writing match flagship quality for most editorial/report digests at half the cost of `claude-opus-5-5`.

---

## `code generation`

| Tier | Models | Source / Evidence |
| --- | --- | --- |
| `frontier` | `gpt-6.3-astra`, `claude-fable-5-2`, `claude-opus-5-5`, `gemini-4-carbon` | Top tier on SWE-bench Verified & Pro (https://www.swebench.com/, https://scale.com/leaderboard/swe_bench_pro) and LiveBench Coding (https://livebench.ai/). |
| `mid` | `claude-sonnet-5-5`, `gpt-6.1-terra`, `gemini-3.8-flash`, `deepseek-v4-pro`, `mistral-large-4`, `llama-3.3-70b-versatile` | Strong single-file/scoped coding and cost-efficiency on LiveBench Coding & SWE-bench derivatives; `deepseek-v4-pro` punches well above its price point. |
| `budget` | `deepseek-flash`, `gpt-6-luna`, `claude-haiku-5-5`, `gemini-3.1-flash-lite`, `mistral-small-4`, `llama-4-scout-17b-16e-instruct`, `llama-3.1-8b-instant`, `ministral-3-3b` | Best for autocomplete, simple scripts, boilerplate, and boilerplate test generation — not complex multi-file refactors. |

**Judgment note:** Kept `deepseek-v4-pro` and `mistral-large-4` in `mid` rather than `frontier` for coding: on tougher private/multi-language suites like SWE-bench Pro, proprietary flagships (`gpt-6.3-astra`, `claude-opus-5-5`, `claude-fable-5-2`, `gemini-4-carbon`) still maintain a meaningful lead.

---

## `RAG/Q&A`

| Tier | Models | Source / Evidence |
| --- | --- | --- |
| `frontier` | `gpt-6.3-astra`, `claude-fable-5-2`, `claude-opus-5-5`, `gemini-4-carbon`, `deepseek-v4-pro`, `mistral-large-4` | Grounded citation accuracy and large-context retrieval performance (Artificial Analysis & 1M-context provider docs). |
| `mid` | `gpt-6.1-terra`, `claude-sonnet-5-5`, `gemini-3.8-flash`, `deepseek-flash`, `llama-3.3-70b-versatile`, `mistral-small-4` | Strong grounded Q&A over retrieved chunks where retrieval quality matters as much as raw generator size. |
| `budget` | `gpt-6-luna`, `claude-haiku-5-5`, `gemini-3.1-flash-lite`, `llama-4-scout-17b-16e-instruct`, `llama-3.1-8b-instant`, `ministral-3-3b` | Fast lookup Q&A over short, clean context windows. |

**Judgment note:** In RAG workloads, hallucination rates over noisy chunks hurt more than prose quality, so I kept `claude-sonnet-5-5` / `gpt-6.1-terra` in `mid` rather than promoting them to `frontier` for strict enterprise citation use cases.

---

## `agentic/multi-step`

| Tier | Models | Source / Evidence |
| --- | --- | --- |
| `frontier` | `gpt-6.3-astra`, `claude-fable-5-2`, `claude-opus-5-5`, `gemini-4-carbon` | Highest scores on LiveBench reasoning/agentic suites (https://livebench.ai/) and SWE-bench Pro; Anthropic explicitly designates Fable 5.2 & Opus 5.5 for long-horizon agentic work. |
| `mid` | `claude-sonnet-5-5`, `gpt-6.1-terra`, `gemini-3.8-flash`, `deepseek-v4-pro`, `mistral-large-4` | Capable of well-scoped multi-step tool chains (2–5 steps) with tighter guardrails and retries. |
| `budget` | `deepseek-flash`, `gpt-6-luna`, `claude-haiku-5-5`, `gemini-3.1-flash-lite`, `mistral-small-4`, `llama-3.3-70b-versatile`, `llama-4-scout-17b-16e-instruct`, `llama-3.1-8b-instant`, `ministral-3-3b` | Suitable mainly for simple single-tool calls, sub-agent routing, or deterministic DAG steps — not open-ended planning loops. |

**Judgment note:** This is the strictest tier table on purpose. Compounding errors across 5–10 tool calls mean small models fail exponentially more often (wasting tokens on retries), so I kept even `llama-3.3-70b-versatile` in `budget` here and `deepseek-v4-pro` / `mistral-large-4` in `mid`.
