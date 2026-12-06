# From a paper trading desk to forecasting revenue

[← Back to the overview](../README.md)

This project changed direction twice in six months. Each time, the results told me I was asking a question the system couldn't answer well, or one I couldn't grade. This page walks through the three versions: a simulated trading desk, an agent that predicted how stocks would move after earnings, and the current plan to forecast revenue.

## July: a paper trading desk

In July I built a desk that could take a headline and turn it into a simulated trade. I split the work among specialists. The scout decided whether a story warranted a look. The analyst built a case from the evidence. An independent reviewer could veto it before the portfolio manager proposed how much to buy. The risk manager could reduce that amount.

```mermaid
flowchart TB
    subgraph ROW1[" "]
        direction LR
        S["Scout<br/>is this headline<br/>worth a look?"]
        E["Evidence<br/>dedupe, search,<br/>primary sources"]
        A["Analyst<br/>builds the<br/>trade thesis"]
        G["Quality gate<br/>independent<br/>veto"]
        S --> E --> A --> G
    end
    subgraph ROW2[" "]
        direction LR
        PM["Portfolio manager<br/>proposes<br/>a size"]
        RM["Risk manager<br/>can only<br/>cut it"]
        O["Paper order<br/>simulated<br/>trade"]
        PM --> RM --> O
    end
    ROW1 -- "approved" --> ROW2
    classDef step fill:#f6f8fa,stroke:#8c959f,color:#1f2328
    classDef gate fill:#fff1e5,stroke:#fb8f44,color:#3b2300
    class S,E,A,PM,RM,O step
    class G gate
    style ROW1 fill:none,stroke:none
    style ROW2 fill:none,stroke:none
```

I could see who approved each trade and why, but not what to fix when one lost money: the idea might have been sound and the timing poor. And no agent could stop to dig into a clue; each one just passed its answer down the line. I had built a sequence of decisions with no room for investigation.

## September: could the agent predict stock returns after earnings?

Earnings gave me a recurring question with a deadline. Before a company reported, I let one researcher choose what to investigate. It could read a peer's filing, find evidence of rising costs, and follow up on the company's margins. I saved its brief and the forecasts before the release so I could check both the next day.

```mermaid
flowchart TB
    SP["Seed packet<br/>last releases, prices,<br/>analyst consensus"]
    subgraph L["Research loop"]
        direction LR
        R(["Researcher<br/>chooses what to<br/>investigate next"])
        S["Search<br/>filings, peers, news"]
        R -- "question" --> S
        S -- "sources" --> R
    end
    subgraph OUT[" "]
        direction LR
        B["Cited brief<br/>frozen before<br/>the release"]
        F["Stock forecast<br/>will it beat<br/>its sector?"]
        N["Next day<br/>scored against<br/>the market"]
        B --> F --> N
    end
    SP --> L
    L -- "finish" --> OUT
    classDef step fill:#f6f8fa,stroke:#8c959f,color:#1f2328
    classDef agent fill:#ddf4ff,stroke:#54aeff,color:#0a3069
    class SP,S,B,F,N step
    class R agent
    style L fill:#fff8c5,stroke:#d4a72c,stroke-width:1px,color:#3b2300
    style OUT fill:none,stroke:none
```

Through October and November I ran that same loop, capped its research budget, and compared forecasters on identical briefs. **The stock calls fell short:** they did no better than always guessing the same way ([the scoreboard](04-grading-and-results.md)).

Looking back through the runs, I found several ways to miss:

- **The researcher could overlook a clue.** At Cisco it used the previous quarter's 35% product-order growth to support a strong forecast. It never asked whether customers had bought early. Growth slowed to 21%, and subsequent coverage singled that out.
- **The forecaster could misread a good report.** Even when I handed it the actual earnings release, it kept reading a good report as a rising stock, and did worse than before it saw the release.
- **The next trading day included information the researcher never had.** At Hewlett Packard Enterprise, management discussed pressure on AI margins on the earnings call. Someone reading the earlier press release had yet to hear that explanation.

## December: can the same research improve a revenue forecast?

The research itself held up: looking back after each release, the briefs had usually already flagged the issues that drove the results. I still wanted to know whether it could use that evidence to put a better number on the quarter.

I'm keeping the researcher and starting with reported revenue. If a peer's results give it a reason to move its estimate above analyst consensus, I'll save both estimates before the release. Once the company reports, I can see whether that adjustment brought the forecast closer, and whether it helped more than simply allowing for the company's usual surprise. [How I'll grade the forecasts](04-grading-and-results.md)

Next: [Retrieval: getting the right facts in front of the model →](02-retrieval-and-parsing.md)

[← Overview](../README.md) · [Retrieval](02-retrieval-and-parsing.md) · [Models](03-models.md) · [Evals](04-grading-and-results.md) · [Probabilities](05-why-llms-hedge.md) · [Building it solo](06-multi-harness-workflow.md) · [Lessons](07-lessons.md)
