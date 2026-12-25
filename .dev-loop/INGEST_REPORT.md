# Knowledge flush — 4 insight(s)

Headless autoflush run, claim id `20261207-144446-4282`. `queue-claim.js claim` returned 11 rows. 4 were ingested (3 new pages, 1 merge), 7 were released back to `pending` — see Open-PR check and Routing decision.

## Verified best-practice

**24a62be1b6371649 — prove scrollability through user input, not `scrollLeft` assignment** (confidence: verified)
- Claim: an E2E test that sets `scrollLeft`/`scrollTop` passes on an `overflow: hidden` element; hover the container, `mouse.wheel`, then poll the position.
- Sources: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overflow (hidden is still a scroll container, scrollable by `scrollLeft`/`scrollTo()`, not by wheel or drag); https://www.stefanjudis.com/today-i-learned/elements-with-overflow-hidden-are-scrollable/ (hidden vs clip); https://playwright.dev/docs/api/class-mouse (`mouse.wheel` "does not wait for the scrolling to finish before returning").
- Field evidence from the row: the scrollLeft version passed on an `overflow: hidden` mutant; the wheel version failed with `scrollLeft` 0 (expected 748), Chromium, Playwright 1.65.

**10017da45c157762 — routed fake origin cannot frame localhost under Chromium Local Network Access** (confidence: verified)
- Claim: a page served by `page.route`/`route.fulfill` under a made-up origin is treated as public and is blocked from iframing a localhost server (`net::ERR_BLOCKED_BY_LOCAL_NETWORK_ACCESS_CHECKS`); serve the host page from a real loopback server.
- Sources: https://issues.chromium.org/issues/441736393 (localhost requests from iframes blocked by LNA checks); https://github.com/usetrawler/trawler/pull/221 (a `route.fulfill` document is treated as public; its loopback requests fail with this error); https://github.com/openfga/openfga/issues/3318 (iframe needs `allow="local-network-access"`).
- Not asserted: a Chromium command-line flag to disable the check (no source confirmed its name).

**4cefb415f69e4e89 — Vite dep scan does not follow `new Worker(new URL(...))`** (confidence: verified for the mechanism; the `optimizeDeps.entries` form is field-tested)
- Claim: worker-only packages are discovered late, causing a re-optimize and full page reload on a cold cache; pre-bundle them.
- Sources: https://vite.dev/config/dep-optimization-options.html (default crawl of `.html` files; custom `entries` overwrite the default; dev-only); https://github.com/pwrdrvr/PwrGit/pull/399 (same failure from a `new Worker(new URL(...))` file, fixed with `optimizeDeps.include`); https://github.com/vitejs/vite/commit/092cb3b4247a06ba176c094a9a743d335adc6574 (log wording change and the `optimizeDeps.include` hint).
- Changed during verification: the row's directive named only `optimizeDeps.entries`. No external source confirmed that form, so the page lists the documented `include` form first and labels the `entries` form (with `index.html` kept, since `entries` replaces the default crawl) as field-tested.

**950b653a2e8ec428 — fflate reads a pinned `mtime` with local getters** (confidence: verified)
- Claim: build the fixed zip date from local fields (`new Date(1980, 0, 1)`) at each call; a UTC instant throws `date not in range 1980-2099` west of UTC and changes bytes east of it.
- Sources: https://github.com/101arrowz/fflate/blob/3930b67e7f49c4f84043e640e1b6e5b06322e7d6/src/index.ts (`getFullYear() - 1980` and local getters; range check); https://github.com/ExaDev/documents.js/issues/1242 (crash under a negative-offset zone).
- Field evidence from the row: identical bytes under `TZ=Asia/Seoul` and `TZ=America/Los_Angeles`; DOS date field `0x0021`.

## Existing-layer check

`wiki_search` (k=6) for each trigger: no page covers scroll assertions, LNA, Vite worker dep scanning, or zip mtime. Closest hits were `frontend-forms-layout-shift-on-blur-before-a-click`, `qa-environments-element-crop-screenshots`, `qa-environments-browser-console-capture-gaps`, `debugging-signals-logs-and-correlation` and `platforms-environment-timezone-and-locale`. The last one owns "time code behaves differently across machines", so the fflate row was merged there instead of making a new page. No conflicting directive found.

Pages read: testing-e2e-e2e-stability, testing-e2e-polling-an-animated-element-for-its-end-position, platforms-environment-timezone-and-locale, testing-flaky-diagnosing-flaky-tests, frontend-performance-bundle-and-assets

