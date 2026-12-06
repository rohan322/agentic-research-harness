# Building an AI research agent that gets graded every day

I built a research agent to see what it could learn about a company before earnings using public information. It chooses which questions to ask, looks for answers in filings and peer reports, and writes a cited brief. Before the company reports, several models read that same brief and record their forecasts. The next day I can go back to the evidence behind each call.

The research holds up. In a review of 45 releases, the briefs had already covered 211 of the 218 business issues that mattered afterward. The stock calls didn't: against each stock's sector, they did no better than always picking one side. That left me with a more direct question: when the agent finds a reason to disagree with analysts on quarterly revenue, does it get closer to what the company reports?

**Deep dives** · [The story so far](docs/how-it-got-here.md) · [Retrieval & parsing](docs/retrieval-and-parsing.md) · [Model selection](docs/models.md) · [Evals & results](docs/grading-and-results.md) · [The conviction test](docs/why-llms-hedge.md) · [3-harness workflow](docs/multi-harness-workflow.md) · [Lessons in detail](docs/lessons.md)

## Why earnings

Trading has always interested me, so my first build was a fixed pipeline of roughly ten specialist agents. It left no room to chase a clue dynamically, and whenever a paper trade lost money, I had ten sets of decisions to untangle ([why I moved the research to earnings](docs/how-it-got-here.md)).

Earnings gave one researcher room to investigate against an un-gameable scoreboard (all on paper):

- **Adaptive investigation** - start from prior filings, spot a peer read-through, and choose what to ask next.
- **Hard deadline** - freeze the brief and every forecast before the company reports.
- **Traceable answer key** - see the next day whether a miss came from an unasked question or a bad forecast.

## How it works

```mermaid
flowchart TB
    SP["1. Seed packet<br/>the company's last releases<br/>and analyst consensus"]
    subgraph WF["2. Research loop: the agent decides"]
        direction LR
        R(["Researcher agent<br/>picks the next question<br/>or decides it's done"])
        T["Retrieval tools<br/>SEC filings, archive, web<br/>quote-checked passages"]
        R -- "question" --> T
        T -- "cited passages" --> R
    end
    subgraph OUT[" "]
        direction LR
        B["3. Cited brief<br/>written up and frozen<br/>before the release"]
        F["4. Forecast panel<br/>each model reads the<br/>same brief and calls it"]
        J["5. Next trading day<br/>scored against the sector<br/>judge checks the reasons"]
        B --> F --> J
    end
    SP --> WF
    WF -- "done, or out of budget" --> OUT
    classDef step fill:#f6f8fa,stroke:#8c959f,color:#1f2328
    classDef agent fill:#ddf4ff,stroke:#54aeff,color:#0a3069
    class SP,T,B,F,J step
    class R agent
    style WF fill:#fff8c5,stroke:#d4a72c,stroke-width:1px,color:#3b2300
    style OUT fill:none,stroke:none
```

Once the researcher finishes, a fresh model call turns its findings into a cited brief. Every forecaster sees the same evidence and unresolved questions. Because the researcher may make several calls per company, I use an open-weight model for the investigation and write-up. Model and search usage together costs roughly $0.25 per event. [How I picked the models](docs/models.md)

One of the hardest parts was getting the right passage in front of the researcher. A search found a company's revenue figure, but duplicate releases filled the available space before the figure reached the model. [How I traced the missing evidence](docs/retrieval-and-parsing.md)

| The model decides | Code enforces |
| --- | --- |
| Which question to ask next and when to stop | Hard caps on turns, wall-clock time, and spend |
| Which figures to pull from a source | Exact-quote check: passage and number must exist in the archived source |
| What the findings imply for the forecast | Pre-release cutoff freeze, saved audit trail, and next-day scoring |

### Inside one run - Cisco, November 12, 2026

1. **Seed prep (automatic).** Code pulled Cisco's prior SEC releases and consensus - surfacing last quarter's 35% product-order jump, a $7.5B AI order target, and a 65-66% margin guide before the agent ran a single search.
2. **Investigation (4 turns, 5 questions, 7 searches).** Spotting two tensions in that table - *AI order pace* and *memory costs vs. margins* - the researcher checked Micron on memory pricing, Arista and Microsoft on cloud demand, and analyst previews.
3. **Cited brief.** Synthesis leaned on that prior 35% order jump to support a revenue beat, without asking whether early customer buying made total orders tough to repeat.
4. **Frozen calls (11:23 a.m. PT).** From the same brief, GLM called Cisco up 0-2%; Gemini called it down expecting a flat outlook.
5. **Release and outcome.** At 1:06 p.m. PT Cisco reported $18.5B in revenue, raised its outlook, and lifted the AI target to $9B. Over the next trading session, the stock fell 6.2% while its sector fell 2.3%.

