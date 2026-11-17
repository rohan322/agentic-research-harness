# How it got here: from a trading desk to a research harness

[← Back to the overview](../README.md)

The system went through three designs in about three months. Each one changed because the last one taught me something specific, not because a newer pattern looked better.

```mermaid
flowchart LR
    A["July–August<br/>Multi-agent trading desk<br/>news → roles → decision"] --> B["September<br/>Model-led research loop<br/>one question, two forecasts"]
    B --> C["October<br/>Bounded investigation<br/>one paper, a panel, one call"]
    C --> D["Now<br/>Research harness<br/>judge, sector grade, $100 stake"]
```

## July–August: a multi-agent trading desk

I started where a lot of agent projects start: a pipeline of specialist roles, each one a prompted model with its own schema.

```mermaid
flowchart LR
    N["News APIs<br/>+ market data"] --> S["Scout<br/>is this material?"]
    S --> D["Dedupe"]
    D --> E["Evidence enrichment<br/>web search, primary sources"]
    E --> A["Analyst<br/>builds the thesis"]
    A --> G["Quality gate<br/>independent veto"]
    G --> PM["Portfolio manager<br/>proposes"]
    PM --> R["Risk manager<br/>can only reduce"]
    R --> O["Paper order placer"]
```

**What worked**

- **Roles with real teeth.** The quality gate saw a deliberately neutral dossier and could prefer cash. The risk manager could cut exposure but never add to it. "No action" was a real outcome with a recorded reason.
- **An audit trail from day one.** Every stage saved structured output, so I could always answer "why did it do that?"
- **Cheap models in narrow jobs.** Qwen3 30B as the scout, DeepSeek for screening, and bigger models only where the reasoning mattered, all against a target of under $2 a day.

**What it showed**

- **There was no clean question to score.** Every headline was a candidate. I could see what the desk decided, but "was that a good decision?" depended on holding periods, stops and everything else in the portfolio. I couldn't separate model quality from strategy noise.
- **Every role was another failure point.** Six-plus model calls per idea meant six-plus schemas, provider routes, retries and timeouts. Most of the effort went into the plumbing between roles, not into whether the reasoning was any good.
- **The value wasn't coming from the agents.** I ended up retiring one strategy outright and turning "a compelling story" into explicit playbooks by hand.

> **Looking back: this desk predates Jev.** The gate, portfolio manager and risk manager were three models arguing their way to one decision. In late September I brought in Jev, a model built for typed decisions: a fixed set of answers, with a confidence distribution behind each choice. In early October Jev became that decision gateway on its own. It read the research paper and made the direction and size call by itself. Three roles had collapsed into one decision step. Jev later lost its place on the panel when input-removal tests showed it was mostly reading the stock's recent price slide.

## September: one question, answered overnight

I rebuilt around one recurring question with a deadline and a next-day answer: **how will this stock react to its earnings report?** The design principle was model-led, code-governed. The model decides what to look for; code owns retrieval, citations, budgets, deadlines and saved state.

```mermaid
flowchart TD
    seed["Small seed packet<br/>latest release, prices, calendar"] --> M(["Researcher model"])
    M -- "asks one question" --> RET["Search the archive, web and filings<br/>return a few citable passages"]
    RET --> M
    M -- "answer saved before<br/>the next step is checked" --> CK[("Saved checkpoint")]
    M -- "finish, with a reason" --> FR["Freeze the evidence<br/>at the cutoff"]
    FR --> F1["Forecast A<br/>blind to peers"]
    FR --> F2["Forecast B<br/>informed by peers"]
```

Every event produced two forecasts from the same research: one blind to peer companies and one that could use what peers had already reported. The gap between them was meant to measure whether peer evidence helps.

**What worked:** the loop ran unattended every trading day. Answers were saved before the next step was checked, so a bad step never lost finished work. Deadlines lived inside the loop, crashed runs resumed without re-paying, and missing evidence stayed marked as missing instead of turning into a confident sentence.