Created:
- `wiki/testing/e2e/scroll-assertions-through-user-input.md`
- `wiki/testing/e2e/routed-page-framing-a-localhost-server.md`
- `wiki/platforms/toolchains/vite-dep-scan-skips-worker-entries.md`

Updated: `wiki/platforms/environment/timezone-and-locale.md` (1 edge row, 1 Instead-of row, 3 sources, `last_verified`), `wiki/testing/flaky/diagnosing-flaky-tests.md` (`related:` backlink to the Vite page), `wiki/testing/index.md` (2 e2e rows), `wiki/platforms/index.md` (1 toolchains row, timezone load-when extended), `log.md`.

Backlinks not added on purpose: `testing-e2e-e2e-stability` and `testing-quality-tests-that-cannot-fail` are named in the new e2e pages' `related:` but are being edited by open PRs #346 and #300, so this PR leaves them untouched to avoid a conflict.

## Open-PR check

`gh pr list --repo choiyounggi/dev-loop --state open --search "head:knowledge/"` returned 30+ open knowledge/* PRs (#293–#348). This headless run cannot diff branch content, so it judged overlap from each PR's title and changed `wiki/` paths (`--json files`).

| Candidate | Overlapping open PR | Verdict |
|-----------|---------------------|---------|
| 24a62be1b6371649 (scroll assertions) | none on this trigger. #346 edits `testing/e2e/e2e-stability.md` for `getByLabel` exact matching and #300 edits `tests-that-cannot-fail.md`; different situations, and this PR adds a separate page | new → ingested |
| 10017da45c157762 (LNA iframe) | none; no open PR touches LNA, iframes or `page.route` | new → ingested |
| 4cefb415f69e4e89 (Vite worker deps) | none; no open PR touches Vite or `platforms/toolchains/` | new → ingested |
| 950b653a2e8ec428 (fflate mtime) | none; no open PR touches `platforms/environment/` or zip output | new → ingested (merge) |
| b5863e2d758c98fb (Claude Code gateway + leftover claude.ai login) | #328 (`spawning-an-agent-cli-from-a-server`, gateway env), #298 (gateway alias resolution) | pending duplicate → claim released |
| ea0395bace6acb63 (re-measure suite runtime before a gate timeout) | #330 (per-CHECK timeout sizing) | pending duplicate → claim released |
| 3854abb03a001de5 (idle-gap latency on Apple Silicon) | #335 (Apple Silicon inference device, model load latency) | pending duplicate → claim released |
| b6792683bc2e06b5 (shadow DOM in a UI/contrast gate) | #340 (`rendered-ui-gate-for-agent-built-screens`) | pending duplicate → claim released |
| 30bb5a92a21ddfb9 (red UI gate: diff against a sibling baseline page) | #340 (same rendered-UI-gate page) | pending duplicate → claim released |
| cc06e2c66bd16292, 1100e4983ec4d006 | not assessable: rows not read (see Routing decision) | claim released |

## Routing decision

- 24a62be1b6371649 → `testing/e2e/scroll-assertions-through-user-input` (new page). An E2E assertion technique; e2e is the owning category.
- 10017da45c157762 → `testing/e2e/routed-page-framing-a-localhost-server` (new page). A test-harness setup failure specific to Playwright routing on Chromium.
- 4cefb415f69e4e89 → `platforms/toolchains/vite-dep-scan-skips-worker-entries` (new page). The toolchains category already holds "a tool covers less than its name says" pages (eslint-config-next, tsx); a dev-server dependency scan that skips worker entries is the same kind. The frontend domain has no build-tooling category.
- 950b653a2e8ec428 → merged into `platforms/environment/timezone-and-locale` (edge + Instead-of rows). The lesson is a timezone-dependent library read, which that page owns.
- b5863e2d758c98fb, ea0395bace6acb63, 3854abb03a001de5, b6792683bc2e06b5, 30bb5a92a21ddfb9 → not routed; released for a later run after their overlapping PRs merge or close.
- cc06e2c66bd16292, 1100e4983ec4d006 → not processed. This run cannot list `~/.dev-loop/queue/`; their session files were not among the session ids found in `~/.claude/history.jsonl` (claim order places them between `55aeb3e6-…` and `99fadd71-…`). Claims released unread so a manual `/dev-loop:knowledge-flush` can pick them up.

## Local-layer candidates

none — the 4 ingested directives hold in any codebase. Their field evidence names one project, which is recorded only as a field case.
