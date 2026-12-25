---
id: platforms-toolchains-vite-dep-scan-skips-worker-entries
domain: platforms
category: toolchains
applies_to: [general, vite]
confidence: verified
sources:
  - https://vite.dev/config/dep-optimization-options.html
  - https://github.com/pwrdrvr/PwrGit/pull/399
  - https://github.com/vitejs/vite/commit/092cb3b4247a06ba176c094a9a743d335adc6574
  - "Field case 2026-12 (a web canvas editor, task m2-codeview; recorded by the originating session): e2e lost an inserted node on a cold .vite cache; adding the worker to optimizeDeps.entries fixed it"
last_verified: 2026-12-07
related: [testing-flaky-diagnosing-flaky-tests, frontend-performance-bundle-and-assets]
---

# Vite's Dependency Scan Skips Web Worker Entries

## When this applies

A Vite dev server runs an app that starts a Web Worker with
`new Worker(new URL('./x.worker.ts', import.meta.url))`, and the worker imports
npm packages the main app does not (typescript, prettier, pixelmatch). Symptoms:
the page reloads the first time the worker starts, unsaved state vanishes, and
an e2e test fails only on a cold cache (CI, a fresh clone).

## Do this

Vite's startup scan crawls from the HTML entries and does not follow
`new Worker(new URL(...))`. A worker-only package is found when the worker
first loads; Vite re-optimizes and does a full page reload. Make the scan see
those packages before the page opens:

| Option | Do |
|--------|----|
| List the packages (Vite's own hint) | `optimizeDeps: { include: ['typescript', 'prettier'] }` — name every package only the worker imports |
| Add the worker as a scan entry | `optimizeDeps: { entries: ['index.html', 'src/**/*.worker.ts'] }` — keep `index.html` in the list: setting `entries` replaces the default HTML crawl |

Prove it on a cold cache:

1. Delete `node_modules/.vite` (in the app package of a monorepo).
2. Start the dev server and open the feature that starts the worker.
3. Check the dev log shows no optimizer reload line, and
   `node_modules/.vite/deps` already holds the worker's packages.
4. Run the e2e from that cold cache.

## Edge cases

| Case | Then |
|------|------|
| Searching the log for the reload | Vite 8.1.1 changed the wording: older `new dependencies optimized: X`, newer `dependency optimized: X` / `dependencies optimized: X`. Match both |
| `optimizeDeps.entries` already set to something else | Add the worker glob to the existing list; do not replace it |
| Production build | Unaffected — the dependency optimizer runs only in dev |
| The test passes locally and fails in CI only | Local runs reuse a warm `.vite` cache; reproduce with step 1 before changing timeouts |

## Instead of

| If you are about to | Do this instead | Why |
|---------------------|-----------------|-----|
| Raise timeouts or add retries to an e2e that loses state the first time a worker starts | Pre-bundle the worker's packages (`include` or `entries`) and prove it on a cold cache | The failure is a full page reload, not slowness; waiting longer still loses the state |

## Sources

- https://vite.dev/config/dep-optimization-options.html — `optimizeDeps.entries`: by default Vite crawls all `.html` files; custom entries are globs relative to the project root and "will overwrite default entries inference"; the optimizer is dev-only
- https://github.com/pwrdrvr/PwrGit/pull/399 — a package imported only from a `new Worker(new URL(...))` file was first seen when the worker loaded; the log showed `new dependencies optimized: pixelmatch` then a reload; fixed with `optimizeDeps.include`
- https://github.com/vitejs/vite/commit/092cb3b4247a06ba176c094a9a743d335adc6574 — optimizer message rewording (`dependency optimized` / `dependencies optimized`) with the hint to add them to `optimizeDeps.include` to avoid a full reload during cold start
- Field case 2026-12 (web canvas editor, Vite dev server, Playwright; recorded by the originating session): after deleting `apps/editor/node_modules/.vite` a code-view e2e failed (an inserted node disappeared). With the worker file added to `optimizeDeps.entries` beside `index.html`, a second cold-cache run passed 4/4 and the deps folder already held typescript and prettier. The `entries` form is field-tested; the `include` form is the documented one
