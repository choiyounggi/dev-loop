---
id: platforms-toolchains-vite-process-lock-between-concurrent-checks
domain: platforms
category: toolchains
applies_to: [vite, playwright, node]
confidence: verified
sources:
  - https://vite.dev/guide/cli
  - https://vite.dev/blog/announcing-vite8-4
  - https://github.com/vitejs/vite/pull/23624
  - https://github.com/vitejs/vite/issues/24417
  - https://github.com/reddoorla/reddoor-maintenance/issues/2312
  - https://github.com/Pasta-Devs/Marinara-Engine/pull/9894
  - https://github.com/baracel-dev/ktda-bo-admin/pull/10
  - "Field case 2026-12-22 (Vite 8.4.1, a Playwright e2e suite and a fixture-build check in one package)"
last_verified: 2026-12-23
related: [platforms-processes-signalling-a-remembered-pid, testing-flaky-e2e-failures-moving-under-host-cpu-contention, platforms-toolchains-flag-availability-at-the-execution-site]
---

# Two Checks That Each Start Vite in the Same Package (Vite 8.4+ Process Lock)

## When this applies

You run two checks at the same time to save time (a Playwright e2e suite and a
fixture or build check, two Playwright configs, a suite beside your own
`vite dev`), and each one starts the Vite CLI in the same package. Or a check
exits with `Found another Vite dev process for this project at
http://localhost:<port>/` although the two servers use different ports.

## Do this

1. **Compare what the lock compares, not the ports.** From Vite 8.4 the CLI
   refuses a second live process when all four of these match: command (`dev`,
   `build`, `preview`), project root, config file, mode. The port and host are
   not part of the comparison.
2. **Pick by what the two checks need:**

| Case | Do |
|------|----|
| All four match and the checks can wait for each other | Run them one after the other in the gate command (`pnpm e2e && pnpm verify:fixtures`) |
| All four match and both servers must be up together | Give each server its own `cacheDir`, read from an environment variable in `vite.config`, so each has its own lock directory and its own pre-bundled dependencies |
| Both must be up and the config cannot change | Start the second one with `--bypass-lock` and a fixed port (`--port <n> --strictPort`); the two still share one dependency cache |
| Any of the four differs (a `build` beside a `dev`, a different `--mode`) | The lock lets both run; still check that they do not write the same `outDir` or cache |

3. **Read the red run as "never started", not as failing tests.** The second
   check exits before any test runs. Re-run it alone and report that run's own
   summary line.

## Edge cases

| Case | Then |
|------|------|
| The message appears and you started only one check | A leftover server holds the lock. The message prints its URL and PID; confirm that process is yours before stopping it — [platforms-processes-signalling-a-remembered-pid] |
| Windows, and the printed PID belongs to a system process such as `svchost.exe` | Stale lock whose PID was reused (vitejs/vite#24417, reported on 8.4.1). Confirm no Vite process is running, then delete the files in `<cacheDir>/lock` (`node_modules/.vite/lock` by default) |
| The same script also runs on Vite 8.3 or older | `--bypass-lock` is an unknown option there and the CLI fails; add the flag together with the upgrade — [platforms-toolchains-flag-availability-at-the-execution-site] |
| Two servers share one `cacheDir` (Vite before 8.4, or `--bypass-lock`) and the page fails with `504 (Outdated Optimize Dep)` | One server rebuilt the other's pre-bundled dependencies. Give each its own `cacheDir` |
| The server is started from code (`createServer()`), not the CLI | Downstream projects report the lock is CLI-only; the Vite docs pages checked do not state it, so test it on your version |

## Instead of

| If you are about to | Do this instead | Why |
|---------------------|-----------------|-----|
| Give the two checks different ports and run them in parallel | Run them in sequence, or separate their `cacheDir` | The lock ignores the port |
| Add `--bypass-lock` to every server command | Use it only where two servers must overlap | The lock also catches a forgotten server that would serve old code to your check |

## Sources

- https://vite.dev/guide/cli — "Process locks" section: duplicate detection for dev, build and preview; command, root, config file and mode must match and the owner must be alive; files under `<cacheDir>/lock`; `--bypass-lock` in the options tables
- https://vite.dev/blog/announcing-vite8-4 — introduces the check, with the message "Found another Vite dev process for this project at http://localhost:5173/ (PID 12345)."
- https://github.com/vitejs/vite/pull/23624 — the change itself, "feat: show running process for the same project"
- https://github.com/vitejs/vite/issues/24417 — stale lock on Windows after PID reuse
- https://github.com/reddoorla/reddoor-maintenance/issues/2312 — a downstream project hit by it: a different port does not help; `--bypass-lock` is an unknown option on 8.3.x
- https://github.com/Pasta-Devs/Marinara-Engine/pull/9894 — a separate cache per e2e server as the fix
- https://github.com/baracel-dev/ktda-bo-admin/pull/10 — test servers sharing the default cache broke a running dev session; fixed with a `cacheDir` read from an environment variable
- Field case 2026-12-22 (Vite 8.4.1): a Playwright e2e suite and a fixture-build check started together on different ports; the e2e run exited 1 with "Found another Vite dev process for this project at http://localhost:5274/". Run alone, it passed 66 tests