**Where it stumbled**

- **The research found the answer and never asked the question.** In one early miss the company beat on a one-off tariff refund. A peer's matching refund was already in the saved evidence; the loop never asked whether it carried over.
- **The headline number never arrived.** An audit found the quarter's revenue figure in 0 of 17 model inputs, even though search had found it. Four copies of one press release had taken 8 of 18 delivered passages.
- **Some "model failures" were ours.** Non-Gemini models kept answering research questions with the single letter "Q". A schema pattern meant "contains a non-blank character" was being read by their decoders as "exactly one character". Gemini never hit it, which is why it took a while to see.
- **A formatter quietly broke the citations.** A model used to reshape answers into our format shortened evidence IDs and renumbered references. Every validator passed and the citations pointed at the wrong evidence. Since then, code copies references and models never do.
- **Every miss produced a patch.** Each fix was reasonable on its own. Together they made the system slower, pricier and harder to reason about, and one research step grew to 157K tokens, more than half of it bookkeeping.

**Results:** after the first five scored events, both forecasts called the direction right 2 times out of 5. Their Brier scores (lower is better) were 0.40 for the peer-informed forecast and 0.42 for the peer-blind one, against 0.25 for simply saying 50/50 every time. On five events, the peer evidence made no difference you could see.

## October: cut it back and measure

I cut it back hard. The paired forecasts, scenario distributions and peer-update arithmetic all went. What stayed was a small investigation, one factual research paper, and one call, judged only on whether the call was right.

```mermaid
flowchart LR
    I["Bounded investigation<br/>up to 6 questions, targeted reads,<br/>peers tied to named drivers"] --> P["Frozen research paper<br/>facts and inferences kept apart"]
    P --> GLM["GLM<br/>published call"]
    P --> J["Jev"]
    P --> GE["Gemini"]
    P --> L["Ling Fin"]
    GLM & J & GE & L --> SC["Daily scorecard<br/>vs always-UP / always-DOWN"]
```

- **A panel instead of a pipeline.** Several models forecast from the same frozen paper. One call is published; the others are recorded and scored, and none can block publication. Every production run is also a model comparison.
- **Dumb baselines on the same scoreboard.** Always UP and always DOWN. A model that can't beat them has no edge, whatever its reasoning says.
- **General rules only.** After a miss it's tempting to add a rule about that company. I set a standing rule: prompts are general-purpose, at most industry-level, never written for one event.
- **No tallying past reactions.** One model justified UP with "three of four past reactions were positive". Past moves now appear only beside their own release, as context, and never vote on direction.

**Results:** on the panel's first official day, every member returned a valid call on every event. Since then the roster has changed on evidence: Ling and Jev left, Claude Haiku 5.5 joined, and the published call moved from GLM to Gemini and back.

## Now: a research harness

The harness is everything around that loop. Luna reads each press release into a fact table before research starts. Research freezes into a cited paper, so every forecasting model reads the identical packet. Every member is scored daily against simple baselines and the stock's sector ETF, and puts $100 behind its view. After the release a judge reads what actually happened and grades the reasoning, not just the call. Swapping a model, a prompt or a setting is now an experiment that gets its answer the next day.

That judge is what changed my focus: the research finds the drivers, and the hard part is turning them into a call.

## What I'd tell someone starting this

1. **Pick a question with an answer before you pick an architecture.** The multi-agent desk was well built and almost impossible to evaluate.
2. **Let the model steer and let code govern.** The model chooses what to read next. Code owns deadlines, budgets, citations and state.
3. **Make the experiment part of the system.** The peer pair, the panel and the judge mean every production run is also a data point.
4. **Count your patches.** If the fixes keep coming and the score hasn't moved, stop adding and start cutting.

**Next: [How I picked the models →](models.md)**

[← Back to the overview](../README.md)
