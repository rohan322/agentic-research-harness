# Grading and results in detail

[← Back to the overview](../README.md)

A right call can rest on the wrong reason, and a wrong call can rest on useful research. So every run gets graded twice: once by the market, and once by a judge that checks the reasoning.

## How the judge works

After each release, a judge model (GPT-6 Luna) reads the company's SEC press release and the news coverage that followed. It names the drivers that actually moved the stock, then scores the research paper and every model's forecast against them.

The judge sees the outcome, so it grades in hindsight. That's deliberate. The question it answers isn't "could you have known?" but "did the research find what mattered, and did the forecast use it?"

## What it found

In the November 8 review of 45 scored events, the papers had already covered 211 of the 218 drivers the judge identified afterward.

- **167** had been flagged as decisive before the release.
- **44** more were mentioned in the paper.
- **7** were missed.

**The research is finding what matters. Turning those findings into good portfolio decisions is the gap.** On some events a forecast named four of five drivers correctly and still made the wrong buy or sell call. It knew what mattered, but didn't weigh it the way the market did.

That's the step a good portfolio manager takes from experience: what's already priced in, who holds the stock, and which result would change their view.

## Results against the sector

Each call is graded on whether the stock beat its own sector ETF over the next session, so a selloff across chips or a rally in retail doesn't count for or against the read on the company. This is the November 15, 2026 snapshot.

| | Right against the sector |
| --- | --- |
| GLM 5.3 Flash (publishes the call) | 47 of 88 (53%) |
| Claude Haiku 5.5 | 43 of 83 (52%) |
| Gemini 3.8 Flash | 44 of 92 (48%) |
| Always "beats its sector" | 54 of 92 (59%) |

How to read it:

- **Each row covers that model's available scored calls,** so the denominators differ.
- **The last row is the baseline.** Most stocks in this window beat their sector after reporting, so simply saying "beats" every time sets the bar. No model's buy and sell calls clear it yet; all of them are on paper, so a sell is hypothetical.
- **The published call has moved between models.** GLM published first, Gemini from mid-October, and GLM again since November 10. The [model page](models.md) explains why.

## What I'm working on now

All of it targets the step from findings to reaction.

- **Weigh the reaction.** The forecasting prompt now works through expectations, positioning, and how holders might respond to good, bad or mixed results.
- **Make conviction concrete.** Each model splits a hypothetical $100 between the stock and its sector ETF, which is a decision I can score more sharply than a probability that hovered near 50%.
- **Broaden the questions.** Recent analyst actions now feed the research. Cisco points to the next question: the important numbers a company doesn't guide.

Deeper write-ups are coming on context delivery, search and answering, making a contract model-agnostic, structured output across providers, bias testing, and the scoreboard method.

**Next: [Lessons in detail →](lessons.md)**

[← Back to the overview](../README.md) · [The story so far](how-it-got-here.md) · [How I picked the models](models.md)
