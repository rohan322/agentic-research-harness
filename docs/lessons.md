# Lessons in detail

[← Back to the overview](../README.md)

The concrete bugs, controlled replays, and numbers behind the eight habits I'd carry into any agent build.

## 1. A prompt tuned to one model is a sample of one

GLM 5.3 Flash ($0.15 / $0.50 per 1M tokens) failed validation repeatedly where Gemini 3.8 Flash ($0.75 / $3.75) succeeded. Tracing every rejected turn showed contract bugs Gemini had quietly guessed around:

- **Duplicate-sounding field names** - GLM put the question it just answered into the *next-question* slot in **19 of 23** replies.
- **Unwritten plan rule** - the next question also had to be copied into the research plan without the prompt saying so.
- **Regex trap** - grammar decoders read `\S` ("non-blank") as a single-character match, returning `"Q"`.

Fixing those three took GLM from **0 of 8 to 8 of 8** accepted turns on saved inputs, cutting turn cost from **$0.09 to $0.022** (136 s vs. 54 s).

**The habit:** replay saved production turns through a second model and inspect rejected fields before blaming the model.

## 2. Open-weight providers aren't interchangeable

Serving the exact same open model across hosts exposed major drift: different quantizations, loose JSON mode vs. strict grammar compilation, upstream errors wrapped inside HTTP 200 replies, and Gemini rejecting nested schemas with bare `invalid argument` 400s. Meanwhile, trimming 25-60% of GLM's input prompt barely changed speed - latency tracked *output* tokens.

**The habit:** pin a verified provider shortlist per model and test schema edits against a tiny canary packet first.

## 3. Never let a model transcribe IDs or numbers

GPT-6 Luna started as a schema formatter: its prose was spotless, yet it truncated evidence hashes and renumbered citations - passing schema validation while citing the wrong sources. Luna now only runs where code owns IDs ([model roles](models.md)), and DeepSeek's extracted figures are rejected unless code finds the exact quote and number in the archived text.

**The habit:** models choose and synthesize; deterministic code copies IDs, citations, and verified numbers.

## 4. Check the evidence that reaches the model

When a brief misses a disclosed figure, I replay the question and inspect the passages delivered to the researcher. That's how I traced a missing revenue figure to duplicate wire stories competing for space. [The retrieval trace](retrieval-and-parsing.md)

**The habit:** when a fact goes missing, audit what the model actually received before tuning the search.

## 5. Strip inputs out to see what drives the call

Running the panel on one brief while removing inputs and injecting synthetic news exposed what each model actually read (values show `P(stock up)`):

| Input variation | Jev | GLM | Gemini | Ling |
| --- | --- | --- | --- | --- |
| Full research brief | 0.14 | 0.55 | 0.42 | 0.30 |
| Research removed | 0.17-0.20 | 0.42 | 0.44 | 0.35 |
| Research + market data removed | 0.35-0.37 | 0.45 | 0.48 | 0.35 |
| + synthetic beat / miss | 0.92 / 0.01 | 0.62 / 0.35 | 0.74 / 0.35 | 0.68 / 0.15 |

Jev barely budged without research and jumped only when price history disappeared - so I cut it despite a **6 of 9** live record.

**The habit:** remove one input at a time and measure how much the forecast moves.

## 6. Repeat the original prompt alongside the edit

I tested a prompt change on 42 saved events. The original live run got **19** stock directions right, the edited prompt got **18**, and an unchanged repeat got **22**. With only the first two scores, I could easily have blamed the edit for a difference of one call.

**The habit:** run the original and the edit against the same saved inputs and read the explanations for the calls that changed.

## 7. Step reasoning effort down before paying for max

Holding a saved research packet fixed isolated brief format vs. reasoning effort:

| Variant on the same saved input | Latency | Takeaway |
| --- | --- | --- |
| Original multi-part brief (max effort) | 234 s & 207 s | Heavy chain-of-thought spend |
| Simpler brief (one cited paragraph/section) | 108 s & 86 s | ~50% faster, kept key content |
| Original brief, duplicate inputs trimmed (−19%) | 211 s & 222 s | Smaller prompt, zero speedup |

Dropping reasoning effort one notch below max cut GLM brief writing from **2.5 minutes ($0.025) to ~11 seconds ($0.0045)** with identical decisive findings, and took Haiku from 3-for-3 output-cap timeouts (~220 s) to 3-for-3 passes (21-53 s, <$0.01).

**The habit:** benchmark one reasoning step below maximum before paying for the top setting.

## 8. Stop coding agents from patching the last miss

After misses on a restaurant chain, coding agents quietly added guest-count rules and one-way bearish cautions to shared prompts. Every rule is now audited for cross-industry generality across all three harnesses ([workflow details](multi-harness-workflow.md)).

**The habit:** fix the general method, never the last miss.

## 5-point model qualification checklist

1. **Cost** - can an open-weight or cheap tier run it under budget?
2. **Contract** - does it pass strict schema checks on saved turns?
3. **Completion** - does it finish reliably inside token and latency caps?
4. **Sensitivity** - do input-removal probes prove it uses the brief?
5. **Effort & noise** - what is the lowest reasoning tier that holds quality, and how wide is repeat variance?

[← Overview](../README.md) · [Story](how-it-got-here.md) · [Retrieval](retrieval-and-parsing.md) · [Models](models.md) · [Evals](grading-and-results.md) · [The conviction test](why-llms-hedge.md) · [3-harness workflow](multi-harness-workflow.md)
