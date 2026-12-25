# Knowledge flush — 1 insight(s)

Headless auto-flush. 4 queue rows claimed: 1 ingested as a new page, 3 released (plausible overlap with open knowledge PRs), 0 dropped.

## Verified best-practice

**`d820cfc9e923b116` — Keynote PPTX → PDF via osascript — confidence: field-tested.**
Claim: open the deck with `open -a Keynote file.pptx`, wait until `count of documents` is 1, then `export front document to POSIX file … as PDF`, because `set d to open …` + `export d` failed with -609/-1728.
- https://github.com/rohitvyas524/Switchel/issues/1 — same `set theDoc to open (POSIX file …pptx)` + `export theDoc … as PDF` failing with "Connection is invalid. (-609)" / "-1700", Keynote 14.5 on macOS 27.0; cause given as the sandboxed Keynote being unable to read TCC-protected folders (Downloads/Desktop/Documents) from a path another app hands it; the fix stages the file outside Downloads. Search-result summary 2026-12-01 (`gh issue view` needed approval in this run).
- https://github.com/Lynsay/MacOS-Automator-Presentation-Converter/blob/main/PowerPoint-or-Keynote-to-PDF.applescript — read with `gh api …/contents/…` on 2026-12-01: lines 17–21 use `set theDoc to open theFile` / `export theDoc to file thePDFPath as PDF` / `close theDoc`. So the returned-reference form works in other environments.
- https://iworkautomation.com/keynote/document-export.html — `export front document … as PDF` inside `with timeout of 1200 seconds`. Search-result summary only (WebFetch was not permitted in this run).
- https://developer.apple.com/library/archive/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_error_codes.html — `-609` "Connection is invalid". Search-result summary.
- Field evidence (queue row): the returned-reference form failed twice in one session; `open -a` + wait + `front document` produced the full 17-page PDF.

Correction: the candidate's mechanism ("the reference returned by `open` becomes invalid after PPTX conversion") is **not** confirmed by any source, and the public sources point to a different cause (sandbox/TCC access on the `open` event). The page therefore records the `open -a` sequence as an observed fallback, keeps the returned-reference form as the default when it works, adds staging outside protected folders (sourced), and states plainly that the mechanism was not isolated. Confidence stays `field-tested`, not `verified`.

## Existing-layer check

Pages read: platforms-processes-non-interactive-cli-invocation, debugging-methodology-silent-registration-failure-in-a-finder-launched-app

- `grep -rli -E "keynote|osascript|applescript" wiki` → one hit only (`debugging/methodology/silent-registration-failure-in-a-finder-launched-app.md`, which uses `osascript` to send synthetic key events — adjacent, not the same trigger). No page covers scripted document export or Keynote.
- `grep -rli -E "pptx|powerpoint|libreoffice|soffice" wiki` → `frontend/design/design-canvas-workflow.md` only (unrelated).
- `wiki_search` "automate a macOS GUI app with osascript to convert or export a document" (k=5): platforms-filesystems-trailing-separator-under-realpath, platforms-filesystems-paths-case-and-line-endings, platforms-toolchains-tsx-top-level-await-without-type-module, testing-quality-ci-workflow-step-behavior-tests, platforms-tools-bsd-vs-gnu-cli — none matches the trigger.
- Read the `platforms/index.md` "load when" lines for every category; nothing overlaps.
- Result: **new page**; no conflicts. `related:` links added both ways with platforms-processes-non-interactive-cli-invocation and debugging-methodology-silent-registration-failure-in-a-finder-launched-app.

## Open-PR check

`gh pr list --repo choiyounggi/dev-loop --state open --json number,headRefName --search "head:knowledge/"` → 27 open heads (#293, #298–#301, #304–#310, #315, #317–#319, #324, #328–#332, #334, #335, #340, #342, #343). This headless run cannot git-diff branches, so it used `gh pr list … --json title,files` and `gh pr diff <n> | grep` for overlap:

| Row | Topic | Overlapping open PR | Verdict |
|-----|-------|---------------------|---------|
| `d820cfc9e923b116` | Keynote PPTX→PDF via osascript | None. `gh pr diff 343` (only other new macOS content, Vision OCR) has no `keynote/applescript/osascript/pptx` hit; no open PR touches `platforms/processes/` with this trigger | **new** — ingested |
| `b5863e2d758c98fb` | Claude Code under `ANTHROPIC_BASE_URL`/`ANTHROPIC_AUTH_TOKEN` gateway still sends bootstrap calls with a leftover claude.ai OAuth login | #328 edits `platforms/processes/spawning-an-agent-cli-from-a-server.md` with Claude Code + LLM-gateway rows (`ANTHROPIC_BASE_URL` + `ANTHROPIC_AUTH_TOKEN`, llm-gateway-connect source), same `claude-code-rea` field context | **released** (pending duplicate / possible fold target; headless run never folds) |
| `ea0395bace6acb63` | Re-measure suite runtime before setting a gate's fixed timeout (~2x) | #330 "size a gate's per-CHECK timeout when one CHECK runs the suite N times" (`infrastructure/agent-orchestration/gate-evidence-exit-code-class.md`) | **released** |
| `3854abb03a001de5` | Benchmark idle-after latency (0.2 s / 1 s gaps) for interactive inference on Apple Silicon | #335 "measure CPU vs MPS (fp32/fp16) p95 before choosing an Apple Silicon inference device" (`backend/common/ml/inference-device-choice-on-apple-silicon.md`) | **released** |

## Routing decision

- `d820cfc9e923b116` → `platforms/processes/exporting-a-document-through-a-scripted-mac-app.md` (new page, id `platforms-processes-exporting-a-document-through-a-scripted-mac-app`). `processes` already holds the pages on driving other programs from scripts (non-interactive CLI invocation, TUI in tmux, REPL payloads), so no new category. A `platforms/macos/` category is being introduced by open PR #343; this page stays out of it so the two PRs do not both create that category. The owner can move it there after #343 merges.
- Plumbing: one row added to `wiki/platforms/index.md` (processes table); `log.md` ingest entry for 2026-12-01.

## Local-layer candidates

none
