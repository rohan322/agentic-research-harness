# How I evaluate and grade the system

[← Back to the overview](../README.md)

Everything on the earlier pages only matters if I can tell whether it worked. Earnings make that possible: the agent finishes its research and every model records a forecast before the company reports, and the next day I find out what actually happened.

That lets me ask two separate questions. Did the research find what mattered to the business? And did the forecasts turn that research into the right call on the stock?

## 1. Did the research find what mattered?

After each company reports, a judge model reads the press release and the news coverage that followed, and lists the issues that actually drove the results: things like order growth, margins or guidance. Then it checks whether the brief, written before the release, had already raised each one. In a November 8 review of 45 events, it listed 218:

| How the brief treated the driver | Count |
| --- | ---: |
| Flagged it as decisive | 167 |
| Mentioned it elsewhere | 44 |
| Missed it | 7 |

So the briefs covered **211 of 218**. That measures whether the research raised the right issues, not whether it predicted the numbers: a brief can flag margins as the thing to watch and still guess the margin wrong.

## 2. Did the stock call beat simply picking a side?

Each forecast says whether the stock will do better or worse than its industry over the next trading day, measured against a fund that tracks that industry (a sector ETF). A stock that falls 2% while its industry falls 5% counts as beating it.

| Through November 25, 2026 | Right against the sector |
| --- | ---: |
| The published call | 56 of 118 (47%) |
| Always say "beats its sector" | 67 of 118 (57%) |
| Always say "lags its sector" | 51 of 118 (43%) |

## 3. Would seeing the results have helped?

On November 28 I replayed 21 past events and gave GLM something it never has in real life: the company's actual earnings release, alongside the original brief. I asked a simpler question, whether the stock would rise or fall. Before, it had 11 of the 21 right. With the results in hand, it got **7 of 21**, predicting rises for 17 stocks when only nine rose. It kept reading a good report as a rising stock.

DocuSign shows what a single up-or-down grade hides. On December 3, Haiku correctly expected an earnings beat and put next quarter's revenue guidance near $910 million, in line with analysts. It missed that the company would raise its growth outlook. It called the stock down, and the stock rose 14.5%. One "wrong" grade mixed a number it read well, a raise it missed, and a stock call that said little about either.

## 4. How I'll grade the next revenue forecast

Before each release, I'll save the agent's quarterly revenue estimate, analyst consensus, and an estimate that adjusts consensus for the company's usual surprise. Where management has provided comparable guidance, I'll include that as a benchmark too.

**Reported revenue is the answer key.** Once the company reports, I can measure how far each forecast was from the same actual figure. Across events, the question is whether the agent's adjustments bring it closer than those benchmarks. That's the bar. Operating metrics, like subscriber or order counts, come next.

Next: [What happened when I asked the models how sure they were →](05-why-llms-hedge.md)

[← Overview](../README.md) · [Story](01-how-it-got-here.md) · [Retrieval](02-retrieval-and-parsing.md) · [Models](03-models.md) · [Probabilities](05-why-llms-hedge.md) · [Building it solo](06-multi-harness-workflow.md) · [Lessons](07-lessons.md)
