---
id: testing-e2e-e2e-stability
domain: testing
category: e2e
applies_to: [general]
confidence: verified
sources:
  - https://playwright.dev/docs/best-practices
  - https://playwright.dev/docs/locators
  - https://playwright.dev/docs/actionability
  - https://playwright.dev/docs/auth
  - https://testing-library.com/docs/queries/about/
  - https://developer.mozilla.org/en-US/docs/Web/CSS/Attribute_selectors
  - https://testing-library.com/docs/queries/bytestid/
  - "Local reproduction 2026-10-11 (jsdom 30.1.2, @testing-library/dom 10.4.2): a test-id prefix selector over sections that each hold a shared heading id"
  - "Field case 2026-10 (linkly-invitation task t5; recorded by the originating session): a section-order helper read 15 ids where 8 sections existed"
  - https://playwright.dev/docs/api/class-locator
  - https://github.com/microsoft/playwright/issues/21624
  - https://testing-library.com/docs/queries/bylabeltext/
  - "Field case 2026-12-03 (chatbot-builder b12 E2E; recorded by the originating session): getByLabel on a field resolved to the field and a helper button whose aria-label starts with the field's label"
last_verified: 2026-10-11
related: [testing-flaky-diagnosing-flaky-tests, testing-data-test-data-and-isolation, testing-quality-minimum-case-set, testing-mocking-what-to-mock, qa-environments-headless-browser-bot-blocking, testing-e2e-dynamic-file-input-uploads-in-headless-chromium, frontend-forms-layout-shift-on-blur-before-a-click]
---

# Keeping Browser E2E Tests Stable and Fast

## When this applies

You are writing browser E2E tests (Playwright/Cypress-style), an E2E suite is
flaky or slow, or you are choosing selectors and setup strategy for one. Also
when a component or E2E test collects a set of elements by a test-id prefix, or
selects a field by its label while another control's `aria-label` repeats it.

## Do this

1. Select elements in this stability order — take the first row that applies:

| Selector | Use when |
|----------|----------|
| User-visible role/label (`getByRole` with accessible name, `getByLabel`; text for non-interactive elements) | First choice for every element a user perceives — it tests what users experience and survives markup/style refactors |
| Dedicated test id (`data-testid`) | The element has no accessible identity and giving it one (edge case below) is not warranted |
| CSS classes / DOM structure / `nth-child` | Last resort, only when neither row above can address the element — structure-bound selectors break on style refactors; styling classes are not contracts |

2. **Wait on conditions, never durations.** Rely on the framework's
   auto-waiting and web-first assertions (`expect(locator).toHaveText(...)`
   retries until timeout); when an explicit wait is needed, target the
   condition — element visible, request settled — with a bounded timeout.
   Hard sleeps are the #1 E2E flake source ([testing-flaky-diagnosing-flaky-tests]).
3. **Set up state through the fastest layer.** Reach the state under test via
   API calls, seeded data, or saved storage state — log in once per worker via
   API and reuse the auth state. Drive the UI only for the flow the test
   verifies; UI-path setup in every test multiplies flake surface and runtime.
4. **Each test owns independent data** ([testing-data-test-data-and-isolation]).
   E2E against a shared mutable environment inherits every collision; give
   parallel workers their own accounts and rows.
5. **Scope E2E to the few user-critical flows.** Case-level coverage
   (boundaries, error contracts) is unit/integration's job
   ([testing-quality-minimum-case-set]); level choice → level pyramid in
   wiki/testing/strategy/.
6. **Stub only third-party/external calls at the network edge** (payment,
   analytics, external APIs) and keep your own stack real — exercising your
   real stack is what E2E verifies ([testing-mocking-what-to-mock]).
7. When an E2E test is identified as flaky, apply the same quarantine policy
   as unit tests: out of the blocking path, ticketed, fixed, proven by a clean
   streak ([testing-flaky-diagnosing-flaky-tests]).

## Edge cases

