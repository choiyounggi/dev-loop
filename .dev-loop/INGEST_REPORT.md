# Knowledge flush — 1 insight

Claimed 7 queue rows. 1 ingested (merged into an existing page). 6 released unprocessed: 5 still overlap open `knowledge/*` PRs, and 1 could not be read in this headless run.

## Verified best-practice

**`ce2fdebbbf000b8e`: to prove a click on an `aria-disabled` control does nothing, use `click({ force: true })` and assert the state is unchanged** → `verified`.
- Claim: Playwright's Enabled actionability check counts an element as disabled when its role supports `aria-disabled` and it or an ancestor has `[aria-disabled=true]`. A plain `click()` therefore waits until the test times out. `force: true` bypasses the actionability checks, and because `aria-disabled` does not stop the browser from delivering the click, the assertion really tests the app's own guard.
- Sources:
  - https://playwright.dev/docs/actionability ("Enabled": disabled when it "is a descendant of an element with `[aria-disabled=true]` attribute"; `click` waits for Enabled)
  - https://playwright.dev/docs/api/class-locator (`force`: "Whether to bypass the actionability checks. Defaults to `false`.")
  - https://github.com/microsoft/playwright/pull/35430 (aria-disabled applies only to roles that support it, set on the element or an ancestor; follow-up to issue #35423)
  - https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-disabled (aria-disabled does not block interaction, unlike HTML `disabled`)
- How verified: WebSearch over the official Playwright docs and the PR. The field evidence from the originating session supports it: a plain click on an `aria-disabled` Tablet tab timed out at 30 s with the snapshot showing `[disabled]`, and with `force: true` the test passed in 1.5 s.
- Caveat for the reviewer: the docs do not list which checks `force` skips beyond "the actionability checks"; the field case shows it skips Enabled.
- Confidence: verified.

## Existing-layer check

Pages read: testing-e2e-e2e-stability

- `wiki_search` on the trigger returned `frontend-accessibility-interactive-elements` (when to use `aria-disabled`, not how to test it), `frontend-forms-layout-shift-on-blur-before-a-click` (a click that passes actionability and still misses — a different failure), and `testing-e2e-e2e-stability` (Playwright actionability already cited). A second query ("disabled button click has no effect") found nothing closer.
- `wiki/testing/index.md` was read for the e2e and flaky sections. No page covers clicking a disabled control on purpose.
- Merged, not created: one row in the "Instead of" table of `testing/e2e/e2e-stability.md`, one clause in its "When this applies", four sources, `last_verified` → 2026-12-10, and a `related:` link to `frontend-accessibility-interactive-elements`. The index row's load-when gained the matching trigger.
- Conflicts: none. The row adds to the page's "wait on conditions" guidance without changing it.

## Open-PR check

`gh pr list --repo choiyounggi/dev-loop --state open --search "head:knowledge/"` returned 30 open heads (#293–#350). This run has no git access, so overlap was judged from PR titles and each PR's changed-file list (`gh pr list --json files`).

| Candidate | Overlapping open PR | Verdict |
|-----------|--------------------|---------|
| `ce2fdebbbf000b8e` Playwright click on `aria-disabled` | none by trigger. #346 (getByLabel exact match) also edits `e2e-stability.md` and `testing/index.md`, so a text-level merge conflict is possible, but the insight is different | new — ingested |
| `b5863e2d758c98fb` gateway + leftover OAuth login | #328, #298 (named as overlaps by the PR #350 run) | drop-pending — claim **released** |
| `ea0395bace6acb63` re-measure gate timeout | #330 | drop-pending — claim **released** |
| `b6792683bc2e06b5` Shadow DOM in a UI gate | #340, #345, #346 | drop-pending — claim **released** |
| `30bb5a92a21ddfb9` UI-gate baseline via a sibling page | #340 | drop-pending — claim **released** |
| `3854abb03a001de5` idle-gap latency on Apple Silicon | #335 | drop-pending — claim **released** |
| `f97f1f140f24f3ce` unknown | not judged: this run could not find its queue file (it cannot list `~/.dev-loop/queue`, and the session ids tried from `history.jsonl` did not match) | not handled — claim **released** |

The topics of the five overlapping rows come from the PR #350 report, which claimed and released the same hashes. All five overlapping PRs are still open.

## Routing decision

- `ce2fdebbbf000b8e` → `testing/e2e/e2e-stability.md` (merge, "Instead of" table). It is a browser-E2E test-writing choice, and this page already owns Playwright actionability and auto-waiting. No new category or page was needed.
- `wiki/testing/index.md` e2e-stability row and one `log.md` ingest line were updated.

## Local-layer candidates

none — the ingested candidate is general Playwright behaviour.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
