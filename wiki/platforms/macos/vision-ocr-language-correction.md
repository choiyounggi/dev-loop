---
id: platforms-macos-vision-ocr-language-correction
domain: platforms
category: macos
applies_to: [macos, ios, swift, apple-vision]
confidence: field-tested
sources:
  - https://developer.apple.com/documentation/vision/vnrecognizetextrequest/useslanguagecorrection
  - https://developer.apple.com/documentation/vision/vnrecognizetextrequest
  - https://developer.apple.com/forums/thread/129717
  - https://developer.apple.com/forums/thread/121048
last_verified: 2026-11-30
related: [qa-environments-offscreen-render-capture-without-screen-recording, platforms-environment-unicode-text-matching, testing-quality-tests-that-cannot-fail]
---

# Vision OCR Language Correction Rewriting Symbols and Dropping Lines

## When this applies

Code runs Apple Vision text recognition (`VNRecognizeTextRequest`, or the
Swift `RecognizeTextRequest`) on screen or document images whose text holds
non-dictionary tokens that must survive exactly: circled choice marks
(①②③④), codes, identifiers, phone or part numbers. Also when OCR output is
missing one of those marks, or a whole line, on some layouts only.

## Do this

1. **Set `usesLanguageCorrection = false` when exact tokens matter.** Apple's
   page says that with the flag `true` "Vision applies language correction
   during the recognition process", and that turning it off "returns the raw
   recognition results". Language correction rewrites the raw string toward
   dictionary words, so a token that is not a word can be changed or removed.
2. **Pin the languages instead of relying on correction.** Set
   `recognitionLanguages` (for example `["ko-KR", "en-US"]`) with
   `recognitionLevel = .accurate`; this keeps per-language recognition while
   the output stays raw.
3. **Test with a multi-line image, not a single line.** Draw the image
   in-process (CoreGraphics + `NSString.draw`) with the symbol line placed
   between ordinary text lines (a header, a question line above, another
   question below), run real Vision OCR on it, and assert every symbol is
   present.
4. **Watch the regression test fail once.** Flip the flag back to `true`,
   confirm the multi-line test goes red, then restore it.

| Case | Do |
|------|----|
| Output must keep symbols, codes, identifiers or numbers verbatim | `usesLanguageCorrection = false`, pinned `recognitionLanguages`, `.accurate` |
| Output is prose that a later step reads for meaning only (summaries, search) | Keep correction on when an A/B run on your own images shows fewer word errors with it on |
| A second step (an LLM, a parser) post-processes the OCR text | Keep correction off and let that step fix line breaks; it cannot restore a mark Vision removed |

## Edge cases

| Case | Then |
|------|------|
| A single-line test image of the choice marks passes with correction on | Expected: the loss was seen only when the symbol line sat among other text lines. Keep the multi-line fixture as the regression test |
| Correction is off and a mark is still missing | Check the rendered font size and image scale before blaming the flag; raise the drawn font to 30 pt or larger in the fixture |
| Accented letters (umlauts) are missing on old OS releases | Forum reports from before macOS 11 / iOS 14 needed `.fast` plus correction off; on current releases set `recognitionLanguages` to the target language with `.accurate` first |
| `customWords` is set to protect the tokens | `customWords` supplements the recognized languages at word recognition; it does not stop correction from changing other tokens, so keep correction off as well |

## Instead of

| If you are about to | Do this instead | Why |
|---------------------|-----------------|-----|
| Keep the tutorial default `usesLanguageCorrection = true` for screens with choice marks or codes | Turn it off and pin `recognitionLanguages` | Correction maps non-word glyphs toward dictionary text and silently removes them |
| Prove the setting with a one-line image of the symbols | Use a multi-line layout that matches the real screen | The one-line image passed with correction on in the field case, so it cannot fail |

## Sources

- https://developer.apple.com/documentation/vision/vnrecognizetextrequest/useslanguagecorrection — "When this value is `true`, Vision applies language correction during the recognition process. Disabling this property returns the raw recognition results, which provides performance benefits but less accurate results." No default value is stated on the page.
- https://developer.apple.com/documentation/vision/vnrecognizetextrequest — `recognitionLanguages` ("An array of languages to detect, in priority order") and `customWords` ("An array of strings to supplement the recognized languages at the word-recognition stage").
- https://developer.apple.com/forums/thread/129717 and https://developer.apple.com/forums/thread/121048 — developers reported umlauts recognized only with `.fast` and `usesLanguageCorrection = false`; a later reply notes more languages arrived in iOS 14 / macOS Big Sur.
- Field evidence 2026-11-30 (macOS 26, Swift, `.accurate`, languages `ko-KR` + `en-US`): on an in-process image with a header, a Korean question line, the line "① 2   ② 9   ③ 5   ④ 7", a second question and a footer, correction on returned "①2 9③5 ④7" (② missing) or dropped the choice line; correction off returned all four marks. The multi-line regression test failed with correction on and passed with it off; a one-line image of the choice marks did not reproduce the loss.
