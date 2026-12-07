# Knowledge flush — 4 insight(s) into 3 pages

Claimed 9 queue rows. 4 ingested (two merged into one page), 5 released unprocessed because they plausibly overlap open `knowledge/*` PRs (this headless run cannot diff those PRs).

## Verified best-practice

1. **`c47984c6992ef6dd` — pixel-diff gate blind to pale fixture colours** → `verified`.
   Claim: pixelmatch marks a pixel different only when its squared YIQ delta exceeds `35215 × threshold²` (≈352 at 0.1); `#ffe8cc` vs `#e7f0ff` scores ≈338, so a broken colour feature passes.
   Sources: https://github.com/mapbox/pixelmatch/blob/main/index.js (the `maxDelta` line, default 0.1, `colorDelta` coefficients); https://github.com/microsoft/playwright/blob/main/packages/playwright-core/src/third_party/pixelmatch.js (same rule, Playwright default 0.2); https://github.com/beaket/ui/issues/994; https://github.com/juspay/svelte-ui-components/pull/626.
   How verified: recomputed both pairs by hand from the coefficients — `#ffe8cc`/`#e7f0ff` = 338.1 (< 352), `#ffe066`/`#e7f0ff` ≈ 1805 (> 704), matching the session's 0.00% vs 8.35% mutant results.

2. **`4784e4add763ef76` — ESLint flat config lints git-ignored scratch files** → `verified`.
   Claim: flat config reads neither `.gitignore` nor `.eslintignore`; Prettier 3 reads `.gitignore` by default, which is why `format:check` stayed green.
   Sources: https://eslint.org/docs/latest/use/configure/migration-guide (includes the 2026-05-01 deprecation of the `@eslint/compat` `includeIgnoreFile` in favour of `eslint/config`); https://eslint.org/docs/latest/use/configure/ignore; https://github.com/eslint/eslint/commit/450040bd89b989b3531824c6be45feb5fe3d936b; https://www.npmjs.com/package/@eslint/compat; https://prettier.io/docs/cli; https://prettier.io/blog/2023/07/05/3.0.0.html.
   How verified: web search over the official docs and release notes. The session's `pnpm lint` exit 1 → exit 0 after deleting the file is kept as the field observation.

3. **`cc06e2c66bd16292` + `1100e4983ec4d006` — headless run reading a directory outside its working directory** (merged; same trigger) → `verified`.
   Claim: grant the directory at launch with `--add-dir` / `permissions.additionalDirectories`, or hand the run its file names. Inside a blocked run, read exact paths (a bare `Read` allow pre-approves outside paths) and report anything you could not reach.
   Source: https://code.claude.com/docs/en/permissions (fetched this run). Its sections "Working directories", "Read-only commands" (and `blockReadsOutsideWorkingDirectories`), "Allow a file tool outside the working directories" and "Additional directories grant file access, not configuration" support each step.
   How verified: docs fetch, plus this run reproduced the block. Bash `ls`/`find`/`cat`/`wc`/`grep` on `~/.dev-loop/queue` were refused with the working-directory message, `node -e` needed approval, an Explore subagent failed the same way, and Read by exact path worked.
   Changed from the candidates: cc06's directive (guess names from `history.jsonl`) became the fallback (step 3). The launcher fix from 1100 is step 1, because only that step is documented.

## Existing-layer check

`wiki_search` top hits considered:
- **Candidate 1:** frontend-design-lightness-steps-on-dark-surfaces, frontend-design-slop-detector-gate, frontend-accessibility-contrast-of-interactive-states, qa-process-blind-llm-judgment-of-a-visual-rule, frontend-design-two-theme-computed-color-comparison. A second query also returned frontend-design-rendered-ui-gate-for-agent-built-screens and qa-process-regression-scope.
- **Candidate 2:** infrastructure-ci-cd-changed-files-only-gates, qa-process-scope-purity-checks, platforms-toolchains-tsx-top-level-await-without-type-module, frontend-design-design-system-lint-gate-for-agents.
- **Candidates 3+4:** platforms-tools-deny-rules-under-bypassed-permissions, platforms-processes-spawning-an-agent-cli-from-a-server, platforms-tools-gitignore-directory-reinclusion, platforms-tools-search-evidence-from-a-wrapped-grep.

