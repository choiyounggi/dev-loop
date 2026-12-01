---
id: platforms-processes-exporting-a-document-through-a-scripted-mac-app
domain: platforms
category: processes
applies_to: [macos]
confidence: field-tested
sources:
  - https://github.com/rohitvyas524/Switchel/issues/1
  - https://github.com/Lynsay/MacOS-Automator-Presentation-Converter/blob/main/PowerPoint-or-Keynote-to-PDF.applescript
  - https://iworkautomation.com/keynote/document-export.html
  - https://developer.apple.com/library/archive/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_error_codes.html
last_verified: 2026-12-01
related: [platforms-processes-non-interactive-cli-invocation, debugging-methodology-silent-registration-failure-in-a-finder-launched-app]
---

# Exporting a Document Through a Scripted Mac App (Keynote PPTX → PDF)

## When this applies

A script, agent, or CI job on macOS drives Keynote (or another sandboxed iWork
app) with `osascript` to open a `.pptx`/`.key` file and export it as PDF, and
`set d to open …` followed by `export d …` fails with `-609` ("Connection is
invalid"), `-1700`, or `-1728`, or Keynote crashes on the `open` event.

## Do this

1. Copy the input to a folder outside `~/Desktop`, `~/Documents` and
   `~/Downloads` before Keynote opens it. Keynote is sandboxed; a path handed
   over by another app inside those protected folders makes the `open` event
   fail (Switchel issue #1).
2. Open the file through Launch Services, wait until Keynote reports the
   document, then export `front document` to a POSIX path and close it:

```sh
open -a Keynote "/abs/in/deck.pptx"
n=0
for i in $(seq 1 60); do
  n=$(osascript -e 'tell application "Keynote" to count of documents')
  [ "$n" -ge 1 ] && break
  sleep 1
done
[ "$n" -ge 1 ] || { echo "Keynote did not open deck.pptx within 60s" >&2; exit 1; }
osascript -e 'tell application "Keynote"' \
  -e 'with timeout of 1200 seconds' \
  -e 'export front document to POSIX file "/abs/out/deck.pdf" as PDF' \
  -e 'end timeout' \
  -e 'close front document saving no' \
  -e 'end tell'
```

3. Check the result yourself: the PDF exists, is non-empty, and its page count
   equals the deck's slide count. A successful `osascript` exit is not proof of
   a complete export.

| Case | Do |
|------|----|
| The `open` inside `tell application "Keynote"` returns a document and its `export` works | Keep it — published converters use `set theDoc to open theFile` / `export theDoc to file … as PDF` |
| That form raises `-609`/`-1700`/`-1728` or crashes Keynote | Switch to the `open -a` + wait + `front document` sequence above |

## Edge cases

| Case | Then |
|------|------|
| Keynote already has other documents open | `front document` may be a different deck; close them first, or check that `name of front document` equals the input file name before exporting |
| A large deck takes longer than the default Apple Event timeout | Wrap the `export` in `with timeout of 1200 seconds` (as iWorkAutomation's export scripts do) |
| The wait loop ends with 0 documents | Keynote did not open the file at all (sandbox/TCC path, damaged file, or an import dialog); stop and report — do not export `front document` |
| The mechanism behind the failing `set d to open …` form is not isolated | The field case did not show which layer broke (sandbox access, the `open` Apple Event handler, or the returned reference); treat the table above as an observed fallback, not a rule about Keynote references |

## Instead of

| If you are about to | Do this instead | Why |
|---------------------|-----------------|-----|
| Retry the same `set d to open …` script after `-609`/`-1728` | Stage the file outside protected folders and use `open -a` + wait + `front document` | The same Apple Event path failed twice in a row in the field case |
| Drive Keynote's File › Export menus through UI scripting | Use Keynote's own `export … as PDF` command | The scripting dictionary command does not depend on menu layout or window focus |

## Sources

- https://github.com/rohitvyas524/Switchel/issues/1 — Keynote 14.5 on macOS 27.0: `set theDoc to open (POSIX file "…/Downloads/….pptx")` then `export theDoc … as PDF` fails with "Connection is invalid. (-609)" (Keynote crashes in `_NSAppleEventManagerGenericHandler`) or "Can't make missing value into type document. (-1700)"; cause given as the sandboxed app not reading TCC-protected folders from a path another app hands it; the fix stages the input outside Downloads (search-result summary 2026-12-01)
- https://github.com/Lynsay/MacOS-Automator-Presentation-Converter/blob/main/PowerPoint-or-Keynote-to-PDF.applescript — lines 17–21 read via `gh api` on 2026-12-01: `set theDoc to open theFile`, `export theDoc to file thePDFPath as PDF`, `close theDoc` (the returned-reference form works in that author's environment)
- https://iworkautomation.com/keynote/document-export.html — `export front document to file … as PDF` inside `with timeout of 1200 seconds` (search-result summary 2026-12-01; page fetch not available in this run)
- https://developer.apple.com/library/archive/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_error_codes.html — lists `-609` "Connection is invalid" (search-result summary 2026-12-01)
- Field case, late November 2026 (macOS, Keynote, a slide deck converted to PDF from an agent session): `set d to open …` + `export d` failed twice with `-609`/`-1728`; `open -a Keynote file.pptx`, waiting until `count of documents` was 1, then `export front document to POSIX file … as PDF` produced the full 17-page PDF
