---
id: testing-mocking-vitest-hook-returning-a-mock
domain: testing
category: mocking
applies_to: [general, vitest]
confidence: verified
sources:
  - https://vitest.dev/api/hooks.html
  - https://vitest.dev/guide/lifecycle
  - https://github.com/vitest-dev/vitest/releases/v0.10.0
  - https://vitest.dev/api/mock
last_verified: 2026-12-17
related: [testing-mocking-wrapper-label-pinned-by-a-boundary-fault, testing-mocking-what-to-mock]
---

# A Vitest `beforeEach`/`beforeAll` Arrow Body That Returns a Mock

## When this applies

A Vitest setup hook is written as a brace-less arrow whose expression returns a
function — `beforeEach(() => mock.mockClear())`, `beforeEach(() => vi.mocked(fn).mockReset())`,
`beforeAll(() => vi.spyOn(obj, 'm'))`. Or tests fail with an error thrown from
a mock called with no arguments, and the stack trace runs through
`callCleanupHooks` or another teardown frame rather than the test body.

## Do this

1. **Write the hook body in braces when it is meant to return nothing:**
   `beforeEach(() => { mock.mockClear() })`. Vitest treats a function returned
   from `beforeEach` as that test's cleanup (from `beforeAll`, as the file's
   `afterAll` cleanup) and calls it after the test. `mockClear()`,
   `mockReset()`, `mockImplementation()` and `vi.spyOn()` all
   return the mock itself, so the arrow shorthand hands the mock back as the
   cleanup and Vitest then calls it with no arguments.
2. **Return a function from the hook only when it is the teardown you want:**
   `beforeEach(() => { start(); return () => stop() })`. Keep setup and its
   teardown together this way, or use `afterEach`/`onTestFinished`.
3. **When a test fails from a no-argument mock call that no test made, read the
   stack for a cleanup frame** (`callCleanupHooks` and similar) and check the
   file's setup hooks for a brace-less arrow before changing the mock.

| Hook written as | What Vitest does after the test |
|-----------------|---------------------------------|
| `beforeEach(() => { mock.mockClear() })` | Nothing extra |
| `beforeEach(() => mock.mockClear())` | Calls `mock()` once with no arguments as cleanup |
| `beforeAll(() => vi.spyOn(obj, 'm'))` | Calls the spy once with no arguments after all tests in the file |
| `beforeEach(async () => { … })` | Nothing extra (the returned promise resolves to `undefined`) |

## Edge cases

| Case | Then |
|------|------|
| The mock's implementation ignores missing arguments, so nothing throws | Braces still matter: the cleanup call adds an entry to `mock.calls` and runs the real implementation for a spy, which can write, log or hit a fake server after the test's assertions |
| A codebase-wide check for this is wanted | Add an ESLint `no-restricted-syntax` rule that matches a concise-body arrow (`ArrowFunctionExpression[expression=true]`) passed to `beforeEach`/`beforeAll`, and prove it reports one known-bad hook before relying on it |
| The hook is `afterEach`/`afterAll` | The documented cleanup-return contract covers `beforeEach`/`beforeAll`; write these in braces too so the file follows one rule |

## Instead of

| If you are about to | Do this instead | Why |
|---------------------|-----------------|-----|
| Debug the mock's implementation because it "receives `undefined`" from nowhere | Look for a brace-less setup hook in the same file first | The call comes from Vitest's cleanup step, not from code under test |
| Write `beforeEach(() => vi.clearAllMocks())` as a one-liner | `beforeEach(() => { vi.clearAllMocks() })`, or set `clearMocks: true` in the Vitest config | A habit of brace-less hook arrows breaks the next time the body returns a mock |

## Sources

- https://vitest.dev/api/hooks.html — `beforeEach` "optionally" returns a cleanup function, "equivalent to `afterEach`"; `beforeAll` returns one equivalent to `afterAll`
- https://vitest.dev/guide/lifecycle — cleanup functions returned from `beforeEach` run after the test, after `afterEach` hooks
- https://github.com/vitest-dev/vitest/releases/v0.10.0 — the release that added returning a teardown function from `beforeEach`/`beforeAll`
- https://vitest.dev/api/mock — `mockClear`/`mockReset`/`mockImplementation` return the mock instance
- Field evidence 2026-12-17 (Vitest 5.1.2, pack loader tests; recorded by the originating session, not re-run in this flush): `beforeEach(() => mock.mockClear())` failed 6 tests with a stack trace through `callCleanupHooks` and a mock call whose argument was `undefined`; wrapping the body in braces made all 6 pass
