# Building it solo: three coding assistants and a server

[← Back to the overview](../README.md)

I build and run this project alone, on entry-level plans for three AI coding assistants (Claude, OpenAI's Codex and Gemini) and one small cloud server. This page covers the two habits that make that work: a shared written log, so any assistant can pick up exactly where another stopped, and moving slow or scheduled jobs off my laptop onto the server.

## One shared log, three assistants

On cheap plans, usage caps hit in the middle of a task. The three assistants can't see each other's chats, so their shared memory is one append-only log kept in the code repository.

- **Open and close every session.** Before touching anything, an assistant writes what it's about to do and which files are in scope. Before handing back, it records what changed, what it checked, what it didn't check, and one clear next step. When one assistant runs out of quota, another starts from that line.
- **Read the top and the tail, not the whole thing.** The log is past 11,000 lines, far too much to load every time. Each assistant reads the short rules section at the top and the recent entries, and searches older history only when it needs to check where a fact came from. It works like a database's write-ahead log.
- **Review each other's plans.** One assistant writes a plan, a second critiques it against the code, and a third builds or audits it. Nobody grades its own homework.

## Slow work runs off my laptop

Writing code happens on my laptop. Anything slow or scheduled runs on the server:

- **The daily runs.** Scheduled jobs check the earnings calendar, run the research, freeze the briefs before the deadline, and score and judge them the next day, with no laptop involved.
- **Long replays.** Tests across 21 or 42 saved events run on the server in isolated copies of the code with their own scratch data, so I can start a batch, close my laptop, and come back to the results.
- **Save as you go.** Each research step is saved before the next one starts, so a crash resumes where it stopped without paying twice.

Next: [Lessons →](07-lessons.md)

[← Overview](../README.md) · [Story](01-how-it-got-here.md) · [Retrieval](02-retrieval-and-parsing.md) · [Models](03-models.md) · [Evals](04-grading-and-results.md) · [Probabilities](05-why-llms-hedge.md) · [Lessons](07-lessons.md)
