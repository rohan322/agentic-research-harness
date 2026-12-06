# From a paper trading desk to forecasting revenue

[← Back to the overview](../README.md)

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

I could see who approved a trade and why. The harder question was what to change when it lost money. The thesis might have been sound and the entry or exit poorly timed. And if the analyst found a clue worth following, the workflow sent its answer on to the reviewer. I had designed a sequence of decisions with little room for investigation.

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

Through October and November I ran that same loop, capped its research budget, and compared forecasters on identical briefs. **The stock calls fell short.** Across 118 scored events, the published call correctly predicted whether the stock would beat its sector 56 times. Always predicting it would beat its sector got 67 right. Always predicting it would lag got 51.

Looking back through the runs, I found several ways to miss:

- **The researcher could overlook a clue.** At Cisco it used the previous quarter's 35% product-order growth to support a strong forecast. It never asked whether customers had bought early. Growth slowed to 21%, and subsequent coverage singled that out.
- **The forecaster could misread a good report.** On 21 past events I gave GLM the actual earnings releases and asked whether each stock would rise or fall. It called 17 rises when only nine stocks rose. It got seven directions right, down from 11 before it saw the releases.
- **The next trading day included information the researcher never had.** At Hewlett Packard Enterprise, management discussed pressure on AI margins on the earnings call. Someone reading the earlier press release had yet to hear that explanation.

## December: can the same research improve a revenue forecast?

The briefs had already covered 211 of the 218 business drivers a judge identified after 45 releases. That told me the agent usually found the issues worth investigating. I still wanted to know whether it could use that evidence to put a better number on the quarter.

I'm keeping the researcher and starting with reported revenue. If a peer's results give it a reason to move its estimate above analyst consensus, I'll save both estimates before the release. Once the company reports, I can see whether that adjustment brought the forecast closer, and whether it helped more than simply allowing for the company's usual surprise. [How I'll grade the forecasts](grading-and-results.md)

Next: [Retrieval and parsing →](retrieval-and-parsing.md)

[← Overview](../README.md) · [Models](models.md) · [Evals](grading-and-results.md) · [The conviction test](why-llms-hedge.md) · [3-harness workflow](multi-harness-workflow.md) · [Lessons](lessons.md)
