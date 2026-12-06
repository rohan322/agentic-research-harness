# What happened when I asked the models how sure they were

[← Back to the overview](../README.md)

The stock forecasts weren't good enough overall. An obvious fix was to act only on the ones the models felt sure about. That works only if a model's "sure" means something, so I tested it: when a model says it's confident, is it more likely to be right?

Short answer: no.

## First try: just ask how sure it is

I asked each model for the chance that the stock would rise. Almost every answer landed between 35% and 62%, even when the written research made a strong case. The words picked a side; the number stayed close to 50-50.

## Second try: no sitting on the fence

On 25 past earnings releases, I had each model write two short cases from the same research: why the stock would beat its industry, and why it would lag. Then it scored how strongly it believed the "lag" case, from 0 to 100, with 50 not allowed. A model that really knew would use the whole range: 90 when it was sure the stock would lag, 10 when it was sure it would beat.

That's not what happened:

- **They stepped just one notch off the middle.** GLM chose 40 or 60 on 24 of the 25 events. Haiku chose 40 or 60 every time it answered.
- **The scores didn't match the results.** GLM's average score was about 55 for stocks that lagged their industry and about 55 for stocks that beat it. The score said nothing about what happened next.

## What I took from it

Asking a model for a probability is a bad way to measure its view. Asked how sure it was, it said "about even"; forced to choose, it moved one step off center.

The written cases were the useful part. They listed specific things to check after the release, like whether orders held up or costs squeezed margins. So my [next test](04-grading-and-results.md) doesn't ask how confident the model is. It asks for a number I can check: the revenue the model expects, compared with what the company reports.

Next: [Building it solo: three coding assistants and a server →](06-multi-harness-workflow.md)

[← Overview](../README.md) · [Story](01-how-it-got-here.md) · [Retrieval](02-retrieval-and-parsing.md) · [Models](03-models.md) · [Evals](04-grading-and-results.md) · [Building it solo](06-multi-harness-workflow.md) · [Lessons](07-lessons.md)
