# How I picked the models

[← Back to the overview](../README.md)

Every model here has one job, and keeps it only while the tests say it should. Cost comes first: at about $0.25 an event, the heavy lifting has to run on something cheap. After that, a model has to follow the reply format, finish every time, and actually use the research.

## Who does what

| Model | Job |
| --- | --- |
| **GLM 5.3 Flash** (open weights) | Researches, writes the paper, makes the published call |
| **Gemini 3.8 Flash** | Second opinion on the panel; takes over if GLM fails |
| **Claude Haiku 5.5** | Third opinion on the panel |
| **GPT-6 Luna** | Reads the press releases up front, checks the searches, judges the calls afterward |
| **DeepSeek V4** | Backup for pulling figures out of documents |

Jev, Ling Flash Fin and Qwen3 30B had jobs earlier on. Jev's exit is below.

## Four decisions

### 1. A cheaper researcher

Gemini was the original researcher. GLM, an open-weight model, costs a fraction as much, but earlier attempts with it kept failing. Before writing it off, I had the failures traced.

Almost none were GLM's fault. Our reply format had confusing field names and rules nobody had written down, and Gemini had quietly worked around them. Once we fixed the format, GLM went from **0 of 8 to 8 of 8** accepted research turns, at about **$0.02 a turn against Gemini's $0.09**.

### 2. Who publishes the call

The published call has to arrive every time, so I repeat calls on the same papers. In October Gemini finished **18 of 18** and GLM **16 of 18**, so Gemini published.

Reading Gemini's reasons showed the catch: it was steady because it kept repeating the same premises and dropping the paper's caveats. Steady isn't the same as sound. In November I moved publishing back to GLM with a new portfolio-manager-style prompt, and Gemini became the backup.

### 3. Who sits on the panel

I check what each model is really listening to by taking inputs away. Jev barely changed when I removed all the research, and moved a lot when I removed the market data too. It was mostly reading the stock's recent price.

It was 6 of 9 at the time, and I dropped it anyway: a good record built on the wrong input won't last. Claude Haiku 5.5 took its seat.

### 4. How hard each model thinks

Higher reasoning settings aren't automatically better. Some GLM papers burned their whole output budget without finishing. One step below maximum, the same paper took about **11 seconds instead of 2.5 minutes**, at about a fifth of the cost, with the same key content.

Haiku showed the same pattern. At maximum it ran out of room on every test; one step down, it finished every time for under a cent.

## Providers matter too

Open weights don't make things easier. The same open model can behave differently depending on which provider serves it: some enforce the response format strictly and some don't, errors can hide inside successful replies, and speed varies. I pin a short list of providers for each model and test any format change on a tiny input first.

The tests behind these decisions, with the full numbers, are in [lessons in detail](lessons.md).

**Next: [Grading and results in detail →](grading-and-results.md)**
