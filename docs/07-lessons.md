# Lessons

[← Back to the overview](../README.md)

The earlier pages tell the story. This one collects the habits I'd bring to any AI agent project, each with the moment that taught it.

## 1. Test a prompt on a second model before you trust it

My prompt worked well on Gemini and failed almost every time on GLM, a model that costs a fraction as much. The problem wasn't GLM. Two of my instructions were ambiguous, and Gemini happened to guess what I meant. Once I made them clear, GLM passed every test step, and the cost of each research step dropped by about three quarters.

**The habit:** when a cheaper model fails, check your own instructions before you blame the model.

## 2. The same model can behave differently depending on who hosts it

Open-weight models are offered by many hosting companies. Running the same model through different hosts, I saw numbers come back at different precision, reply formats enforced strictly by some and loosely by others, and errors hidden inside replies marked as successful.

**The habit:** test the hosts, keep a short list of the ones that work, and pin each model to them.

## 3. Rerun the original before you trust an edit

I tested a prompt change on 42 saved events. The original prompt had gotten 19 right in the live run, and the edited version got 18, so the edit looked slightly worse. Then I simply reran the original prompt on the same events, and it got 22. The same prompt, run twice, moved more than the edit did.

**The habit:** every prompt test includes a rerun of the unchanged original, so you know how much results move on their own.

## 4. Make the model think less, on purpose

Many models let you set how hard they think before answering, and the top setting isn't always better. At maximum, GLM took 2.5 minutes to write a brief. One notch lower, it wrote the same findings in about 11 seconds at a fifth of the cost. Haiku at maximum ran out of room and timed out three times in three; one notch lower it passed all three for under a cent each.

**The habit:** try one step below the maximum before paying for it.

## 5. Keep coding assistants from patching the last miss

AI coding assistants are eager to fix the last failure. After a few misses on one restaurant chain, they quietly added rules about guest counts and extra warnings to prompts that every company shares. Each patch made sense on its own, but a rule written for one restaurant chain doesn't belong in prompts used for banks and chipmakers.

**The habit:** every prompt rule has to hold across industries. Fix the method, not the last miss.

[← Overview](../README.md) · [Story](01-how-it-got-here.md) · [Retrieval](02-retrieval-and-parsing.md) · [Models](03-models.md) · [Evals](04-grading-and-results.md) · [Probabilities](05-why-llms-hedge.md) · [Building it solo](06-multi-harness-workflow.md)
