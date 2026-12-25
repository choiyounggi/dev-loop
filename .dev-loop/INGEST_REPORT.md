# Knowledge flush — 1 insight(s)

Headless autoflush run `20261130-114208-5905`. Claimed 4 queue rows; ingested 1, released 3 as pending duplicates of open knowledge PRs.

## Verified best-practice

**97204150056d7e6d — Apple Vision OCR: turn off language correction when symbols must survive** → `confidence: field-tested`

- Claim: when Vision text recognition (`VNRecognizeTextRequest`) must return circled choice marks (①②③④), codes or numbers verbatim, set `usesLanguageCorrection = false`, pin `recognitionLanguages`, and test with a multi-line in-process image (a one-line image of the marks does not reproduce the loss).
- Sources checked:
  - https://developer.apple.com/documentation/vision/vnrecognizetextrequest/useslanguagecorrection — fetched through the docs JSON endpoint: "When this value is `true`, Vision applies language correction during the recognition process. Disabling this property returns the raw recognition results, which provides performance benefits but less accurate results." No default value stated.
  - https://developer.apple.com/documentation/vision/vnrecognizetextrequest — `recognitionLanguages` and `customWords` abstracts.
  - https://developer.apple.com/forums/thread/129717 and https://developer.apple.com/forums/thread/121048 — developers report umlauts recognized only with `usesLanguageCorrection = false` (pre-iOS 14 / Big Sur); supports "correction rewrites non-dictionary glyphs".
- How verified: Apple's docs confirm the mechanism (correction rewrites the raw string, off returns raw output). The circled-mark loss itself is field evidence: the originating project's code (`request.usesLanguageCorrection = false  // dictionary correction drops choice marks like ②`) and its multi-line regression test `testKeepsCircledChoiceMarks`, with the session's recorded result ("①2 9③5 ④7" with correction on; all four marks with it off). A fresh local repro was not run in this headless session (writes outside the wiki checkout were not permitted), so the page stays `field-tested`, not `verified`.

## Existing-layer check

- `wiki_search` top hits for the trigger ("macOS Vision OCR VNRecognizeTextRequest language correction"; "OCR text recognition circled numbers multiple choice regression test image"; "screen capture app's own window content macOS Vision recognize text"): backend-python-language-default-encoding-in-text-io, backend-common-integrations-wrapping-quotes-in-a-frontmatter-value, frontend-design-lightness-steps-on-dark-surfaces, infrastructure-ci-cd-review-bot-adopted-as-a-blocking-gate, qa-exploratory-exploratory-sessions, qa-environments-offscreen-render-capture-without-screen-recording. None covers OCR or Vision text recognition — no merge target.
- Read `INDEX.md`, `wiki/platforms/index.md`, `wiki/mobile/index.md`: no OCR / Apple-framework page in any category.
- Created new page `platforms-macos-vision-ocr-language-correction`; `related:` → qa-environments-offscreen-render-capture-without-screen-recording (backlink added there), platforms-environment-unicode-text-matching, testing-quality-tests-that-cannot-fail.
- Conflicts flagged: none.

Pages read: qa-environments-offscreen-render-capture-without-screen-recording, platforms-filesystems-unix-domain-socket-path-length, platforms-environment-unicode-text-matching, testing-quality-tests-that-cannot-fail

## Open-PR check

Listed with `gh pr list --repo choiyounggi/dev-loop --state open --search "head:knowledge/" --json number,title,files` — 26 open `knowledge/*` heads (#293–#342). This headless run cannot diff their content, so any candidate whose domain/trigger plausibly overlaps an open PR was released back to `pending` rather than ingested:

| Candidate | Overlapping open PR | Verdict |
|-----------|---------------------|---------|
| 97204150056d7e6d (Vision OCR language correction) | none — no open PR touches OCR, Vision, or a macOS-framework page | **new** — ingested |
| b5863e2d758c98fb (Claude Code gateway + leftover claude.ai login still calls api.anthropic.com) | #328 (`platforms/processes/spawning-an-agent-cli-from-a-server.md`, gateway proxy / `ANTHROPIC_BASE_URL` rows from the same source session), #298 (gateway alias resolution) | **pending duplicate** — claim released |
| ea0395bace6acb63 (re-measure suite runtime before setting a gate timeout) | #330 (`infrastructure/agent-orchestration/gate-evidence-exit-code-class.md`, per-CHECK timeout sizing) | **pending duplicate** — claim released |
| 3854abb03a001de5 (idle-gap latency on Apple Silicon benchmarks) | #335 (`backend/common/ml/inference-device-choice-on-apple-silicon.md`, `self-hosted-model-load-latency.md`, `profile-before-optimizing.md`) | **pending duplicate** — claim released |

## Routing decision

- 97204150056d7e6d → `platforms/macos/vision-ocr-language-correction.md` (new category `macos`).
  - Why a new category: the platforms domain already plans per-OS categories (`windows`, `linux` in its "Planned" table); existing categories (`shells`, `tools`, `environment`, `filesystems`, `processes`, `toolchains`) cover CLI/shell/file/process behavior, not an OS framework API's behavior. `mobile` was checked and rejected: it covers app lifecycle/offline/release concerns, and the field case is a macOS app. The page's `applies_to` lists `ios` as well, since the API is shared.
  - Layer test: general — the directive names only Apple's public API and a test shape, nothing from the originating repository.
- Plumbing: `wiki/platforms/index.md` gains a `## macos` table with the page's load-when line; `INDEX.md` platforms row mentions macOS framework behavior; `log.md` has the ingest entry.

## Local-layer candidates

none
