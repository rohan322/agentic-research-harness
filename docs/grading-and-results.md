# How I evaluate and grade the system

[← Back to the overview](../README.md)

I save the brief and every forecast before the company reports. Afterward I can ask two different questions. Did the researcher identify what mattered to the business? Did the forecaster use that research to call the stock's performance against its sector?

## 1. Did the brief identify the important issues?

In a November 8 review of 45 events, the judge read the earnings releases and subsequent coverage and identified 218 business drivers in hindsight. The judge checked where those drivers appeared in the pre-release briefs.

| How the brief treated the driver | Count |
| --- | ---: |
| Flagged it as decisive | 167 |
| Mentioned it elsewhere | 44 |
| Missed it | 7 |

The briefs covered **211 of 218** drivers. That measures coverage. A researcher can correctly flag margins as the issue to watch and still overestimate the margin the company will report.

## 2. Did the stock beat its sector?

For this grade, a stock that falls 2% while its sector falls 5% counts as beating its sector. Through November 25, the published forecast got **56 of 118** calls right. Always predicting the stock would beat its sector got **67** right. Always predicting it would lag got **51** right.

The earlier November 15 snapshot below covers each model's available scored calls. The published series above follows whichever model was the publisher on the day. [How I chose the publisher](models.md)

| Model (Nov 15 snapshot) | Right against sector |
| --- | ---: |
| GLM 5.3 Flash | 47 of 88 (53%) |
| Claude Haiku 5.5 | 43 of 83 (52%) |
| Gemini 3.8 Flash | 44 of 92 (48%) |
| Always "beats its sector" | 54 of 92 (59%) |

## 3. What changed when the model could see the release?

On November 28 I replayed 21 past events with a different question: **would the stock price rise or fall?** Sector performance played no part in this score. GLM got 11 of the 21 right using its original pre-release information. I gave it the same briefs plus the actual earnings releases. It then got **7 of 21** right, predicting rises for 17 stocks when only nine rose.

DocuSign showed what a stock-direction grade leaves out. On December 3, Haiku expected an earnings beat and put next quarter's revenue guidance near $910 million. Management guided to $910-912 million. Analyst consensus was already $910 million. Haiku also expected the annual recurring revenue growth outlook to hold steady. Management raised it. The model called the stock down, and it rose 14.5%. One "wrong" grade covered a guidance figure it read correctly, an outlook raise it missed, and a stock call that said little about either.

## 4. How I'll grade the next revenue forecast

Before each release, I'll save the agent's quarterly revenue estimate, analyst consensus, and an estimate that adjusts consensus for the company's usual surprise. Where management has provided comparable guidance, I'll include that as a benchmark too.

**Reported revenue is the answer key.** Once the company reports, I can measure how far each forecast was from the same actual figure. Across events, the question is whether the agent's adjustments bring it closer than those benchmarks. Operating metrics come next.

Next: [The conviction test](why-llms-hedge.md) · [Lessons in detail →](lessons.md)

[← Overview](../README.md) · [Story](how-it-got-here.md) · [Retrieval](retrieval-and-parsing.md) · [Models](models.md) · [3-harness workflow](multi-harness-workflow.md)
