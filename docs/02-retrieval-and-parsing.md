# Retrieval: getting the right facts in front of the model

[← Back to the overview](../README.md)

An AI agent can only reason about what it actually reads. Here that means company filings, press releases, competitors' results and news, all from free public sources. Finding those documents turned out to be the easy part. The hard part was getting the one paragraph that mattered, with the right number in it, in front of the model.

## How a lookup works

When the researcher asks a question, the system doesn't go straight to the web.

1. **Check what's already saved.** Every SEC filing, press release and article the system has fetched is kept in a local archive. The lookup searches it with plain keyword ranking (BM25, the standard method most search engines used before AI). No embeddings, no vector database: filings call the same things by the same names ("net sales", "gross margin"), so matching words works well.
2. **Ask a small model whether that's enough.** A cheap model reads only the passages found and labels the answer complete, partial or missing.
3. **Only then, one web search.** If something is missing, the system sends one short query to a web search service, aimed at exactly what was missing. The small model checks once more.
4. **Write down what's still missing.** If the answer still isn't there, the gap is recorded and handed to the researcher. A missing fact stays missing instead of becoming a confident guess.

## The real problem: search found it, ranking lost it

Early on, the agent kept getting back passages that were on topic but didn't contain the number it had asked for. The right document was usually in the results. The step that ranked the passages and decided which ones fit into the model's limited reading space wasn't picking the ones with the figures.

**The revenue figure the model never saw.** Search ranked the press release with a company's $93.9 billion annual revenue fourth. When I checked everything the models had received during that run (17 separate inputs), the figure wasn't in any of them. Four copies of an older press release, syndicated across news sites, had filled 8 of the 18 evidence slots first. Now duplicates are collapsed before anything else, passages are packed in order of relevance, and the reading space is larger.

**Fresh web pages lost to the archive.** For Alcoa, a web search fetched exactly what the researcher wanted: aluminum prices for the quarter. None of it reached the model. A short web page was being ranked against a 300-section press release whose table rows got extra weight, and it lost every time. Passages from a page fetched for the question now go to the model first.

**Long questions came back empty.** The researcher's questions were being sent to web search as whole paragraphs, sometimes 80 words long. In October, half of all searches ran over 30 words, and one in five of those returned nothing. A plain 8-word version of a failed search returned eight good results. Searches are now capped at 15 words, and in the next test run all 15 came back with results.

## Smaller traps

- **Sites that block automated downloads.** Many investor-relations sites refuse scripted requests, so filings come from SEC's EDGAR system and press releases from newswires.
- **Placeholder dates.** Earnings calendars list estimated dates as if they were confirmed. A run is scheduled only after the company or a newswire confirms the date.
- **News that disagrees with itself.** Two articles reported the same past stock move as −26% and −2.6%. Past moves now come from price data; articles are used for commentary only.
- **Numbers nobody can check.** A figure a model extracts is rejected unless code finds the exact quote, with that number in it, in the saved source.

Next: [How I picked the models →](03-models.md)

[← Overview](../README.md) · [Story](01-how-it-got-here.md) · [Models](03-models.md) · [Evals](04-grading-and-results.md) · [Probabilities](05-why-llms-hedge.md) · [Building it solo](06-multi-harness-workflow.md) · [Lessons](07-lessons.md)
