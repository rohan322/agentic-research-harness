# How I picked the models

[← Back to the overview](../README.md)

The researcher can take several turns per company, so its price per turn matters. I budget roughly $0.25 per event for model and search usage. I tested candidate models on saved inputs to see which ones could complete the work within that budget.

## The lineup (November snapshot)

| Model | Job |
| --- | --- |
| **GLM 5.3 Flash** (open weights) | Investigates, writes the cited brief, makes the published call |
| **Gemini 3.8 Flash** | Panel forecaster; automatic fallback if GLM fails |
| **Claude Haiku 5.5** | Panel forecaster |
| **GPT-6 Luna** | Parses releases up front, checks search coverage, judges runs afterward |
| **DeepSeek V4** | Backup figure extractor (quote-verified in code) |

*(Jev, Ling Flash Fin, and Qwen3 30B held earlier roles - see [how it got here](how-it-got-here.md).)*

## Four selection calls

1. **A cheaper researcher.** Gemini had inferred a rule I'd never written down. GLM kept putting its current research question in the field for its next question. I clarified the instructions and field names, then replayed the same eight turns. GLM went from zero accepted turns to eight at about $0.022 per turn against Gemini's $0.09. I accepted the extra latency for that saving.
2. **Steady isn't the same as sound.** In October repeat tests, Gemini completed **18 of 18** forecast attempts vs. GLM's **16 of 18**, winning the publishing seat. Auditing its rationales reversed that call: Gemini stayed consistent by repeating headline claims and dropping caveats. Publishing went back to GLM with Gemini as fallback.
3. **Was Jev using the brief?** I wanted an independent reading of the research from each panel member. Jev had called six of nine live events correctly. When I tested it on one saved brief, removing the research barely moved its forecast; removing the market data as well moved it sharply toward neutral. It was reading the price trend, not the research. A good record built on the wrong input won't last, so I gave the seat to Haiku.
4. **Stepping reasoning effort down.** Max reasoning burned output caps on chain-of-thought. Dropping one notch cut GLM brief writing from **2.5 minutes to ~11 seconds** (at 1/5th the cost) with identical findings, and turned Haiku from 0-for-3 timeouts into 3-for-3 passes under a cent.

## Providers matter as much as models

Serving the same open-weight model across hosts produced different numeric precisions, uneven JSON-schema enforcement, and errors hidden inside HTTP 200 responses. Every model runs against a pinned provider shortlist, smoke-tested on tiny canary packets first ([full numbers and tables in lessons](lessons.md)).

Next: [How I evaluate and grade the system →](grading-and-results.md)

[← Overview](../README.md) · [Story](how-it-got-here.md) · [Retrieval](retrieval-and-parsing.md) · [The conviction test](why-llms-hedge.md) · [3-harness workflow](multi-harness-workflow.md) · [Lessons](lessons.md)
