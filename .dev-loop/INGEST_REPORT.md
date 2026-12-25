# Knowledge flush — 1 insight

Claimed 8 queue rows. 1 ingested as a new page. 7 released back to `pending`: 6 overlap open `knowledge/*` PRs, and 1 could not be read in this headless run.

## Verified best-practice

**`e763325f5bcc9e11`: when rewriting import specifiers from `ts.preProcessFile(...).importedFiles`, `pos` is the opening quote and `end` is `pos + fileName.length` (decoded length), so cut `[pos + 1, pos + 1 + fileName.length)` and replace only after checking that slice equals `fileName` and the quotes match** → `verified`.

- Claim: `text.slice(pos, end)` keeps the opening quote and drops the last letter (`'@/type`). With an escape (`'\x40/c'`), the decoded name is shorter than the source text, so splicing by `fileName.length` corrupts the file.
- Sources:
  - https://fossies.org/linux/TypeScript/src/services/preProcess.ts — `getFileReference()`: `fileName = scanner.getTokenValue()`, `pos = scanner.getTokenStart()`, `end: pos + fileName.length` (TypeScript 5.2.2 copy).
  - https://github.com/microsoft/TypeScript/wiki/Codebase-Compiler-Scanner — token text is the raw source; token value is the literal's value without its quotes.
  - https://github.com/microsoft/TypeScript/commit/cfdef9de7235ff9eb80b99be86850a65899d7f81 — a test expects `{ fileName: "./foo", pos: 17, end: 22 }` (`end - pos` = unquoted length).
  - https://github.com/microsoft/TypeScript/commit/d90795e799ca8e41aabd6d0852abb585138200ef — TypeScript switched private identifiers to token value because token text can contain escapes.
  - https://github.com/microsoft/TypeScript/issues/47597 — imports inside comments reported by `preProcessFile` (added as an edge row).
- How verified: WebSearch over the TypeScript source and wiki. The source formula matches both of the session's measurements: `import a from '@/types'` gave `{pos:14,end:21}` (14 = index of the quote) and `slice` = `'@/type`; `'\x40/c'` gave `fileName: "@/c"` and `slice` = `'\x4`.
- Caveat for the reviewer: the source copy read is TypeScript 5.2.2. WebFetch was not permitted in this run, so the current `main` branch file was not read directly; the session reproduction ran on the project's current TypeScript and matched.
- Confidence: verified.

## Existing-layer check

Pages read: backend-node-language-string-replace-replacement-patterns

- Also read the routing indexes `wiki/backend/node/index.md` and `wiki/backend/index.md` (first 40 lines).
- `wiki_search` on the trigger ("rewrite import specifier in place using TypeScript preProcessFile importedFiles pos end offsets codemod", k=8) returned:
  - `platforms-toolchains-tsx-top-level-await-without-type-module` (0.78)
  - `testing-mocking-proving-no-file-was-written`
  - `backend-common-change-impact-compiler-as-call-site-inventory`
  - `backend-node-runtime-import-cycle-under-decorator-di`

  None covers `preProcessFile` offsets or import-specifier rewriting.
- No page covers this trigger, so it is a new page; nothing merged. No conflicts.
- `related:` links:
  - Both ways with `backend-node-language-string-replace-replacement-patterns` (the other codemod splicing page in the same category).
  - One way to `backend-common-change-impact-compiler-as-call-site-inventory` (id taken from the `wiki_search` hit; page not opened).

## Open-PR check

`gh pr list --repo choiyounggi/dev-loop --state open --search "head:knowledge/"` returned 30 open heads (#306–#353). This headless run has no git access, so overlap was judged from PR titles, each PR's changed-file list (`gh pr list --json files`), and the PR bodies of #350, #351 and #353, which name the earlier verdicts for the same queue hashes.

| Candidate | Overlapping open PR | Verdict |
|-----------|--------------------|---------|
| `e763325f5bcc9e11` `preProcessFile` pos/end | none by trigger. #348 adds `backend/node/language/user-type-text-in-typescript-codegen.md` (rebuilding a user-supplied type with `ts.factory`), a different trigger in the same folder. #348 and #353 also edit `backend/node/index.md`, so a text-level merge conflict in that index is possible | new — ingested |
| `945a3f230f7ae585` rerun a 0-finding UI gate with a known-bad selector | #340 edits `frontend/design/rendered-ui-gate-for-agent-built-screens.md`, the page this would extend | drop-pending — claim **released** |
| `b6792683bc2e06b5` Shadow DOM in a UI gate | #340 (named in the #350/#351/#353 reports) | drop-pending — claim **released** |
| `30bb5a92a21ddfb9` UI-gate baseline via a sibling page | #340 | drop-pending — claim **released** |
| `b5863e2d758c98fb` gateway + leftover OAuth login | #328, #298 | drop-pending — claim **released** |
| `ea0395bace6acb63` re-measure gate timeout | #330 | drop-pending — claim **released** |
| `3854abb03a001de5` idle-gap latency on Apple Silicon | #335 | drop-pending — claim **released** |
| `f97f1f140f24f3ce` unknown | not judged: its queue file was not found (this run cannot list `~/.dev-loop/queue`; session ids tried from `history.jsonl` did not match) | not handled — claim **released** |

The topics of the five rows this run did not open come from the #350/#351 reports. All overlapping PRs (#298, #328, #330, #335, #340) are still open.

## Routing decision

| Insight | Target | Action |
|---------|--------|--------|
| `e763325f5bcc9e11` | `backend/node/language/import-specifier-offsets-from-preprocessfile.md` | new page |

- Layer test: the directive names only TypeScript compiler-API behaviour, so it is general. The project path stays out; the field evidence names only the inputs and outputs.
- Category: `language` already holds the other codemod splicing page (`string-replace-replacement-patterns`). No new category.
- Plumbing:
  - `wiki/backend/node/index.md` has a new row under `language`.
  - `log.md` has a new ingest line.
  - `wiki/backend/index.md` was not changed: its node line already routes "writing/reviewing Node.js/TypeScript backend code" there, and #352/#353 edit that file.

## Local-layer candidates

none — the ingested candidate is general TypeScript compiler-API behaviour.
