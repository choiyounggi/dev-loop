---
id: backend-node-async-stream-pipeline-source-error-translation
domain: backend
category: async
applies_to: [nodejs, typescript]
confidence: verified
sources:
  - https://nodejs.org/api/stream.html
  - https://coverage.nodejs.org/coverage-6638f09fe1c66f51/lib/internal/streams/pipeline.js.html
  - https://github.com/nodejs/node/commit/0a00552122
  - https://github.com/nodejs/node/pull/62113
last_verified: 2026-12-21
related: [backend-node-async-promise-error-handling, backend-common-errors-exception-handling]
---

# Translating a Source-Stream Error Inside a `stream/promises` Pipeline

## When this applies

You run `await pipeline(source, async function* (src) { … }, dest)` from
`node:stream/promises` and want a failure of the **source** stream (a corrupt zip,
a broken file read, a decompression error) to surface as your own error type —
and you tried a `try/catch` around the generator's `for await (const chunk of src)`.

## Do this

1. Mark which stream failed, outside the generator:
   `let readFailed = false; source.once('error', () => { readFailed = true; });`
   Attach it before calling `pipeline`.
2. Wrap the whole `await pipeline(...)` in a `try/catch`, and translate there:
   `catch (err) { throw readFailed ? new MyReadError({ cause: err }) : err; }`.
   Keep the original error as `cause`
   ([backend-common-errors-exception-handling] wrapping rule).
3. Keep the generator's `try/catch` only for errors the generator itself raises
   while transforming a chunk it already received.
4. Write the test against a real failing source (a truncated or corrupt input), and
   assert the rejected error's type with `instanceof`, not only its message.

| Failure origin | Where to translate |
|----------------|--------------------|
| Source (read) stream emits `error` | Outer `catch` around `await pipeline`, keyed on the `readFailed` mark |
| Your transform/generator code throws | Inside the generator, or the outer `catch` — both reach the caller, because that error is the first one pipeline sees |
| Destination (write) stream emits `error` | Outer `catch`; no mark set, so it passes through or gets its own mark |

## Why the in-generator catch does not work

`pipeline` keeps the **first** error it records and destroys every stream with it
(`finishImpl` in `lib/internal/streams/pipeline.js`: `if (err && (!error ||
error.code === 'ERR_STREAM_PREMATURE_CLOSE')) error = err;`). A source `error` is
recorded through the source's end-of-stream watcher before the generator's
`for await` loop gets to rethrow, so the promise rejects with the original error.
A different error thrown later from the generator's `catch` is discarded. Only a
premature-close error (and, after nodejs/node PR #62113, an `AbortError`) can be
replaced by a later one.

## Edge cases

| Case | Then |
|------|------|
| The source is created inside the generator (not passed to `pipeline`) | Its errors are thrown into the generator as ordinary exceptions, so translating there works; the rule above is for streams passed as pipeline stages |
| Several input streams (merged or concatenated) | One mark per stream, or store the failing stream's name instead of a boolean |
| `AbortSignal` passed to `pipeline` | An abort rejects with `AbortError`; check `err.name === 'AbortError'` before the `readFailed` test so a cancel is not reported as a read failure |

## Instead of

| If you are about to | Do this instead | Why |
|---------------------|-----------------|-----|
| Wrap `for await (const c of src)` in `try/catch` to re-type a read error | Mark the source with `once('error')` and translate in a `catch` around `await pipeline` | pipeline has already settled with the original error; the generator's rethrow is dropped |
| Set `autoDestroy: false` or swap to `.pipe()` to keep control of the error | Keep `pipeline` and translate outside it | `.pipe()` does not destroy the other streams on error, which leaks file handles |

## Sources

- https://nodejs.org/api/stream.html — `stream.pipeline()` forwards errors, calls `destroy(err)` on all streams except those already ended/finished, and accepts async generators as stages
- https://coverage.nodejs.org/coverage-6638f09fe1c66f51/lib/internal/streams/pipeline.js.html — `finishImpl` keeps the first error unless it is `ERR_STREAM_PREMATURE_CLOSE`
- https://github.com/nodejs/node/commit/0a00552122 — introduced the premature-close override in `finishImpl`
- https://github.com/nodejs/node/pull/62113 — extends the override to `AbortError`
- Field reproduction (2026-12-18): a generator-level `catch` translating a zip inflate error failed with `expected Error: invalid block type to be an instance of ZipRejected`; the outer `catch` + error mark passed
