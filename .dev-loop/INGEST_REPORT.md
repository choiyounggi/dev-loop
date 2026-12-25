# Knowledge flush — 1 insight(s)

Headless autoflush run, 2026-12-03. This run claimed 5 queue rows. It ingested 1 row by merging it into an existing page. It released 4 rows back to `pending` and retired none of them:
- `b6792683bc2e06b5` (Shadow DOM in an a11y/contrast gate script): open PR #340 edits the page this row would change (see Open-PR check).
- `b5863e2d758c98fb`, `ea0395bace6acb63`, `3854abb03a001de5`: this run cannot list `~/.dev-loop/queue`. Bash `ls`/`grep` there are blocked outside the session's working directory, so the session files holding these rows were not found and the rows could not be read. A manual `/dev-loop:knowledge-flush` will pick them up. PR #345's run hit the same limit on the same three rows.

## Verified best-practice

**`f6ae7a2c541215b5`: a response-dump diff of two versions reports "0 differences" while both sides failed every request.**

The claim has two parts:
- (a) Before reading a diff count, count each side's status codes and its response count, and require the expected success status. Two sides that both answer 422 compare as "same", so a run that exercised nothing reads as a pass.
- (b) When the code picks random answer variants, pin both sides to the same seed. Otherwise false differences appear on unchanged behavior.

Sources checked (through WebSearch result summaries; WebFetch is not permitted in this run):
- https://github.com/denishdholaria/BrAPI-genX/pull/51: "Reject shared incorrect status codes in runtime differential checker". Two servers returning the same wrong status had counted as agreement. The fix fails when either side returns the wrong code before it compares normalized bodies, and adds regression tests for the both-sides-wrong and one-side-wrong cases. This supports (a).
- https://github.com/twitter-archive/diffy: Diffy sends each request to a candidate, a primary and a secondary that runs the same known-good code. Differences between primary and secondary are treated as non-deterministic noise (timestamps, random values) and filtered out of the candidate comparison. This supports (b) and gives the fallback when no seed can be pinned.

Field evidence (queue row): a replay of 196 turns through two engine versions reported 0 differences, but every turn on both sides returned 422 because of a non-ASCII session id. With the id fixed, 9 turns differed, and all 9 were randomly chosen greeting/farewell variants. With the seed pinned to 0 on both sides, the diff returned to 0.

Confidence: **verified**. The mechanism is supported by two independent sources, and the session reproduced both halves.

## Existing-layer check

Pages read: testing-quality-differential-run-agreement, testing-strategy-differential-testing

- `wiki_search` ran with the candidate's trigger sentence (k=8). Top hits were `security-api-exposure-exposing-an-origin-http-api`, `security-authz-resource-level-checks`, `backend-common-reliability-timeouts-and-retries`, `databases-transactions-optimistic-vs-pessimistic-locking` and `infrastructure-config-environment-config`. None of them covers comparison runs.
- I found the real overlap by routing through `wiki/testing/index.md`. `testing-quality-differential-run-agreement` already owns "the harness reported agreement and you are about to cite it". It had one adjacent edge row ("the forcing input makes both sides fail identically → confirm the same reason") but no step that counts each side's statuses before the diff, and nothing on random variants. `testing-strategy-differential-testing` covers normalizing incidental fields, not seeding or noise measurement.
- Merged into `differential-run-agreement`: a new step 0 (status table and response count before the diff; pin the seed), two edge rows (every request failed identically on both sides; no seed to pin → measure noise with a second baseline run, Diffy-style), one Instead-of row, two sources plus the field case, and `last_verified` set to 2026-12-03. Its `related:` already links `testing-strategy-differential-testing` both ways.
- Conflicts: none.
- The `wiki/testing/index.md` load-when line for the page was extended. A `log.md` entry was added.

## Open-PR check

Listed 30 open `knowledge/*` heads: #293, #298-#301, #304-#310, #315, #317-#319, #324, #328-#332, #334, #335, #340, #342-#346. This headless run cannot git-diff them. I compared each PR's title, its touched `wiki/` file list (`gh pr list --json files`) and, for #300 and #317, the relevant lines of their bodies.

| Candidate | Overlap | Verdict |
|-----------|---------|---------|
| `f6ae7a2c541215b5` | No open PR touches `differential-run-agreement.md` or `differential-testing.md`. #300 and #317 touch `tests-that-cannot-fail.md` / `checks-that-cannot-pass.md`, but their bodies show unrelated triggers (Gradle include filters, `grep -q` SIGPIPE) | **new**, ingested |
| `b6792683bc2e06b5` | #340 edits `wiki/frontend/design/rendered-ui-gate-for-agent-built-screens.md`, the `ui-gate.mjs` page this candidate would change | **released** as a pending duplicate. No fold into another branch in a headless run |
| `b5863e2d758c98fb`, `ea0395bace6acb63`, `3854abb03a001de5` | Not assessable: the rows could not be read | **released** |

## Routing decision

| Insight | Target | Action |
|---------|--------|--------|
| `f6ae7a2c541215b5` | testing/quality/differential-run-agreement | merge (new step 0, 2 edge rows, 1 Instead-of row, 2 sources) |

No new category is needed. The page already owns citing an agreement verdict from two implementations run on the same input.

## Local-layer candidates

none. The ingested candidate came from a chatbot-engine session, but its directive names no repository's own files or services; the 422 cause appears only as field evidence.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