None covers these triggers. No page covers a pixel-diff threshold against fixture colours, ESLint ignore loading, or a headless run's working-directory limits. All three were created as new pages, and no conflicts were found.

Related links added:
- **Both ways:** qa-process-blind-llm-judgment-of-a-visual-rule ↔ the visual-diff page; testing-data-artifact-leakage-from-a-suite ↔ the ESLint page; platforms-tools-agent-permission-classifier-denials ↔ the headless page.
- **One way, from the new pages only:** testing-quality-tests-that-cannot-fail, testing-quality-harness-reverse-controls, infrastructure-ci-cd-changed-files-only-gates, platforms-processes-spawning-an-agent-cli-from-a-server, platforms-processes-non-interactive-cli-invocation. One-way keeps these pages out of this diff, since open PRs (#328, #317, #304) may edit them.

Pages read: platforms-tools-agent-permission-classifier-denials, qa-process-blind-llm-judgment-of-a-visual-rule, testing-data-artifact-leakage-from-a-suite

(The first page was read in full. For the other two, only the frontmatter was read, to add backlinks. The domain indexes `wiki/testing/index.md` and `wiki/platforms/index.md` were read in full, and every other page id above came from those index rows and `wiki_search` snippets.)

## Open-PR check

`gh pr list --repo choiyounggi/dev-loop --state open --search "head:knowledge/"` returned 33 open heads (#293–#349). Overlap was judged from titles, because this run has no git access.

| Candidate | Overlapping open PR | Verdict |
|-----------|--------------------|---------|
| `c47984c6992ef6dd` pixelmatch threshold | none (#340/#345/#346 touch the rendered-UI gate and CSS, not pixel-diff thresholds) | new — ingested |
| `4784e4add763ef76` ESLint + .gitignore | none (#299 is ktlint/grep) | new — ingested |
| `cc06e2c66bd16292`, `1100e4983ec4d006` headless directory access | none by trigger (#332 is `--disallowedTools Agent` for CI runners; #328 is child env/hooks). Neither page is edited here | new — ingested |
| `b5863e2d758c98fb` gateway + leftover OAuth login | #328 (gateway proxy), #298 (gateway alias resolution) | drop-pending — claim **released** |
| `ea0395bace6acb63` re-measure gate timeout | #330 (per-CHECK timeout sizing) | drop-pending — claim **released** |
| `b6792683bc2e06b5` Shadow DOM in a UI gate | #340 (rendered UI gate page), #345/#346 | drop-pending — claim **released** |
| `30bb5a92a21ddfb9` UI-gate baseline via sibling page | #340 (rendered UI gate page) | drop-pending — claim **released** |
| `3854abb03a001de5` idle-gap latency on Apple Silicon | #335 (Apple Silicon inference device page) | drop-pending — claim **released** |

## Routing decision

- `c47984c6992ef6dd` → `testing/quality/visual-diff-threshold-below-the-fixture-colour-gap.md`. The candidate is about whether a check can fail, which is testing/quality's job; the frontend/design pages compute colours but are not gates.
- `4784e4add763ef76` → `platforms/toolchains/eslint-flat-config-lints-gitignored-files.md`. Tool configuration behaviour, next to the other JS toolchain pages.
- `cc06e2c66bd16292` + `1100e4983ec4d006` → `platforms/tools/headless-run-reading-a-directory-outside-the-working-directory.md`. Agent-harness tool behaviour, next to agent-permission-classifier-denials.
- No new category was needed.

Index rows were added to `wiki/testing/index.md` (quality) and `wiki/platforms/index.md` (tools, toolchains), and 3 ingest lines to `log.md`.

## Local-layer candidates

none — all four ingested candidates are general.

Follow-up for the plugin itself (not a wiki page): `hooks/auto-flush.sh` could pass `--add-dir "$QUEUE"` to its `claude -p` spawn so headless flushes can list the queue. That is the page's step 1 applied to this repo.
