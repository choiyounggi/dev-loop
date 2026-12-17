# Knowledge flush — 3 insight(s)

This headless run claimed 9 queue rows and processed 3 of them: 1 new page and 2 merges into existing pages. It released the other 6 back to `pending` without reading them, because their session files could not be located: this run cannot list `~/.dev-loop/queue`, and their session ids were not in the prompt history. Released: b5863e2d758c98fb, ea0395bace6acb63, b6792683bc2e06b5, f97f1f140f24f3ce, 30bb5a92a21ddfb9, 3854abb03a001de5.

## Verified best-practice

**67cb3720a808a485 — BullMQ silently ignores `add` for a fixed `jobId` whose old job is still stored, including completed and failed jobs.**
- Claim: when a cache key is the `jobId` and a failed job must be re-requestable, check `getJob(id)` first and `remove()` a `completed`/`failed` job before `add`. Leave `waiting`/`active`/`delayed` jobs alone. Do not use `removeOnFail: true`, because it deletes the failure state.
- Sources: https://docs.bullmq.io/guide/jobs/job-ids (an `add` with an existing id is ignored; removed jobs do not count as duplicates), https://docs.bullmq.io/guide/jobs/retrying-job (`job.retry()` works on completed or failed jobs).
- How verified: the official docs state both rules. The originating session also passed a real-Redis integration test (failed-state lookup and a re-request after failure).
- Confidence: verified.

**09ba3506a4ee432b — with `disablePortal`, MUI's ModalManager hides the in-place modal's own ancestor.**
- Claim: ModalManager sets `aria-hidden="true"` on every child of `container` (default `document.body`) except the modal mount. A modal rendered in place is not a body child, so its ancestor gets hidden. Pass the dialog's parent as `container`, or keep the portal.
- Sources: https://mui.com/material-ui/api/modal/ (`container` defaults to the document body), https://github.com/mui/material-ui/pull/49026 (upstream PR that describes and targets this exact behaviour), https://github.com/pgadmin-org/pgadmin4/pull/10587 (downstream fix using the dialog's parent as `container`).
- How verified: two independent projects plus the upstream PR describe the same mechanism and the same fix. The originating session reproduced it on @mui/material 7.3.11 with jsdom. Whether PR #49026 is merged, and in which release, was not confirmed; the page tells readers to check their installed version.
- Confidence: verified.

**5fd44504a6e5eda0 — a brace-less Vitest `beforeEach` arrow that returns a mock gets called as cleanup.**
- Claim: `beforeEach(() => mock.mockClear())` returns the mock. Vitest treats a returned function as teardown and calls it with no arguments after the test. Wrap the body in braces.
- Sources: https://vitest.dev/api/hooks.html (a function returned from `beforeEach`/`beforeAll` acts as `afterEach`/`afterAll`), https://vitest.dev/guide/lifecycle (run order of cleanup functions), https://github.com/vitest-dev/vitest/releases/v0.10.0 (when the feature was added), https://vitest.dev/api/mock (mock methods return the mock).
- How verified: the docs state the return-as-cleanup contract. The originating session saw 6 failures with a stack through `callCleanupHooks` on Vitest 5.1.2, and braces fixed all 6.
- Confidence: verified.
- Two unconfirmed details were removed before writing: whether `mockRestore()` returns the mock, and how `afterEach` treats a returned value.

## Existing-layer check

Pages read: backend-common-jobs-idempotent-handlers, frontend-accessibility-interactive-elements, testing-mocking-wrapper-label-pinned-by-a-boundary-fault

- `wiki_search` hits considered:
  - BullMQ: `infrastructure-agent-orchestration-dispatching-after-a-completion-report`, `backend-common-jobs-scheduled-job-overlap`, `backend-common-storage-multi-object-write-ordering`, `platforms-processes-background-services`, `backend-common-errors-async-failure-handling`.
  - MUI: `testing-e2e-e2e-stability` (×2), `frontend-accessibility-interactive-elements` (×3).
  - Vitest: `testing-mocking-wrapper-label-pinned-by-a-boundary-fault` (×3), `testing-mocking-proving-a-value-never-reaches-the-console`, `testing-data-test-data-and-isolation`; a second search for setup/teardown hooks returned `testing-async-teardown-after-aborted-tasks` and `testing-async-async-testing`, which cover a different situation.
- Index rows read: `wiki/backend/index.md` (jobs), `wiki/frontend/index.md` (accessibility), `wiki/testing/index.md` (all categories).
- Merged: BullMQ into `idempotent-handlers` (one edge row and one Instead-of row; it owns job dedupe and redelivery). MUI into `interactive-elements` (one edge row and one Instead-of row, next to its existing modal-overlay `inert` row).
- Created: `testing-mocking-vitest-hook-returning-a-mock`. No existing page covers what a test-hook return value does. `wrapper-label-pinned-by-a-boundary-fault` step 3 prescribes `mockReset()` in `beforeEach`, which is exactly where this bug bites. That step now says to use a braced body, and the page links both ways.
- Conflicts: none.
- Index load-when lines updated for all three pages. Three `log.md` ingest lines appended.

## Open-PR check

30 open `knowledge/*` PRs were listed (#293–#351). This headless run cannot diff branches, so it compared each PR's title and full changed-file list (`gh pr list --json number,title,files`):

- 67cb3720a808a485 (BullMQ): no PR touches `backend/common/jobs/`, and no title mentions a job queue or BullMQ. #301 edits `backend/common/api-design/idempotency.md`, but for UTF-8 key bounds, which is a different trigger. Verdict: **new**.
- 09ba3506a4ee432b (MUI modal): no PR touches `frontend/accessibility/`. #340 and #346 edit other frontend design pages (rendered-UI gate, responsive layout). Verdict: **new**.
- 5fd44504a6e5eda0 (Vitest hook): no PR touches `testing/mocking/`, and no title mentions Vitest hooks or mocks. Verdict: **new**.
- The 6 released rows were never read, so they got no verdict. They stay `pending` for a run that can locate them.

## Routing decision

| Insight | Target | Action |
|---------|--------|--------|
| 67cb3720a808a485 | backend/common/jobs/idempotent-handlers | merge (edge + Instead-of rows, 2 sources) |
| 09ba3506a4ee432b | frontend/accessibility/interactive-elements | merge (edge + Instead-of rows, 3 sources) |
| 5fd44504a6e5eda0 | testing/mocking/vitest-hook-returning-a-mock | new page in an existing category |

No new category. All three are general to their library or runner. They name no project's own files: the candidates' file paths appear only as dated field evidence.

## Local-layer candidates

none

🤖 Generated with [Claude Code](https://claude.com/claude-code)