| Case | Then |
|------|------|
| Interactive element has no accessible name (icon-only button) | Add an `aria-label` — this fixes the product's accessibility and gives the test a stable role locator; fall back to a test id for purely decorative targets |
| Tests mutate shared server-side state (settings, org-wide data) | Authenticate each parallel worker with its own account so workers cannot collide |
| Entry animation makes clicks land on a moving element | Auto-waiting's stability check waits for the bounding box to settle; disable or shorten animations in the test environment to cut wait time and misclicks |
| Saved auth/storage state expires during long runs | Regenerate it in the setup project once per run — never per test, and never by committing credentials or state files to the repo |
| A test collects elements by a test-id prefix or pattern (`[data-testid^="section-"]`, `getAllByTestId(/^section-/)`, `{ exact: false }`) and shared components inside them render ids that start the same way (`section-title`) | List the ids the page actually renders first. Then qualify the prefix by element type (`section[data-testid^="section-"]`) or compare against the exact id list: a prefix matches every id that starts the same way, so each nested heading adds a match and a count or order assertion cannot pass. A plain string (`getAllByTestId('section-hero')`) is an exact match and does not over-match |
| A control's `aria-label` repeats or starts with a field's label (a helper button "Insert value into Reply 1" next to the field "Reply 1"), and a test selects the field by label | Select the field with `getByLabel('Reply 1', { exact: true })` in Playwright; in Testing Library use the plain string, or a regex anchored at both ends (`/^Reply 1( \*)?$/` when a required marker follows). Both libraries match `aria-label` attributes as well as `<label>` text. Playwright's default label match is a case-insensitive substring, so the field and the button both match and the action throws a strict-mode violation ("resolved to 2 elements"). Testing Library's string match is already whole-string; a regex anchored only at the start (`/^Reply 1/`) or `{ exact: false }` over-matches the same way. Re-run the label-based tests whenever a change adds an `aria-label` that contains an existing label |

## Instead of

| If you are about to | Do this instead | Why |
|---------------------|-----------------|-----|
| `sleep(3000)` after a click | Web-first assertion on the expected outcome (`toHaveText`/`toBeVisible`-style, auto-retrying) | The sleep is too long on every green run and too short under load; the assertion proceeds the moment the outcome holds |
| Select with `nth-child`/CSS-class chains | Role/label locator, or a dedicated test id | Structure and styling change without behavior changing; user-visible identity survives refactors |
| Log in through the UI in every test | API login once per worker; reuse saved storage state | Repeated UI login multiplies runtime and flake surface without verifying anything new |
| Stub your own backend to make a flaky E2E pass | Stub only third-party edges; fix the instability in your stack or the test's waits/data | Your own stack's behavior is the thing E2E exists to verify; stubbing it leaves the flow unproven |

## Sources

- https://playwright.dev/docs/best-practices — user-facing locators over CSS/XPath; web-first assertions; test isolation; stub only what you don't control
- https://playwright.dev/docs/locators — role/label/text locators first; test ids when semantics are insufficient; structure-bound CSS/XPath not recommended
- https://playwright.dev/docs/actionability — auto-waiting: visible/stable/enabled checks retried before each action
- https://playwright.dev/docs/auth — authenticate once in a setup project, reuse storage state; per-worker accounts for mutating tests
- https://testing-library.com/docs/queries/about/ — query priority: role with accessible name first, test id last resort
- https://developer.mozilla.org/en-US/docs/Web/CSS/Attribute_selectors — `[attr^=value]` "Represents elements with an attribute name of _attr_ whose value is prefixed (preceded) by _value_"; `[attr=value]` matches a value that "is exactly _value_"
- https://testing-library.com/docs/queries/bytestid/ — `getByTestId(container, text: TextMatch, options?: { exact?: boolean = true, … })`
- Local reproduction 2026-10-11 (jsdom 30.1.2, @testing-library/dom 10.4.2): four `<section data-testid="section-…">` elements, each holding `<h2 data-testid="section-title">` — `[data-testid^="section-"]` matched 8, `section[data-testid^="section-"]` matched the 4 sections; `queryAllByTestId(body, /^section-/)` and `queryAllByTestId(body, 'section-', { exact: false })` matched 2 for one section with its heading, and the string `'section-'` matched 0
- Field case 2026-10 (linkly-invitation task t5, Vitest 5.0.3 + jsdom; recorded by the originating session): a plan's section-order helper using `[data-testid^="section-"]` returned 15 ids (7 of them `section-title`) where 8 sections were expected; the element-qualified selector returned exactly the 8
- https://playwright.dev/docs/api/class-locator — `getByLabel` locates by the associated `<label>` or `aria-labelledby` element, or by the `aria-label` attribute; `exact`: "Whether to find an exact match: case-sensitive and whole-string. Default to false. Ignored when locating by a regular expression"
- https://github.com/microsoft/playwright/issues/21624 — since Playwright 1.31 (PR #19726) `getByLabel` also matches `aria-label`; `getByLabel('Nachname')` resolved to 2 elements (a field and a table header) and the error suggested `{ exact: true }`
- https://testing-library.com/docs/queries/bylabeltext/ — ByLabelText also finds elements by `aria-label`; `exact` defaults to `true`; per queries/about, a regex matches a substring unless anchored with `^…$`
- Field case 2026-12-03 (chatbot-builder b12, Playwright E2E; recorded by the originating session): `getByLabel('응답 1 문구 1')` "resolved to 2 elements: textarea, button[aria-label=…에 지식베이스 값 넣기]" after a knowledge-base insert button was added beside each reply field; it passed with `{ exact: true }`
