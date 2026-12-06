# What happened when I asked the models for conviction

[← Back to the overview](../README.md)

A model could write a persuasive case for a stock and still give me a number close to a coin flip. In earlier runs, the models' estimates of the probability that a stock would rise clustered between 0.35 and 0.62. I wanted to know whether asking the model to weigh the evidence explicitly would produce a score I could use.

## Taking away the middle option

On 25 saved earnings events, I asked for a case that the stock would beat its sector and a case that it would lag. Each case had to cite the research. Then the model had to give the downside case a weight from 0 to 100, in steps of ten. I removed 50 so that the model had to pick a side.

| Model | Downside weights it chose |
| --- | --- |
| GLM | 60 on 19 events, 40 on five, 30 on one |
| Haiku | 40 or 60 on all 22 events with valid replies |

GLM chose one of the two slots nearest neutral on **24 of 25** events. More importantly, did higher weights identify the stocks that actually lagged? The average downside weight was **54.6 for stocks that lagged their sector and 55.0 for those that beat it**.

## What I took from the test

The written cases gave me specific assumptions to check after earnings. The weights gave me almost the same average for the two groups. For this set of events, requiring a model to take a side did little to tell me how much weight to give its view.

That helped shape my [next revenue test](grading-and-results.md). If a model thinks rising costs or a peer's results change the outlook, I want it to put a number on the business result it expects. I can then compare the forecast with the company's release.

[Next: Three coding harnesses and off-laptop execution](multi-harness-workflow.md) · [Lessons in detail](lessons.md)
