# Retrieval and parsing: getting clean facts out of filings and the web

[← Back to the overview](../README.md)

Search ranked the release containing a company's **$93.9 billion** revenue figure fourth. I checked all **17 inputs** the models received during that run. The figure never appeared.

The break was in passage selection. Four syndicated copies of an older release took **8 of the 18 passages** delivered within a 20 KiB limit. I moved deduplication ahead of the budget allocation. Now when a brief misses a disclosed fact, I inspect the passages that actually reached the researcher.

## 1. Hostile, placeholder, or conflicting sources

- **Bot-blocked IR pages** → corporate investor-relations sites routinely blocked fetches, so primary downloads route through **SEC EDGAR** and wire releases.
- **Placeholder calendar dates** → third-party feeds treat estimated dates as real; code requires issuer or newswire confirmation before scheduling a run.
- **Conflicting news recaps** → two articles reported the same prior earnings move as **−26%** and **−2.6%**. Articles are used for commentary only; historical moves are computed from price bars.
- **Entity and period bleed** → common bank names pulled Wells Fargo or State Street text into other banks' packets, and models mixed up prior- vs. next-quarter estimates. Searches now anchor on legal names, and code validates periods.

## 2. Standard chunking mangles financial tables

- **Headers split from rows** → fixed-size chunks returned table headers without value rows (or `:` lead-ins without bullet lists). **Neighbor expansion** keeps headers attached to their rows and lists.
- **Segments mistaken for totals** → press releases mix consolidated revenue with product lines. Up front, GPT-6 Luna parses prior releases into a table and tags each line as **company total** vs. **segment**, stopping apples-to-oranges reads.
- **Unverified numbers** → whenever DeepSeek V4 extracts a figure, deterministic code rejects it unless the exact quote and number exist in the archived source.

## 3. How the researcher handles gaps

Inside the loop, lookups check the local filing archive first, hit SEC/web second, and pass through a narrow coverage check (Luna) that labels the result **complete**, **partial**, or **unavailable**. It allows at most one targeted follow-up before logging the gap explicitly so missing evidence stays missing instead of turning into a confident guess.

Next: [How I picked the models →](models.md) · [Evals and results →](grading-and-results.md)
