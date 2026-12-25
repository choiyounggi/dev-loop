# Knowledge flush — 1 insight(s)

Headless autoflush run. This run claimed 5 candidates and ingested 1. It released the other 4 back to `pending`; none were retired:
- `b6792683bc2e06b5`: it overlaps open PR #340 (see Open-PR check).
- `b5863e2d758c98fb`, `ea0395bace6acb63`, `3854abb03a001de5`: this run cannot list `~/.dev-loop/queue`, so it never found the session files holding these rows. It could not read them, so a manual `/dev-loop:knowledge-flush` will pick them up.

## Verified best-practice

**`94a9125f1ee1a1de`: App shell that scrolls inside an inner `overflow: auto` box (screenshots and horizontal-overflow measurement).**

The claim has three parts:
- (a) A `fullPage: true` capture sizes itself from the document. It does not expand a scroll container inside the page. So on an app shell the image stops at one viewport, and the body's hidden content never appears. Capture with a taller viewport, scroll the target into view inside its box, and take a viewport capture instead.
- (b) `documentElement.scrollWidth` misses overflow that stays inside an inner scroll container. Measure every element's right edge and every scroll container's `scrollWidth > clientWidth`.
- (c) Print the full hit list, with an allow list for scrollers that are meant to scroll sideways.

Sources checked:
- https://github.com/microsoft/playwright/issues/12962: "[BUG] fullPage screenshot does not work when scrollable content does not scroll on the body". The issue confirms full-page captures do not expand a scrollable container inside the page. This supports (a).
- https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollWidth: `scrollWidth` includes "content not visible on the screen due to overflow", and the overflow test is `scrollWidth > clientWidth`. This supports (b).
- https://developer.mozilla.org/en-US/docs/Glossary/Scroll_container: `overflow` `scroll`/`auto`/`hidden` makes a scroll container, and its scrollport is its padding box. Overflow is clipped there and does not widen the document. This supports (b).
- https://playwright.dev/docs/api/class-page (already cited on the page): `fullPage` captures "the full scrollable page".

Field evidence comes from the originating session (chatbot-builder rich-formats task, 2026-12-03):
- Full-page captures repeated the top screen and never showed the editor being checked.
- At a phone width, the all-element measurement flagged only `.rail`, the designed horizontal tab bar.
- With `.rail` allow-listed and the list printed in full, the check was clean on 30 of 30 runs.

The "repeated top screen" image is tool-observed and was not reproduced in this run. The page says so.

Confidence: **verified** for mechanisms (a) and (b), from the Playwright issue and MDN. Part (c) is a field-tested practice. The page keeps `confidence: verified` because its existing claims were already locally reproduced.

## Existing-layer check

Pages read: qa-environments-horizontal-overflow-in-full-page-screenshots, qa-environments-element-crop-screenshots, frontend-design-rendered-ui-gate-for-agent-built-screens

What I checked:
- I routed via `wiki/qa/index.md` (environments) and ran `wiki_search` for "full page screenshot app shell inner scroll container overflow auto".
- `qa-environments-horizontal-overflow-in-full-page-screenshots` covers overflow in full-page captures, but only for a page whose document scrolls. It has no app-shell or inner-scroller case. **Merged** the candidate there instead of creating a new page.
- `qa-environments-element-crop-screenshots` already notes that `locator.screenshot()` on a scroll container captures only the scrolled part. It is consistent with the new section and already linked through `related`.
- `frontend-design-rendered-ui-gate-for-agent-built-screens` has a `horizontal scroll at 320px` check that uses only `documentElement.scrollWidth`. This candidate exposes the same gap there. I left that page untouched because open PR #340 edits it. Follow-up for after #340 merges: add the per-element and per-scroller measurement to its script.

Conflicts: none. The new section extends steps 1–4 and does not contradict them.

## Open-PR check

There were 28 open `knowledge/*` PRs: #344, #343, #342, #340, #335, #334, #332, #331, #330, #329, #328, #324, #319, #318, #317, #315, #310, #309, #308, #307, #306, #305, #304, #301, #300, #299, #298, #293. I compared their titles and changed-file lists from `gh pr list --json number,title,files`. This headless run cannot diff PR branches.

| Candidate | Overlapping PR | Verdict |
|-----------|----------------|---------|
| `94a9125f1ee1a1de` (app-shell capture and overflow) | None. No open PR touches `wiki/qa/environments/horizontal-overflow-in-full-page-screenshots.md` or the app-shell trigger. #343 touches `qa/environments/offscreen-render-capture-without-screen-recording.md` (macOS AppKit capture, a different trigger). #340 touches the rendered-UI gate page, which this run left alone. | **new** |
| `b6792683bc2e06b5` (Shadow DOM in an a11y/contrast gate script) | #340 edits `wiki/frontend/design/rendered-ui-gate-for-agent-built-screens.md`, the `ui-gate.mjs` page this candidate would change | **released** as a pending duplicate. This run did not fold into another branch, and the candidate stays queued. |
| `b5863e2d758c98fb`, `ea0395bace6acb63`, `3854abb03a001de5` | Not judged, because the content could not be read | **released** |

## Routing decision

- `94a9125f1ee1a1de` → `qa/environments/horizontal-overflow-in-full-page-screenshots.md` (merge). It adds:
  - a "When the app scrolls inside an inner box (app shell)" subsection with steps 5–7 and a measurement snippet
  - two edge-case rows and one Instead-of row
  - three sources, with `last_verified` set to 2026-12-03

  The `wiki/qa/index.md` load-when line was extended, and `log.md` got a `revise` entry. No new category was needed: the topic is screenshot and overflow verification, which `qa/environments` already holds.

## Local-layer candidates

none
