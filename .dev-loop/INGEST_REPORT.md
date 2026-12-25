# Knowledge flush — 2 insight(s)

Headless autoflush run, 2026-12-03. Claimed 6 queue rows; 2 ingested (both merged into existing pages), 4 released back to the queue because they overlap open `knowledge/*` PRs.

## Verified best-practice

1. **Playwright / Testing Library label locators over-match a helper control's `aria-label`** (row `033186ac77b31e02`) — **verified**.
   - Claim: when a control's `aria-label` repeats or starts with a field's label, `getByLabel('X')` resolves to the field and the control (strict-mode violation). Select with `{ exact: true }` in Playwright; in Testing Library use the plain string or a regex anchored at both ends.
   - Sources checked:
     - https://playwright.dev/docs/api/class-locator — `getByLabel` matches the `<label>`, `aria-labelledby` or the `aria-label` attribute; `exact` defaults to false (case-insensitive substring) and is ignored for a regex.
     - https://github.com/microsoft/playwright/issues/21624 — since 1.31 (PR #19726) `getByLabel` also matches `aria-label`; a real report of "resolved to 2 elements", with the error suggesting `{ exact: true }`.
     - https://testing-library.com/docs/queries/bylabeltext/ and https://testing-library.com/docs/queries/about/ — ByLabelText finds `aria-label`; `exact` defaults to true for strings; a regex matches a substring unless anchored with `^…$`.
   - Refinement over the candidate: Testing Library's string match is already exact, so only an unanchored regex or `{ exact: false }` over-matches there. The page row says this.
   - Field evidence: the originating session's E2E error text, which passed after `{ exact: true }`.

2. **A generated CSS override must reset the properties the base layer set** (row `8ae6cb25c0b475cb`) — mechanism **verified**, directive **field-tested**.
   - Claim: when a CSS generator writes breakpoint or state rules over a base rule, and the value kind changes which properties come out, the override must reset to initial values the properties that drop out (`flex: 0 1 auto`, `width: auto`, `align-self: auto`).
   - Sources checked:
     - https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/flex-basis — a non-`auto` `flex-basis` takes precedence over `width`.
     - https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/align-self — `stretch` applies only when the cross size is `auto`; otherwise it falls back to `flex-start`.
     - https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/flex — `flex` initial value `0 1 auto`.
   - How verified: the MDN text covers both failure mechanisms the candidate gives. The "diff the layers and emit resets" step comes from the originating session's own Chromium measurement (309.97px vs 47.59px) and its reset unit test. No external source prescribes it, so the row cites that field reproduction.

## Existing-layer check

Pages read: testing-e2e-e2e-stability, frontend-design-responsive-layout

- `wiki_search` top-5 for insight 1: testing-e2e-e2e-stability (×2), frontend-forms-validation-timing, platforms-tools-version-keyed-artifact-cache, frontend-accessibility-contrast-of-interactive-states. Only e2e-stability matches the trigger. It already has a sibling edge row (a test-id prefix over-matching nested ids), so this went in as a **merge**: a new edge row, a widened "When this applies", 4 sources, and an updated `testing/index.md` load-when line. No conflict.
- `wiki_search` top-5 for insight 2: testing-e2e-e2e-stability, frontend-design-responsive-layout (×2), testing-quality-markup-contract-assertions, frontend-design-design-system-lint-gate-for-agents. responsive-layout already has the closest directive: "a media query overriding `position` must reset the insets in the same override". The new case generalizes that pattern to generated CSS, so it went in as a **merge**: a new edge row, a new Instead-of row, 4 sources, and an updated `frontend/index.md` load-when line. No conflict.
- `last_verified` was left unchanged on both pages, because only the new rows were verified in this run.
- Existing `related:` links already connect the adjacent pages. None were added.

## Open-PR check

Listed with `gh pr list --repo choiyounggi/dev-loop --state open --json number,title,files --search "head:knowledge/"`: 29 open heads (#293–#345). This headless run cannot diff branch contents, so any candidate whose domain or trigger plausibly overlaps an open PR's pages was released, not ingested.

| Row | Candidate | Overlapping open PR(s) | Verdict |
|-----|-----------|------------------------|---------|
| `033186ac77b31e02` | Playwright/TL label locator over-match | none touch testing/e2e or label locators | **new** → ingested |
| `8ae6cb25c0b475cb` | generated CSS override resets | none touch frontend/design/responsive-layout or CSS cascade overrides (#340 is about `[hidden]` in the rendered-UI gate) | **new** → ingested |
| `b6792683bc2e06b5` | Shadow-DOM-aware accessibility/UI gate script | #340 (`frontend/design/rendered-ui-gate-for-agent-built-screens`), #345 (qa/environments UI capture) | pending duplicate → **released** |
| `3854abb03a001de5` | idle-gap latency benchmarking on Apple Silicon | #335 (`backend/common/ml/inference-device-choice-on-apple-silicon`, `profile-before-optimizing`, `self-hosted-model-load-latency`) | pending duplicate → **released** |
| `ea0395bace6acb63` | re-measure suite runtime before setting a gate/CI timeout | #330 ("size a gate's per-CHECK timeout…", `gate-evidence-exit-code-class`) | pending duplicate → **released** |
| `b5863e2d758c98fb` | Claude Code behind a gateway still calls api.anthropic.com while an OAuth login remains | #328 (`spawning-an-agent-cli-from-a-server`, gateway proxy), #298 (`gateway-model-alias-resolution`) | pending duplicate → **released** |

## Routing decision

- Insight 1 → `testing/e2e/e2e-stability.md` (id `testing-e2e-e2e-stability`): edge-case row. This is the E2E selector-stability page, and it already owns label/test-id locator choice and the prefix over-match case.
- Insight 2 → `frontend/design/responsive-layout.md` (id `frontend-design-responsive-layout`): an edge-case row plus an Instead-of row, next to the existing "reset the insets in the same override" row. Breakpoint overrides belong to this page.
- No new category was needed.

## Local-layer candidates

none — both ingested directives hold in any codebase. Project names appear only as the context of the field evidence.
