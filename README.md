# Building an AI research agent that gets graded every day

My research agent investigates companies before they report earnings, writes a cited research paper, and commits to a forecast before the release. The next trading day, the system scores each call against the stock's sector and reviews the reasoning behind it.

It runs on public data for roughly $0.25 of model and search usage per event. That cost constraint drives [how I pick models](docs/models.md): an open-weight model does the research and writing, and several models make forecasts from the same paper so I can compare what each contributes.

The research is finding what matters. In a two-week review, the papers covered **211 of the 218 drivers identified by the post-release judge**. Where it falls short is turning those findings into good buy and sell decisions, and that's where I'm focusing the work now.

**Read more** · [The story so far](docs/how-it-got-here.md) · [How I picked the models](docs/models.md) · [Grading and results in detail](docs/grading-and-results.md) · [Lessons in detail](docs/lessons.md)

## Why earnings

Trading has always interested me, and it felt like a natural place to experiment with agentic workflows. I started out building a full trading pipeline, but code decided who ran next and the models mostly filled in the blanks ([how it got here](docs/how-it-got-here.md)). Earnings gave me a bounded problem with real results, where I could build something, test it against reality, and keep refining it.

- **A deadline.** Freeze the evidence and the call before the release.
- **A measurable outcome.** Compare the stock's next-session move with its sector.
- **Real research.** Work out what analysts expect, what peers have already shown, and which results could change the market's view.

Earnings supplies the answer key. Every trade decision is on paper.

## How it works

```mermaid
flowchart LR
    A["Pick today's companies"] --> B["Seed packet<br/>basic facts from the last releases"]
    B --> LOOP
    subgraph LOOP["↻ Agentic research loop"]
        direction TB
        R(["Researcher model<br/>decides what to ask"]) -- "question" --> S["Search<br/>filings, news, peers"]
        S -- "sources" --> R
    end
    LOOP -- "research complete" --> P["Research paper<br/>written up from the findings"]
    P --> F["Forecast panel<br/>each model makes its call"]
    F --> N["Next trading day<br/>scored and judged"]
    style LOOP stroke:#dddddd,stroke-width:1px,fill:none
```

Each run follows the same sequence.

1. **Pick the companies.** Find upcoming earnings reports on the calendar.
2. **Build the seed packet.** GPT-6 Luna reads the latest releases into a fact table. Add prices, analyst expectations and past reactions to give the researcher its starting point.
3. **Investigate.** GLM 5.3 Flash chooses questions, reads the retrieved evidence and decides what to ask next. The system bounds the questions, time and spend.
4. **Write the paper.** A fresh GLM call pulls the frozen findings into a cited paper covering the drivers, expectations, peer evidence, possible surprises and remaining gaps.
5. **Make the calls.** The forecasting models read the same paper and each split a hypothetical $100 between the stock and its sector ETF. GLM makes the published call; the [model page](docs/models.md) covers how each one earned its job.
6. **Score and judge.** Measure performance against the sector. GPT-6 Luna reviews the release and subsequent coverage, then assesses the paper and each forecast against the drivers it identifies.

### Dissecting one real event — Cisco, November 12

A completed run from November 12, 2026 shows what this produces.

- **Research.** Four turns and five questions, with Arista, Microsoft and Micron as peers. The deciding questions: AI infrastructure orders against Cisco's $7.5B fiscal 2027 target, and memory costs against the 65–66% gross-margin guide.
- **Paper.** It set those bars and cited last quarter's 35% product-order growth as support for a revenue beat.
- **Call.** At 11:23 PT, GLM published UP, a gain of 0–2%. Its own summary: *"a relief rally, not a re-rating."*
- **Release.** At 1:06 PT Cisco cleared every bar the call named: revenue of $18.5B against the top of the consensus range, a raised outlook, and the AI target lifted from $7.5B to $9B.
- **Grade.** The stock fell 6.2% against a 2.3% fall for its sector ETF. The call missed.

**Why this run is worth showing**

- **The review exposed a specific blind spot.** Coverage pointed to product-order growth slowing from 35% to 21%. The research had followed guided metrics and never asked about total order growth. That's the next change: questions about the numbers a company doesn't guide.
- **The reasoning gets checked too.** Gemini called DOWN because it expected an unchanged outlook. Cisco raised it. The judge caught that mismatch, so I could see how a correct call rested on a failed premise.

## One agent across industries

There are no industry templates or sector playbooks. The same prompts and the same loop handle a chipmaker, a bank and an aluminum producer. For each company the agent starts from a small seed packet and works out what matters this quarter from the evidence it finds.

The questions change with the business.

| Company | What the agent decided mattered |
| --- | --- |
| Cisco (networking) | AI infrastructure orders against the $7.5B target; memory costs against the gross-margin guide |
| JPMorgan (bank) | Net interest income and expenses against the full-year guide |
| Alcoa (aluminum) | Realized metal prices, the alumina segment's losses, and which earnings basis consensus was quoted on |
| Applied Materials (chip equipment) | Semiconductor systems revenue and next quarter's guide against consensus |

The roster now covers 355 large companies, all on the same prompts. Keeping it that general takes discipline, which is one of the [lessons](#what-i-learned) below.

## Where it stands

**The research is finding what matters.** In the November 8 review of 45 scored events, the papers had already covered 211 of the 218 drivers the judge identified after the release.

**Turning those findings into good portfolio decisions is the gap.** The buy and sell calls (all on paper, so a sell is hypothetical) don't yet beat a simple baseline. Against the sector, the best model is right 53% of the time, while calling every stock a winner would have been right 59% of the time.

| | Right against the sector, as of November 15, 2026 |
| --- | --- |
| GLM 5.3 Flash (publishes the call) | 47 of 88 (53%) |
| Claude Haiku 5.5 | 43 of 83 (52%) |
| Gemini 3.8 Flash | 44 of 92 (48%) |
| Always "beats its sector" | 54 of 92 (59%) |

So the work now is the decision step, not the research: weighing what's already priced in, who holds the stock, and which result would change their view, the way a portfolio manager would.

**[How the judge works, how to read the scoreboard, and what I'm changing next →](docs/grading-and-results.md)**

## What I learned

- **Pick a question with an answer before you pick an architecture.** My first multi-agent desk was well built and almost impossible to evaluate.
- **Give the agent room to decide and limits to work within.** Questions stay adaptive while time, spend and state have firm boundaries.
- **Going from one model to several is harder than it looks.** The prompt had quietly become tuned to the first model's habits. A cheaper model looked weak until its failures turned out to be ours. More in [how I picked the models](docs/models.md).
- **Open weights don't make it easier, and the provider matters.** The same open model behaves differently depending on who serves it: strict structured output, supported response formats, error handling and latency all vary. Picking and pinning the provider mattered as much as picking the model.
- **Test the evidence that reaches the model.** A successful search can still lose the answer during selection or formatting.
- **Grade the reasons as well as the result.** Cisco showed a right call can rest on a wrong premise.
- **Keep the coding agents from overfitting the prompts.** AI coding agents will happily patch a prompt to fix the last miss. I required every rule to hold across companies, at industry level at most, and had company-specific fixes stripped out when they crept in.
- **Cut what isn't paying.** The biggest improvement came from removing machinery, not adding it.

**[The tests and numbers behind these lessons →](docs/lessons.md)**

---

<sub>Paper only; no real money traded. No production code, prompts or credentials in this repo. Not financial advice. Contact: [GitHub](https://github.com/rohan322)</sub>
