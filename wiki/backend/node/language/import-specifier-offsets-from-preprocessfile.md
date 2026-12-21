---
id: backend-node-language-import-specifier-offsets-from-preprocessfile
domain: backend
category: language
applies_to: [node, typescript]
confidence: verified
sources:
  - https://fossies.org/linux/TypeScript/src/services/preProcess.ts
  - https://github.com/microsoft/TypeScript/wiki/Codebase-Compiler-Scanner
  - https://github.com/microsoft/TypeScript/commit/cfdef9de7235ff9eb80b99be86850a65899d7f81
  - https://github.com/microsoft/TypeScript/commit/d90795e799ca8e41aabd6d0852abb585138200ef
  - https://github.com/microsoft/TypeScript/issues/47597
last_verified: 2026-12-21
related: [backend-node-language-string-replace-replacement-patterns, backend-common-change-impact-compiler-as-call-site-inventory]
---

# Rewriting Import Specifiers With `ts.preProcessFile` Offsets

## When this applies

A TypeScript/JavaScript script (a codemod, a path-alias rewriter, a bundler or
pack step) calls `ts.preProcessFile(text, true, true)` and uses each
`importedFiles[i]` entry's `pos`/`end` to cut out or replace the module
specifier in the original source text.

## Do this

1. **Treat `pos` as the opening quote, not the first letter of the name.**
   `pos` is the scanner's token start for the string literal token, and the
   token includes its quotes.
2. **Treat `end` as `pos + fileName.length`, not as the token end.**
   `fileName` is the scanner's *token value*: quotes removed and escape
   sequences decoded. So `end` lands one character before the closing quote,
   and it is only a source offset when the specifier has no escapes.
3. **Cut the specifier body as `[pos + 1, pos + 1 + fileName.length)`.**
4. **Check before you replace.** Replace only when all three hold:
   - `text.slice(pos + 1, pos + 1 + fileName.length) === fileName`
   - `text[pos]` is `'` or `"`
   - `text[pos + 1 + fileName.length] === text[pos]`
   If any check fails (an escaped specifier such as `'\x40/c'`), skip the
   rewrite and report the file, or re-parse it with `ts.createSourceFile` and
   use the `StringLiteral` node's `getStart()`/`getEnd()`.
5. **Apply the edits from the last offset to the first**, so earlier offsets
   stay valid while you splice.

## Edge cases

| Case | Then |
|------|------|
| `import a from '@/types'` | `{ pos: 14, end: 21 }`; `text.slice(pos, end)` is `'@/type` (opening quote kept, last letter lost). The body is `slice(15, 22)` |
| An escape in the specifier (`'\x40/c'`) | `fileName` is `@/c` (3 characters) but the source body is 6; `slice(pos, end)` is `'\x4`. Step 4's check fails: do not splice by `fileName.length` |
| An `import` inside a comment after a template literal type | Older `preProcessFile` versions reported it as a real import (TypeScript issue #47597). Step 4's check still holds, so it may be rewritten: if comments must stay untouched, use `ts.createSourceFile` instead |
| You need the exact source characters, quotes included | Use a full parse (`ts.createSourceFile`) and the node's `getText()`; the scanner's token text is raw, its token value is cooked |
| Several imports in one file | Splice from the highest `pos` down (step 5) |

## Instead of

| If you are about to | Do this instead | Why |
|---------------------|-----------------|-----|
| `text.slice(f.pos, f.end)` to read the specifier | `text.slice(f.pos + 1, f.pos + 1 + f.fileName.length)` plus step 4's check | `pos` is the quote and `end` counts decoded characters, so the slice keeps a quote and drops a letter |
| Replace the range `[pos, end)` with a new quoted name | Replace `[pos + 1, pos + 1 + fileName.length)` with the new unquoted name, after the check | The old range leaves the original last letter and closing quote behind |
| Assume `fileName.length` equals the source length | Compare the source slice with `fileName` first | Escapes make the decoded value shorter than the source text |

## Sources

- https://fossies.org/linux/TypeScript/src/services/preProcess.ts — TypeScript 5.2.2 `preProcess.ts`: `getFileReference()` reads `fileName = scanner.getTokenValue()` and `pos = scanner.getTokenStart()` and returns `{ fileName, pos, end: pos + fileName.length }`; `recordModuleName()` pushes that into `importedFiles`
- https://github.com/microsoft/TypeScript/wiki/Codebase-Compiler-Scanner — `getTokenText` is the source text between token start and end; `getTokenValue` is the token's value, and for a string literal "the `"` or `'` are not included"
- https://github.com/microsoft/TypeScript/commit/cfdef9de7235ff9eb80b99be86850a65899d7f81 — a `preProcessFile` test expecting `{ fileName: "./foo", pos: 17, end: 22 }` (`end - pos` = 5 = the unquoted name length)
- https://github.com/microsoft/TypeScript/commit/d90795e799ca8e41aabd6d0852abb585138200ef — TypeScript itself switched private identifiers from token text to token value because token text can contain escapes, showing the two differ when escapes are present
- https://github.com/microsoft/TypeScript/issues/47597 — `preProcessFile` reported imports inside comments after a template literal type
- Field evidence 2026-12-21 (TypeScript pack-registration service, run in the session): `import a from '@/types'` gave `{pos:14,end:21}` and `slice(pos, end)` = `'@/type`; `'\x40/c'` gave `fileName: "@/c"` and `slice(pos, end)` = `'\x4`
