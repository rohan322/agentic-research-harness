# How I picked the models

[← Back to the overview](../README.md)

No single AI model does every job here. One investigates and writes, several make forecasts, and smaller ones handle chores like reading tables and checking evidence. I didn't choose them from leaderboards. I gave each candidate real saved work from my own runs, checked what it got right, and weighed that against the cost of running it every day on about 25 cents per company.

## Who does what (November snapshot)

| Model | Job |
| --- | --- |
| **GLM 5.3 Flash** | Investigates, writes the cited brief, makes the published call |
| **Gemini 3.8 Flash** | Forecaster on the panel; automatic backup if GLM fails |
| **Claude Haiku 5.5** | Forecaster on the panel |
| **GPT-6 Luna** | Turns press releases into tables, checks search results, judges each run afterward |

## Three decisions

**1. A cheaper researcher.** GLM costs a fraction of what Gemini does per research step, but at first almost every GLM reply was rejected. Each step has to come back in a fixed format, and two of my field names were confusingly similar. Gemini had guessed what I meant; GLM put the question it had just answered where the next question belonged, in 19 of 23 replies. After I fixed the names and instructions, GLM passed 8 of 8 saved steps at about 2 cents each, against Gemini's 9 cents. It was slower, and I took that trade.

**2. Steady isn't the same as sound.** The published call needs a model that answers every time. In October repeat tests Gemini completed 18 of 18 attempts against GLM's 16 of 18, so it got the job. Then I read its reasoning: it was consistent because it repeated the same headline claims and dropped the caveats in the research. I moved publishing back to GLM, with Gemini as the backup.

**3. A good record isn't enough.** One early forecaster had a strong record, but when I took the research out of its input, its forecast barely changed: it was reading the recent price trend, not the research. I replaced it with Claude Haiku.

Two other choices mattered as much as picking the model: how hard each one is told to think, and which company hosts it. Both are in the [lessons](07-lessons.md).

Next: [How I evaluate and grade the system →](04-grading-and-results.md)

[← Overview](../README.md) · [Story](01-how-it-got-here.md) · [Retrieval](02-retrieval-and-parsing.md) · [Evals](04-grading-and-results.md) · [Probabilities](05-why-llms-hedge.md) · [Building it solo](06-multi-harness-workflow.md) · [Lessons](07-lessons.md)
