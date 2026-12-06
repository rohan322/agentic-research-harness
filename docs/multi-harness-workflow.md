# Three coding harnesses and getting execution off my laptop

[← Back to the overview](../README.md)

A rehearsal once tagged a real earnings event as a test. When the scheduled production run reached it, it skipped the company. The rehearsal had written to the live data store. Now production owns that store, and every rehearsal gets its own scratch copy.

I run the daily job on a small Linux VM and do interactive development locally. Keeping those environments separate lets me launch a long replay, close my laptop, and come back to the results. The other part of operating solo is letting the next coding agent pick up where the last one stopped.

## 1. Zero-lock-in handoffs across Claude, Codex, and Gemini

On cheap plans, rate limits hit mid-feature. Because **Claude**, **OpenAI (Codex)**, and **Gemini** can't see each other's chats, shared memory lives in the repo in a single append-only markdown ledger:

- **Header + tail reads (like a write-ahead log).** The private ledger passed 11,000 lines - loading it whole would wreck context windows. Instead, `AGENTS.md` / `CLAUDE.md` instructs whichever harness opens the repo to read only the ~60-line rules header and the tail since the last deploy, using `grep` on older entries only when checking historical provenance (monthly sharding is trivial if `grep` ever gets noisy; we haven't needed it yet).
- **Strict open/close protocol.** Open an entry before editing (harness, goal, files in scope); close it before handing back (files changed, checks run, what *wasn't* checked, and **one next resume point**). When Claude caps out, Codex or Gemini picks up at that exact line.
- **Cross-harness review.** One model writes a dated plan, a second critiques it cold against the codebase, and a third implements or audits it - nobody grades their own homework.

## 2. Write locally, execute off-laptop

Interactive coding stays local; anything slow or scheduled gets pushed to the remote Linux VM:

- **Unattended daily runs** - `systemd` timers check confirmed calendar dates, run the research loop, freeze briefs before the cutoff, and run next-day scoring + judging with zero laptop involvement.
- **Detached replays** - 21-event ceiling tests and 42-event repeat controls run on the VM inside isolated `git archive` snapshots with scratch state, so I can kick off a batch, shut my laptop, and return to saved receipts.
- **Turn-level checkpoints** - each research answer saves before the next action validates, resuming cleanly after blips without double-paying.

## Three more rules learned the hard way

| What went wrong | The rule now |
| --- | --- |
| *"GLM stalls mid-run"* turned out to be my laptop sleeping mid-SSH. | Slow jobs run detached on the VM in isolated `git archive` copies. |
| Updating a config alias did nothing because call sites pinned prompt versions. | Prompt edits require a new immutable version file + call-site bump, verified from run receipts. |
| The ledger claimed a newer commit was live than what the VM actually ran. | Deploys write an explicit commit marker on the VM and verify normalized file hashes. |

Next: [Lessons in detail →](lessons.md)

[← Overview](../README.md) · [Story](how-it-got-here.md) · [Retrieval](retrieval-and-parsing.md) · [Models](models.md) · [Evals](grading-and-results.md) · [The conviction test](why-llms-hedge.md)
