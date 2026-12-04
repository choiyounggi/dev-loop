---
id: backend-node-language-user-type-text-in-typescript-codegen
domain: backend
category: language
applies_to: [node, typescript]
confidence: verified
sources:
  - https://github.com/microsoft/TypeScript/blob/main/src/services/transpile.ts
  - https://github.com/kulshekhar/ts-jest/issues/507
  - https://github.com/microsoft/TypeScript/issues/35355
  - https://github.com/angular/angular/pull/42761
last_verified: 2026-12-04
related: [backend-node-language-string-replace-replacement-patterns, infrastructure-config-config-values-emitted-as-source-text, backend-node-boundaries-runtime-validation]
---

# Putting a User-Supplied Type String Into Generated TypeScript

## When this applies

A code generator writes TypeScript with the compiler API (`ts.factory` +
`ts.createPrinter`) and part of the output is a type written by someone else:
a function signature in a plugin manifest, a field type in a schema, a type
typed into a builder UI. The generator has to place that text inside the file
it emits.

## Do this

1. **Wrap the text in one declaration and check its syntax.** Build
   `type __T = <text>;` and run
   `ts.transpileModule(wrapper, { reportDiagnostics: true })`. Reject the input
   if `diagnostics` is not empty. This is the public way to get parse errors;
   without the flag, broken syntax is turned into valid output silently.
2. **Parse the same wrapper into a tree** with
   `ts.createSourceFile(name, wrapper, ts.ScriptTarget.Latest, true)` and
   require exactly one statement, a `TypeAliasDeclaration` named `__T`. A
   string like `void; import x from "y"` parses with no syntax error — it is
   two statements — so step 1 alone lets it through.
3. **Rebuild the type node from an allow-list of node kinds.** Walk the
   alias's type node. For each kind you support (keyword types, type
   references, unions, arrays, string/number literals, type literals with
   property signatures, function types — whatever your format needs), create a
   new node with `ts.factory`, copying only the parsed text values
   (`identifier.text`, `literal.text`). Reject any other kind and name it in
   the error (`ts.SyntaxKind[node.kind]`).
4. **Print only the rebuilt node** into the output file. Rebuilt nodes carry
   no source positions, so the printer takes their text from the node itself.
5. **Test the reject list**: one test per rejected form (extra statement,
   unsupported kind, syntax error, comment-closing text) plus a round-trip
   test for each supported kind.

| Approach | Result |
|----------|--------|
| Paste the text into a template string | `void; import x from "y"` adds a statement to the generated file |
| Print the parsed node against the output file | Identifier and literal text are read from the wrong file's characters |
| Rebuild allow-listed kinds with `ts.factory` | Only the shapes you listed can appear; comments are dropped |

## Edge cases

| Case | Then |
|------|------|
| The type names something that does not exist (`Foo`) | `transpileModule` reports syntax and option errors only, never type errors. Check names against your own list of known types, or build a real `Program` and read `getSemanticDiagnostics` |
| The text contains a comment, including `*/` | The rebuilt node has no comments, so nothing from the comment reaches the output |
| You must print an original parsed node (no rebuild) | Pass that node's own source file to `printNode` (`node.getSourceFile()`), never the output file |
| Empty or whitespace-only text | Reject it before parsing with its own message, rather than defaulting to `any` or relying on the parser's wording for `type __T = ;` |
| Typical diagnostics to expect | TS1005 "'X' expected", TS1110 "Type expected", TS1128 "Declaration or statement expected" |

## Instead of

| If you are about to | Do this instead | Why |
|---------------------|-----------------|-----|
| Build the output with `` `export type ${name} = ${userType};` `` | Parse, rebuild allow-listed kinds, then print | The text can close the declaration and add statements |
| Call `printer.printNode(hint, parsedNode, outputFile)` | Print a rebuilt node, or pass the node's own source file | The printer reads text for parsed nodes from the source file it is given |
| Trust `transpileModule` output alone | Set `reportDiagnostics: true` and fail on any diagnostic | Without it, syntax errors are not reported |
| Read the internal `parseDiagnostics` of a source file | Use `transpileModule` with `reportDiagnostics` | Same syntax errors through a public API |

## Sources

- https://github.com/microsoft/TypeScript/blob/main/src/services/transpile.ts — with `reportDiagnostics`, `transpileModule` adds `program.getSyntacticDiagnostics(sourceFile)` and `program.getOptionsDiagnostics()`; emit diagnostics are always added; no semantic diagnostics
- https://github.com/kulshekhar/ts-jest/issues/507 — without `reportDiagnostics`, `transpileModule` turns invalid syntax into valid JS silently (`let a = 123 '123';`); with it, the "',' expected." diagnostic comes back; it never returns type-checking errors
- https://github.com/microsoft/TypeScript/issues/35355 — printing a node from one source file while passing another file to the printer gave `let a = ;` instead of `let a = "DDD";`; the maintainer's fix was to pass the node's own source file
- https://github.com/angular/angular/pull/42761 — Angular hit the same effect after moving nodes between files (the span pointed at unrelated text) and fixed it by cloning literal nodes as synthesized nodes so the printer reads text from the node
- Field evidence 2026-12-03 (visual web builder, manifest signature codegen): a probe showed `transpileModule` reporting 1005/1110/1128 for broken signatures, the same codes as the internal `parseDiagnostics`; the generator's test file covers 13 rejected forms
