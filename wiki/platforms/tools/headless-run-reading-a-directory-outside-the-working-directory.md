---
id: platforms-tools-headless-run-reading-a-directory-outside-the-working-directory
domain: platforms
category: tools
applies_to: [claude-code, headless, agent-harness]
confidence: verified
sources:
  - https://code.claude.com/docs/en/permissions
last_verified: 2026-12-07
related: [platforms-tools-agent-permission-classifier-denials, platforms-processes-spawning-an-agent-cli-from-a-server, platforms-processes-non-interactive-cli-invocation]
---

# A Headless Claude Code Run That Must Read a Directory Outside Its Working Directory

## When this applies

A headless `claude -p` job (a Stop-hook spawn, cron, CI) must find and process
files in a directory outside the directory it was started in — a queue, a log
folder, `~/.<tool>/` — and does not know the file names in advance. Inside the
run, Bash `ls`/`cat`/`grep`/`find`/`wc` on that path fail with
"… may only … in the allowed working directories", other commands need approval
that nobody can give, while Read on an exact absolute path still works.

## Do this

1. **Grant the directory at launch (the launcher's job).** Pass
   `--add-dir <dir>` to the `claude -p` call, or list the directory under
   `permissions.additionalDirectories` in the settings that run loads. Files
   there then follow the working-directory rules: readable without prompts, and
   read-only Bash commands work on them.
2. **When the launcher must keep the run narrower**, hand the run its inputs
   instead: put the file names (or the rows themselves) in the prompt, or
   allow one fixed helper command that prints them (an exact
   `Bash(node /abs/path/helper.js list)` rule).
3. **Inside a run that is already blocked**, read by exact path: a bare `Read`
   allow rule pre-approves reads outside the working directories. Derive
   candidate names from a readable index that stores the same key (a JSONL
   whose `sessionId` names `<sessionId>.jsonl`) and probe each path; an
   "exists but empty" warning still proves the file exists.
4. **Report what stayed unreachable** — list the ids you could not open
   instead of treating them as absent.

## Edge cases

| Case | Then |
|------|------|
| You delegate the search to a subagent (Explore, general-purpose) | It runs under the same working directories and fails the same way; fix the launch instead |
| `permissions.blockReadsOutsideWorkingDirectories` is `true` | Read refuses outside paths too; adding the directory as a working directory is the documented way through |
| The directory holds a `.claude/` folder you do not want loaded | Use the `permissions.additionalDirectories` settings key: it grants file access only, while `--add-dir` also loads that directory's skills, commands and subagents |
| A claim/lock tool already on the allow list prints only ids | Add a subcommand to it that prints the path and line of each claimed id, and allow that exact command |

## Instead of

| If you are about to | Do this instead | Why |
|---------------------|-----------------|-----|
| Conclude the queue is empty or unprocessable because `ls` was blocked | Probe exact paths with Read (step 3) and report the gap (step 4) | Listing and reading are checked separately; a blocked listing is not an empty directory |
| Build the job on a shell trick that happens to print names past the path check (a glob expanded inside an allowed command) | Pass `--add-dir` from the launcher (step 1) | The working-directory check is the harness's boundary; an undocumented gap in it can close in any release |

## Sources

- https://code.claude.com/docs/en/permissions — "Working directories": access starts at the launch directory and extends with `--add-dir <path>`, `/add-dir`, or `additionalDirectories`; files there "follow the same permission rules as the original working directory"; "Read-only commands" (`ls`, `cat`, `grep`, `find`, `wc`, …) run without a prompt except as `permissions.blockReadsOutsideWorkingDirectories` changes for outside paths; "Allow a file tool outside the working directories": a bare `Read` rule pre-approves outside paths; "Additional directories grant file access, not configuration": `permissions.additionalDirectories` grants file access only, `--add-dir` also loads some `.claude/` configuration
- Field observations, dev-loop auto-flush headless runs (`claude -p` with an explicit `--allowedTools` list including bare `Read`): 2026-12-04, two runs found 3 of 6 and 2 of 6 claimed queue rows by guessing file names from `history.jsonl`; Bash `ls`/`grep`/`wc`/`find`/`cat` on `~/.dev-loop/queue` were blocked with the working-directory message, `node -e` required approval, and an Explore subagent failed the same way. 2026-12-07, a run reached all 9 rows only after it obtained the file names and opened each by exact path
