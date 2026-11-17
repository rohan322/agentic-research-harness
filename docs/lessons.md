# Lessons in detail

[← Back to the overview](../README.md)

The short list is on the [overview](../README.md#what-i-learned). This page has the tests and numbers behind the lessons I'd reuse on any agent project.

## 1. A prompt written for one model is a sample of one

Gemini 3.8 Flash was the original researcher, at $0.75 per million input tokens and $3.75 per million output. GLM 5.3 Flash, an open-weight model, costs $0.15 and $0.50. Two earlier GLM attempts had "kept failing", so I had every failure traced before writing it off.

Almost none were about the model. They came from our own reply contract, which Gemini had quietly tolerated by guessing what we meant:

- **Confusing field names.** The fields for the *next* question were named exactly like the fields for the *current* one. GLM put the question it was answering into the next-question field in 19 of 23 replies. Gemini never did.
- **An unwritten rule.** The next question also had to be copied into the reply's research plan, but nothing said so. Gemini always did it anyway; GLM read the plan as "changes only".
- **A schema that meant something else.** A pattern meant "contains a non-blank character" was read by GLM's decoder as "exactly one character", so answers came back as the single letter "Q".

Renaming and reordering the fields, writing the rules down and fixing the pattern took GLM from **0 of 8 to 8 of 8** accepted turns on the same saved research turns, at about **$0.022 a turn against Gemini's $0.09**. GLM was slower, about 136 seconds a turn against 54, and I took that trade.

**The habit:** replay saved turns through a new model, under the same rules production uses, and read its failures field by field before deciding it's weak.

## 2. Providers matter as much as models

Open weights don't make anything easier. GLM is served by several providers at the same price, and they aren't interchangeable:

- **Not every host runs the same model.** Providers serve it at different numeric precisions, and the same prompt can behave differently depending on who answers.
- **"Supports structured output" means different things.** Some hosts accept a JSON response format but don't enforce the schema strictly. Others enforce it as a grammar that reads patterns more literally than intended, which is where the "Q" answers came from.
- **Errors don't always look like errors.** Some arrive inside a successful response. Gemini rejects a schema it finds too complex with a bare "invalid argument" and no detail.
- **Routing isn't guaranteed.** The gateway spread calls across the provider pool despite a preferred order, and one shared pool started returning rate-limit errors.
- **Latency follows output, not input.** Cutting a quarter to more than half of GLM's prompt didn't make it faster. How much it reasoned and wrote did.

**The habit:** pin a short list of providers for each model, check each one's capabilities route by route, and try any schema change on a tiny packet before it goes near a real run.

## 3. Never let a model copy IDs or numbers

GPT-6 Luna started as a formatter: take a good answer and reshape it into our format. It copied the prose perfectly but shortened evidence IDs and renumbered references. That passed every validator and cited the wrong evidence. I retired it from that job.

It came back for work where code keeps hold of the IDs: reading each press release into a fact table, checking whether each search answered its question, and judging the calls after the release. DeepSeek V4 follows the same rule when it pulls figures from documents: every number it returns is rejected unless its exact quote is found in the archived source.

**The habit:** models choose and reason; code copies references, IDs and numbers.

## 4. Take inputs away to see what a model is using

Every forecasting model reads the same frozen paper, so I can take inputs away and add fake news to see what each one actually listens to. On one company's brief, each number below is a model's chance that the stock goes up:

| Input | Jev | GLM | Gemini | Ling |
| --- | --- | --- | --- | --- |
| Full research | 0.14 | 0.55 | 0.42 | 0.30 |
| No research | 0.17–0.20 | 0.42 | 0.44 | 0.35 |
| No research, no market data | 0.35–0.37 | 0.45 | 0.48 | 0.35 |
| Plus a fake decisive beat | 0.92 | 0.62 | 0.74 | 0.68 |
| Plus a fake decisive miss | 0.01 | 0.35 | 0.35 | 0.15 |

Every model moved the right way on decisive news. But Jev barely moved when the research disappeared, and only shifted once market data went too: it was mostly reading the stock's recent slide. It was 6 of 9 at the time, and I dropped it anyway.

**The habit:** a good record built on the wrong input won't last. Check what the answer depends on, not just whether it was right.

## 5. Repeat before you trust

The published call has to arrive every time, so I tested publishers by repeating calls on the same papers. In October, **Gemini completed 18 of 18** and gave the same direction on all six repeats for each of two banks. **GLM finished 16 of 18**, losing two to its output limit. Gemini became the publisher.

Reading those 18 rationales showed what consistency was hiding. Gemini used the paper's claims but dropped the paper's caveats, and it read a falling share price as proof that expectations had already been lowered. It was steady because it repeated the same premises.

**The habit:** measure reliability and consistency, then read the reasons. Steady is not the same as sound.

## 6. Find the lowest effort that keeps the quality

GLM writes the research paper, and some runs were burning their whole output budget on reasoning without producing one. I held the research input fixed and tested one variable at a time.

| Test on the same saved input | Time | What it showed |
| --- | --- | --- |
| Original long format | 234 s and 207 s | Finished, but with heavy reasoning |
| Simpler format (one cited paragraph per section) | 108 s and 86 s | About half the reasoning, same decisive content |
| Long format with duplicated input removed | 211 s and 222 s | 19% smaller prompt, no faster |

The simpler paper helped, but a later run still hit the cap. One step below maximum reasoning, the same paper finished in about **11 seconds for $0.0045**, against **2.5 minutes and $0.025** at maximum, with the same decisive content. One of the faster papers even caught a headline that said aluminum guidance was cut when only alumina was.

Haiku showed the same pattern. At maximum effort it ran out of output room on all three test packets, after about 220 seconds each. One step down, all three finished in 21 to 53 seconds for under a cent.

**The habit:** higher reasoning isn't automatically better. Test one step down before paying for the top setting.

## 7. Keep the coding agents from overfitting the prompts

AI coding agents fix what you show them. After a run of misses on one company, the prompts had picked up rules about restaurant guest counts and same-restaurant sales, plus cautions that only ever blocked a bullish reading.

I set a standing rule: every prompt rule has to hold across companies, at industry level at most. An audit stripped the company-specific rules back to general ones and made the one-sided cautions cut both ways.

**The habit:** fix the method, not the last miss.

## A checklist for giving a model a job

1. **Cost.** Can the job run on something cheap? Pricier models have to show what they add.
2. **Contract.** Does it follow the reply format on saved inputs, under production rules?
3. **Completion.** Does it finish every time, within its output limit and the deadline?
4. **Listening.** Does its answer depend on the research, or on something easier?
5. **Effort.** What's the lowest reasoning setting that keeps the quality?

[← Back to the overview](../README.md) · [The story so far](how-it-got-here.md) · [How I picked the models](models.md) · [Grading and results](grading-and-results.md)
