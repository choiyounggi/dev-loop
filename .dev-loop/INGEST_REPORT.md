# Knowledge flush — 1 insight

Claimed 8 queue rows. 1 ingested as a new page. 7 released back to `pending`: 6 overlap open `knowledge/*` PRs, and 1 could not be read in this headless run.

## Verified best-practice

**`1043ff5e0f1cbeda`: two checks that each start the Vite CLI in the same package cannot run at the same time on Vite 8.4+, even on different ports** → `verified`.

- Claim: Vite 8.4 refuses a second live CLI process when command, project root, config file and mode all match. The port is not compared. Run the checks in sequence, give each server its own `cacheDir`, or use `--bypass-lock`.
- Sources:
  - https://vite.dev/guide/cli ("Process locks": the four matching fields, live owner, `<cacheDir>/lock`, `--bypass-lock` for dev, build and preview)
  - https://vite.dev/blog/announcing-vite8-4 (introduces the check and its message)
  - https://github.com/vitejs/vite/pull/23624 (the upstream change)
  - https://github.com/vitejs/vite/issues/24417 (stale lock on Windows after PID reuse)
  - https://github.com/reddoorla/reddoor-maintenance/issues/2312 (a different port does not help; the flag is unknown on 8.3.x)
  - https://github.com/Pasta-Devs/Marinara-Engine/pull/9894 and https://github.com/baracel-dev/ktda-bo-admin/pull/10 (separate cache per test server)
- How verified: WebSearch over the Vite docs and GitHub. The documented message matches the session's error on Vite 8.4.1: the e2e run exited 1 beside another check and passed 66 tests alone.
- Changed from the candidate: it said Vite allows one dev process per project and offered only sequential runs. The page narrows the rule to the four matching fields and adds the two ways to run servers together.
- Caveats for the reviewer:
  - WebFetch was not permitted, so the Vite pages were read through search extracts, not in full.
  - Nothing was re-run here. The session's failure is the only reproduction.
  - "The lock is CLI-only, `createServer()` is not locked" comes from downstream projects. The page says so and tells readers to test it.

## Existing-layer check

Pages read: platforms-processes-signalling-a-remembered-pid, testing-flaky-e2e-failures-moving-under-host-cpu-contention

- Also read: `INDEX.md`, `wiki/testing/index.md` and `wiki/platforms/index.md` in full.
- `wiki_search`, query 1 ("running two checks concurrently that each start a Vite dev server for the same package", k=8), top 5: platforms-tools-version-keyed-artifact-cache, mobile-cross-platform-agent-build-and-verify-loop-in-expo-exact, testing-flaky-diagnosing-flaky-tests, frontend-design-design-system-lint-gate-for-agents, testing-flaky-e2e-failures-moving-under-host-cpu-contention.
- `wiki_search`, query 2 ("parallel test commands share port or dev server lock, second server refuses to start", k=8), distinct pages: backend-common-jobs-scheduled-job-overlap, debugging-concurrency-intermittent-failures, testing-flaky-diagnosing-flaky-tests, testing-flaky-docker-vm-oversubscription-under-parallel-containers, testing-data-testcontainers-reaper-on-docker-desktop-macos.
- No snippet or index row covers a dev-server process lock, so this is a new page. No conflicts found.
- `related:` links:
  - Both ways: the two pages on the `Pages read` line.
  - One way, from the new page: platforms-toolchains-flag-availability-at-the-execution-site (known from its index row, not opened).

## Open-PR check

`gh pr list --repo choiyounggi/dev-loop --state open --search "head:knowledge/"` was run with a raised limit and returned open heads from #293 to #354. This run has no git access, so overlap was judged from PR titles, changed-file lists and the PR bodies of #350 to #354.

| Candidate | Overlapping open PR | Verdict |
|-----------|--------------------|---------|
| `1043ff5e0f1cbeda` Vite process lock | None by trigger. #349 adds `vite-dep-scan-skips-worker-entries.md` (worker dependencies missing from the pre-bundle scan) in the same folder. It and other open PRs also add rows to `wiki/platforms/index.md`, so a text-level merge conflict there is possible | new — ingested |
| `945a3f230f7ae585` rerun a 0-finding UI gate with a known-bad selector | #340 edits the rendered UI gate page | pending duplicate — claim **released** |
| `b6792683bc2e06b5` Shadow DOM in a UI gate | #340 | pending duplicate — claim **released** |
| `30bb5a92a21ddfb9` UI-gate baseline via a sibling page | #340 | pending duplicate — claim **released** |
| `b5863e2d758c98fb` gateway + leftover OAuth login | #328, #298 | pending duplicate — claim **released** |
| `ea0395bace6acb63` re-measure gate timeout | #330 | pending duplicate — claim **released** |
| `3854abb03a001de5` idle-gap latency on Apple Silicon | #335 | pending duplicate — claim **released** |
| `f97f1f140f24f3ce` unknown | Not judged: this run cannot list `~/.dev-loop/queue`, and the session ids tried from `history.jsonl` did not match its file | not handled — claim **released** |

The topics and overlaps of the six duplicate rows come from the #350 and #354 reports. Their rows were not opened in this run. All five overlapping PRs (#298, #328, #330, #335, #340) are still open.

These seven rows will come back on every headless flush until those PRs are merged or closed, or a manual `/dev-loop:knowledge-flush` folds them.

## Routing decision

| Insight | Target | Action |
|---------|--------|--------|
| `1043ff5e0f1cbeda` | `platforms/toolchains/vite-process-lock-between-concurrent-checks.md` | new page |

- Layer test: the directive names only Vite behaviour, so it is general. The originating project is not named in the page.
- Category: the candidate suggested `testing`. The cause is a tool's version-specific behaviour and it also hits a plain `vite dev` beside a check, so it sits with the other JS toolchain pages. The link from the e2e contention page covers the testing entry point.
- No new category.
- Plumbing: one row in `wiki/platforms/index.md` (toolchains) and one `log.md` line. The root `INDEX.md` was not changed.

## Local-layer candidates

none
