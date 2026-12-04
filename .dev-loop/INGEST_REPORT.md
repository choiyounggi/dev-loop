# Knowledge flush — 1 insight(s)

Headless autoflush run. 6 queue rows were claimed; 1 was ingested, 5 were released back to `pending` (not retired) — see Open-PR check and Routing decision.

## Verified best-practice

**33e8b406437559f1 — user-supplied type text in TypeScript compiler-API codegen** (confidence: verified for the mechanisms, directive field-tested)

Claim: to put a user-written type string into generated TypeScript, check its syntax with `ts.transpileModule(..., { reportDiagnostics: true })`, rebuild an allow-listed set of node kinds with `ts.factory`, and print only the rebuilt node.

Sources checked:
- https://github.com/microsoft/TypeScript/blob/main/src/services/transpile.ts — `reportDiagnostics` adds syntactic + options diagnostics only; emit diagnostics always; no semantic diagnostics.
- https://github.com/kulshekhar/ts-jest/issues/507 — without the flag, invalid syntax is silently turned into valid JS; with it, the syntax diagnostic is returned.
- https://github.com/microsoft/TypeScript/issues/35355 — printing a parsed node against a different source file gives wrong/empty literal text (`let a = ;`); fix is passing the node's own source file.
- https://github.com/angular/angular/pull/42761 — same effect after moving nodes between files; fixed by cloning literals as synthesized nodes.

Added during verification: a syntax check alone does not stop `void; import x from "y"` (it parses as two statements with no error), so the page also requires exactly one `TypeAliasDeclaration` in the wrapper. `transpileModule` never reports unknown type names, stated as an edge case. One unverified detail (the exact diagnostic for empty input) was removed instead of asserted.

## Existing-layer check

Routed via `wiki/backend/index.md` → `wiki/backend/node/index.md` (language category). `wiki_search` for codegen / string-interpolation-into-source / compiler-API topics found no page covering TypeScript compiler-API codegen. Closest pages: string splicing with `replace` (Node) and config values written into generated Java source (infrastructure) — same family ("text you did not write becomes source"), different mechanism, so no merge; both added to `related:`. No conflicting directive found.

Pages read: backend-node-language-string-replace-replacement-patterns, infrastructure-config-config-values-emitted-as-source-text

Created: `wiki/backend/node/language/user-type-text-in-typescript-codegen.md`. Updated: `wiki/backend/node/index.md` (load-when row), `log.md`.

## Open-PR check

`gh pr list --repo choiyounggi/dev-loop --state open --search "head:knowledge/"` returned 31 open knowledge/* PRs (#293–#347). This headless run cannot diff branch content, so it judged overlap from each PR's title and changed `wiki/` paths (`--json files`).

| Candidate | Overlapping open PR | Verdict |
|-----------|---------------------|---------|
| 33e8b406437559f1 (TS compiler-API codegen, backend/node) | none — no open PR touches `wiki/backend/node/` or codegen; #346 edits CSS generator guidance in `frontend/design/responsive-layout.md`, a different subject | new → ingested |
| b6792683bc2e06b5 (a11y/contrast gate script must descend into shadow DOM) | #340 edits `wiki/frontend/design/rendered-ui-gate-for-agent-built-screens.md`, the page this would merge into | pending duplicate → claim released |
| 30bb5a92a21ddfb9 (rendered-UI gate red before the change: diff findings against a sibling baseline page) | #340 (same rendered-UI-gate page) | pending duplicate → claim released |

## Routing decision

- 33e8b406437559f1 → `backend/node/language/user-type-text-in-typescript-codegen` (new page). The `language` category already holds "a JS/TS script inserts text it did not write" (`string-replace-replacement-patterns`); this is the compiler-API version of that situation, so no new category.
- b6792683bc2e06b5, 30bb5a92a21ddfb9 → would target `frontend/design/rendered-ui-gate-for-agent-built-screens`; released for a later run after #340 merges or closes.
- b5863e2d758c98fb, ea0395bace6acb63, 3854abb03a001de5 → not processed. This run's permissions do not allow listing `~/.dev-loop/queue/`, and their session files could not be found by probing known session ids, so their content was never read. Claims released unchanged so a manual `/dev-loop:knowledge-flush` run can pick them up.

## Local-layer candidates

none
