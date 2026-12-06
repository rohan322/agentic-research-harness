# Building an AI research agent that gets graded every day

I built an AI agent that researches public companies before they report quarterly earnings. Nobody tells it what to look for. It reads the company's filings, checks what competitors have already reported, decides which questions matter this quarter, and writes up what it found with sources. Then several AI models read that write-up and each makes a forecast, all before the company reports.

Earnings make a good test because the answer arrives the next day. The company publishes its results, the stock moves, and I can check both the forecasts and the research behind them.

I built it under two constraints: public information only, and about 25 cents of AI and search costs per company. That budget shaped most of my design choices, starting with [which models do which job](docs/03-models.md).

**Where it stands.** The research holds up: when a reviewer model went back after the results, the agent had usually already spotted the issues that ended up mattering. The forecasts of how the stock would move did no better than always guessing the same way. So I'm keeping the research engine and pointing it at a cleaner question: can it predict the revenue a company will report?

**Deep dives** · [The story so far](docs/01-how-it-got-here.md) · [Retrieval](docs/02-retrieval-and-parsing.md) · [Picking the models](docs/03-models.md) · [Evals and results](docs/04-grading-and-results.md) · [Asking for probabilities](docs/05-why-llms-hedge.md) · [Building it solo](docs/06-multi-harness-workflow.md) · [Lessons](docs/07-lessons.md)

## Why earnings

Trading has always interested me, so my first build was a simulated trading desk: a fixed line of specialist agents passing each trade idea along. When a trade lost money, I couldn't tell which agent's decision was wrong, and none of them could stop to dig into a clue ([the story so far](docs/01-how-it-got-here.md)).

Earnings gave me what the desk lacked:

- **Room to investigate.** One researcher starts from the company's last results and decides what to ask next, like checking a competitor that has already reported.
- **A hard deadline.** The research and every forecast are frozen before the company reports.
- **A traceable answer.** The next day I can see whether a miss came from a question the agent never asked or from a forecast that misread good research.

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

The **seed packet** is the starting point: code gathers the company's recent results and what analysts expect, and a model turns the latest press releases into a clean table of figures. From there the researcher works on its own. It asks a question, gets back passages from filings and the web, and decides what to ask next, until it's satisfied or reaches its limits on time and spend. A separate model call writes the findings up as a cited **brief**. Every forecaster reads that same brief, so differences between their calls come from the models, not the evidence.

The hardest part wasn't the reasoning. It was getting the right passage, with the right number in it, in front of the model. [How retrieval works, and what broke](docs/02-retrieval-and-parsing.md)

| The model decides | Code enforces |
| --- | --- |
| Which question to ask next and when to stop | Hard caps on turns, wall-clock time, and spend |
| Which figures to pull from a source | Exact-quote check: passage and number must exist in the archived source |
| What the findings imply for the forecast | Pre-release cutoff freeze, saved audit trail, and next-day scoring |

### Inside one run: Cisco, November 12, 2026

1. **Starting point.** Cisco's last results showed product orders up 35%, a $7.5B target for AI orders, and a 65-66% gross margin forecast.
2. **Investigation.** The researcher focused on two tensions: how fast AI orders were growing, and whether rising memory costs would squeeze margins. It checked Micron on memory prices, Arista and Microsoft on cloud demand, and analyst previews.
3. **Brief.** It leaned on last quarter's 35% order growth to argue for a revenue beat, without asking whether customers had ordered early.
4. **Forecasts (11:23 a.m. PT).** GLM called the stock up 0-2%. Gemini called it down, expecting Cisco to keep its outlook flat.
5. **Result.** At 1:06 p.m. PT Cisco reported $18.5B in revenue, raised its outlook and lifted its AI target to $9B. Over the next trading session the stock fell 6.2%, against 2.3% for its industry.

**What the review caught:**

- **A question the agent never asked.** Coverage focused on total order growth slowing from 35% to 21%. The agent had tracked AI orders and never checked whether the rest would hold up.
- **A right call for the wrong reason.** Gemini got the direction right, but its reason was wrong: Cisco raised its outlook.

## One agent across industries

The same prompts run across 355 large companies, with no industry-specific templates. The questions change with the evidence:

| Company | What the agent investigated |
| --- | --- |
| Cisco | AI orders against the $7.5B target and memory-cost pressure on margins |
| JPMorgan | Interest income and expenses against the bank's full-year forecast |
| Alcoa | Aluminum prices, losses in its alumina business, and which earnings figure analysts were quoting |
| Applied Materials | Chip-equipment sales and next quarter's forecast against what analysts expect |

## How I evaluate it and where it stands

I save every input as well as every output, so I can rerun an event, remove an input to see what a forecast depends on, or repeat a prompt to measure noise. After each company reports, a **judge** model reads the release and the news coverage that followed, lists the issues that actually mattered, and checks the brief and every forecast against them.

### What those checks found

**1. The stock calls did no better than picking a side.** Each call says whether the stock will beat its industry over the next trading day, measured against a fund that tracks that industry (a sector ETF):

| Strategy (through Nov 25, 2026) | Correct against sector |
| --- | ---: |
| Agent's published call | 56 of 118 (47%) |
| Always say "beats its sector" | 67 of 118 (57%) |
| Always say "lags its sector" | 51 of 118 (43%) |

**2. The research put the right issues on the page.** In a November 8 review of 45 events, the judge named 218 issues that drove the results, such as order growth, margins or guidance. Before earnings, the briefs had already flagged **167** as decisive, mentioned **44** more, and missed only **7**. That measures coverage: the agent rarely got blindsided, though a brief can flag rising costs and still misjudge how much they hit margins.

**3. Seeing the release didn't fix the stock call.** In a separate replay I gave GLM the actual earnings releases for 21 past events and asked whether each stock would rise or fall. It got **7 right**, down from **11** before it saw the releases, calling 17 rises when only nine stocks rose. And [asking the models for probabilities](docs/05-why-llms-hedge.md) didn't help: their answers hovered near 50-50 and didn't separate winners from losers.

The research reads the business well; the next-day stock move often turns on what comes after the release, like the earnings call. So my next test keeps the researcher and changes the target to quarterly revenue. I'll freeze the agent's estimate and the simple benchmarks before earnings, then compare how far each lands from the reported figure. [How the forecasts are graded](docs/04-grading-and-results.md)

## Building it solo

I build and run this alone, on entry-level plans for three AI coding assistants and one small cloud server ([how that works](docs/06-multi-harness-workflow.md)):

- **One shared log, three assistants.** Claude, OpenAI's Codex and Gemini can't see each other's chats, so every work session opens and closes an entry in one log kept with the code. When one hits its usage cap mid-task, another picks up from the last entry, and they review each other's plans.
- **Slow work runs off my laptop.** The daily runs and long replays happen on the server, in isolated copies, so I can close my laptop and come back to saved results.

Three habits that stuck ([all five, with the stories behind them](docs/07-lessons.md)):

- **Check what the model actually received, not what search found.** Most retrieval failures were in ranking and packing passages, not in search.
- **Rerun the original beside every edit.** On 42 saved events, an unchanged rerun moved the score more than the prompt edit I was testing.
- **Keep coding assistants from patching the last miss.** Every prompt rule has to hold across industries.

---

<sub>Paper only; no real money traded. No production code, prompts, or credentials in this repo. Not financial advice. Contact: [GitHub](https://github.com/rohan322)</sub>
