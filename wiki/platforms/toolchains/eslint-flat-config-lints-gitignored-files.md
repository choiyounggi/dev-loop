---
id: platforms-toolchains-eslint-flat-config-lints-gitignored-files
domain: platforms
category: toolchains
applies_to: [eslint, prettier, javascript, typescript]
confidence: verified
sources:
  - https://eslint.org/docs/latest/use/configure/migration-guide
  - https://eslint.org/docs/latest/use/configure/ignore
  - https://github.com/eslint/eslint/commit/450040bd89b989b3531824c6be45feb5fe3d936b
  - https://www.npmjs.com/package/@eslint/compat
  - https://prettier.io/docs/cli
  - https://prettier.io/blog/2023/07/05/3.0.0.html
last_verified: 2026-12-07
related: [infrastructure-ci-cd-changed-files-only-gates, testing-data-artifact-leakage-from-a-suite]
---

# ESLint Flat Config Lints Files That .gitignore Hides

## When this applies

A repo gate runs `eslint .` (or `pnpm lint`) with a flat config
(`eslint.config.*`) while git-ignored folders hold local files — scratch
scripts under `.claude/tmp/`, `coverage/`, `test-*.js` probes. Lint goes red on
files `git status` does not show, often while `prettier --check` stays green.

## Do this

1. **Read the failing paths before fixing code.** Run `eslint . --format unix`
   and check each path with `git check-ignore -v <path>`; a hit means the error
   comes from a local, ignored file, not from the change under review.
2. **Pick the fix by who owns the config:**

| Situation | Do |
|-----------|----|
| You own the config and ignored files must never be linted | Import `.gitignore`: `import { defineConfig, includeIgnoreFile } from "eslint/config"` then `includeIgnoreFile(path.resolve(import.meta.dirname, ".gitignore"))` (on ESLint versions without that export, the same function from `@eslint/compat`) |
| Only one scratch folder is the problem | Add a global ignores object: `{ ignores: [".claude/tmp/"] }` — an object holding only `ignores` |
| You cannot change the config (someone else's repo, a gate you only run) | Delete each scratch `.js`/`.mjs`/`.cjs` in the same turn that used it, then re-run the gate |

3. **Re-run the exact gate command** and confirm exit 0 with the scratch file
   still present (config fix) or absent (cleanup).

## Edge cases

| Case | Then |
|------|------|
| `prettier --check` passes while `eslint .` fails on the same file | Expected: Prettier 3 reads `./.gitignore` and `./.prettierignore` by default; ESLint flat config reads neither |
| A `--ignore-path` flag was added to the Prettier call | It replaces the defaults instead of adding to them; list `.gitignore` again if it must still apply |
| `includeIgnoreFile` throws `The ignore file location must be an absolute path` | Build the path with `path.resolve(import.meta.dirname, ".gitignore")` or `fileURLToPath(new URL(".gitignore", import.meta.url))`; the function also throws when the file is missing |
| The call sits in a shared config package | `import.meta.url` there resolves inside `node_modules`, where no `.gitignore` ships; resolve from `process.cwd()` or keep the call in each project's root config |
| The scratch file is `.ts` | Flat config lints `.ts` only when a config object's `files` covers it; check the config before assuming the file is safe |

## Instead of

| If you are about to | Do this instead | Why |
|---------------------|-----------------|-----|
| Fix "errors" in a file you never meant to commit | Confirm it is ignored (step 1), then remove it or ignore it in the config | The code under review is unchanged; the red comes from local state |
| Rely on `.gitignore` to keep scratch files out of `eslint .` | Use `includeIgnoreFile` or a global `ignores` entry | Flat config does not load `.gitignore` or `.eslintignore` on its own |

## Sources

- https://eslint.org/docs/latest/use/configure/migration-guide — flat config "doesn't load ignore patterns from .eslintignore files and does not support the --ignore-path flag"; to include `.gitignore` patterns, use `includeIgnoreFile()`; 2026-05-01 update: the `@eslint/compat` version is deprecated in favour of `includeIgnoreFile()` from `@eslint/config-helpers`, re-exported at `eslint/config`
- https://eslint.org/docs/latest/use/configure/ignore — global `ignores` objects and the default ignore patterns
- https://github.com/eslint/eslint/commit/450040bd89b989b3531824c6be45feb5fe3d936b — adds `includeIgnoreFile()` to `eslint/config`
- https://www.npmjs.com/package/@eslint/compat — deprecation notice pointing to `@eslint/config-helpers` / `eslint/config`
- https://prettier.io/docs/cli — `--ignore-path`: "By default, Prettier looks for `./.gitignore` and `./.prettierignore`"; a given `--ignore-path` overrides the default
- https://prettier.io/blog/2023/07/05/3.0.0.html — 3.0 breaking change: files ignored by `.gitignore` are ignored by default
- Field observation 2026-12-07: `.claude/tmp/ui-prep.mjs` (git-ignored) made `pnpm lint` exit 1 with three `'window' is not defined` errors while `format:check` passed; deleting the file gave lint exit 0
