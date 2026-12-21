# Knowledge flush — 1 insight(s)

7 queued rows claimed: 1 ingested as a new page, 2 released as pending duplicates of open PRs, 4 released unread. Nothing dropped.

- The 4 unread rows (`b5863e2d758c98fb`, `ea0395bace6acb63`, `f97f1f140f24f3ce`, `3854abb03a001de5`) are in queue files this headless run could not find, because it cannot list `~/.dev-loop/queue`. They went back to `pending` untouched for the next run, which can list that directory.

## Verified best-practice

**460fe9cf6399809e: to re-type a source-stream error in a `stream/promises` pipeline, mark the source with `once('error')` and translate in a `catch` around `await pipeline`, not inside the generator.**
- Claim: when the source stream fails, `pipeline` rejects with the source's original error and destroys every stage. An error the async generator rethrows from its own `for await` catch is discarded.
- Sources:
  - https://nodejs.org/api/stream.html: `pipeline` forwards errors, calls `destroy(err)` on every stream that has not ended, and accepts async generators as stages.
  - https://coverage.nodejs.org/coverage-6638f09fe1c66f51/lib/internal/streams/pipeline.js.html: `finishImpl` contains `if (err && (!error || error.code === 'ERR_STREAM_PREMATURE_CLOSE')) error = err;`, so the first error wins.
  - https://github.com/nodejs/node/commit/0a00552122: added the premature-close override.
  - https://github.com/nodejs/node/pull/62113: extends that override to `AbortError`.
- How verified: the Node source matches the session's reproduction. The generator-level catch failed with `expected Error: invalid block type to be an instance of ZipRejected`, and the outer catch with a mark passed (`apps/server/src/sources/extract.ts` in the origin project). The page states the general Node behaviour and keeps the project path out.
- Confidence: verified.

## Existing-layer check

Pages read: backend-node-async-promise-error-handling, backend-common-errors-exception-handling

- Also read the routing indexes `wiki/backend/index.md` and `wiki/backend/node/index.md`.
- `wiki_search` on the trigger ("Node stream pipeline error handling translate read error async generator", k=8) returned:
  - `platforms-processes-sentinel-driven-repl-payloads`
  - `debugging-signals-stack-traces`
  - `platforms-toolchains-tsx-top-level-await-without-type-module`
  - `testing-mocking-proving-no-file-was-written`
  - `platforms-filesystems-unix-domain-socket-path-length`

  All scored 0.74–0.76 and none is about streams. A second query ("stream.pipeline readable stream error destroy zip extraction") returned:
  - `testing-mocking-pull-probe-for-an-unread-request-body`
  - `backend-node-boundaries-nestjs-multer-upload-errors`
  - `backend-common-errors-exception-handling`

  None of these covers pipeline error precedence.
- No existing page covers this trigger, so it got a new page and no merge.
- Conflicts: none. The page follows the wrap-with-cause rule in `exception-handling`.
- `related:` links:
  - Added both ways with `backend-node-async-promise-error-handling`.
  - Added from the new page to `backend-common-errors-exception-handling`. The reverse link was left out because open PR #315 edits that file, and the link is not worth a merge conflict.

## Open-PR check

Listed 30 open `knowledge/*` heads: #293, #298–#301, #304–#310, #315, #317–#319, #324, #328–#332, #334, #335, #340, #342–#352. This headless run has no git access, so it compared candidates by PR title and changed-file list only.

- 460fe9cf6399809e: **new**.
  - No open PR touches `wiki/backend/node/` or a stream or pipeline page.
  - #315 edits `backend/common/errors/exception-handling.md` for a different trigger (Jackson 3 `asString()`), and this PR does not edit that file.
  - #352 edits `backend/index.md` (BullMQ jobs row). This PR changes only the node-subtree routing line there, so at most a trivial merge conflict is possible.
- b6792683bc2e06b5 (making an accessibility/contrast gate script descend into Shadow DOM): **released as a pending duplicate**. #340 edits `frontend/design/rendered-ui-gate-for-agent-built-screens.md`, the rendered UI gate page this candidate would extend.
- 30bb5a92a21ddfb9 (baseline-diff of finding lines when a rendered UI gate is already red): **released as a pending duplicate**, for the same overlap with #340's edit of the rendered-UI-gate page. #350 also adds a `qa/process` page.
- b5863e2d758c98fb, ea0395bace6acb63, f97f1f140f24f3ce, 3854abb03a001de5: content not read, so no verdict. Released to `pending`.

## Routing decision

| Insight | Target | Action |
|---------|--------|--------|
| 460fe9cf6399809e | backend/node/async/stream-pipeline-source-error-translation | new page |

- Layer test: the directive names only Node core APIs, so it belongs in the general layer. The project path appears only as field evidence.
- Category: `async` fits because the page is about promise-level error flow from `stream/promises`. No new category was needed.
- Plumbing:
  - `wiki/backend/node/index.md` has a new row.
  - The node line in `wiki/backend/index.md` now mentions this trigger.
  - `log.md` has a new ingest entry.

## Local-layer candidates

none