**What the trace caught:**
- **An unasked question** - coverage zeroed in on total order growth slowing from 35% to 21%; the agent tracked guided AI orders and never tested total order durability.
- **Right call, false premise.** Gemini got the direction right. Its reason was that Cisco would hold its outlook steady. The release let me check that premise directly.

## One agent across industries

Across 355 large companies, the exact same prompts run with zero sector templates - the questions shift with the evidence:

| Company | What the agent investigated |
| --- | --- |
| Cisco | AI orders against the $7.5B target and memory-cost pressure on margins |
| JPMorgan | Net interest income and expenses against full-year guidance |
| Alcoa | Realized metal prices, alumina losses, and consensus accounting basis |
| Applied Materials | Semiconductor equipment revenue and next-quarter guidance bar |

## How I evaluate it and where it stands

I save every input as well as every output, so I can rerun an event, remove an input to see what a forecast depends on, or repeat a prompt to measure noise. After each live run, a judge model reads the release and the coverage that followed, then checks the brief and every forecast against what happened.

### What those checks found

**1. The stock calls did no better than picking a side.** Each call is graded on whether the stock beat its sector ETF over the next session:

| Strategy (through Nov 25, 2026) | Correct against sector |
| --- | ---: |
| Agent's published call | 56 of 118 (47%) |
| Always say "beats its sector" | 67 of 118 (57%) |
| Always say "lags its sector" | 51 of 118 (43%) |

**2. The research put the right issues on the page.** In a November 8 review of 45 events, the judge named 218 business drivers in hindsight. Before earnings, the briefs had already flagged **167** as decisive, mentioned **44** more, and missed only **7**. That measures coverage: the agent rarely got blindsided, though a brief can flag rising costs and still misjudge how much they hit margins.

**3. Seeing the release didn't fix the stock call.** In a separate replay I gave GLM the actual earnings releases for 21 past events and asked whether each stock would rise or fall. It got **7 right**, down from **11** before it saw the releases, calling 17 rises when only nine stocks rose. Asking the models for a [conviction score](docs/why-llms-hedge.md) didn't separate winners from losers either.

The research reads the business well; the next-day stock move often turns on what comes after the release, like the earnings call. So my next test keeps the researcher and changes the target to quarterly revenue. I'll freeze the agent's estimate and the simple benchmarks before earnings, then compare how far each lands from the reported figure. [How the forecasts are graded](docs/grading-and-results.md)

## Operating it solo

I built and run the project on entry-level AI coding plans and one small Linux VM ([how the multi-harness and off-laptop workflow runs](docs/multi-harness-workflow.md)):

- **Three coding harnesses, one repo ledger.** When quota caps hit mid-task, **Claude**, **OpenAI (Codex)**, and **Gemini** hand off seamlessly via an append-only ledger (reading only the rules header and recent tail) and cross-critique each other's plans.
- **Write locally, execute off-laptop.** Unattended daily `systemd` runs and slow 21- or 42-event replays run detached in isolated snapshots on the remote VM, so I can shut my laptop and come back to saved receipts.

Five habits that stuck ([test tables and numbers in lessons](docs/lessons.md)):
- **Audit the delivered prompt, not search hits** - deduplication beat fancier retrieval.
- **Pin open-weight providers** - precision, schema enforcement, and silent HTTP 200 errors vary by host.
- **Rerun the original beside every edit** - on 42 saved events an unchanged rerun scored 22 against the live run's 19, a bigger swing than the edit I was testing (18).
- **Grade premises, not just outcomes** - catch lucky calls and models leaning on the price trend instead of the research.
- **Keep coding agents from patching the last miss** - every prompt rule must hold across industries.

---

<sub>Paper only; no real money traded. No production code, prompts, or credentials in this repo. Not financial advice. Contact: [GitHub](https://github.com/rohan322)</sub>
