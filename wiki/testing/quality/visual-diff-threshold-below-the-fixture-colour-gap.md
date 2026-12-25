---
id: testing-quality-visual-diff-threshold-below-the-fixture-colour-gap
domain: testing
category: quality
applies_to: [pixelmatch, playwright, visual-regression]
confidence: verified
sources:
  - https://github.com/mapbox/pixelmatch/blob/main/index.js
  - https://github.com/microsoft/playwright/blob/main/packages/playwright-core/src/third_party/pixelmatch.js
  - https://github.com/beaket/ui/issues/994
  - https://github.com/juspay/svelte-ui-components/pull/626
last_verified: 2026-12-07
related: [testing-quality-tests-that-cannot-fail, testing-quality-harness-reverse-controls, qa-process-blind-llm-judgment-of-a-visual-rule]
---

# A Visual-Diff Gate Whose Per-Pixel Threshold Cannot See the Fixture's Colours

## When this applies

A pixel-diff gate (pixelmatch, Playwright `toHaveScreenshot`, any YIQ per-pixel
threshold) is the evidence that a colour feature works — an overridden
background, a theme token, a state colour — and you choose the fixture colours.
Also when such a gate stayed green after the feature was broken on purpose.

## Do this

1. **Compute the gate's per-pixel limit.** pixelmatch counts a pixel as
   different only when its squared YIQ distance exceeds
   `maxDelta = 35215 × threshold²`:

| threshold | maxDelta | Where the value comes from |
|-----------|----------|----------------------------|
| 0.1 | 352 | pixelmatch default |
| 0.2 | 1409 | Playwright `toHaveScreenshot` default |

2. **Compute the YIQ distance between the two colours the gate must tell
   apart**: the colour the working feature paints and the colour the broken
   feature would paint (usually the default). With 0–255 channels:
   `Y = .29889531R + .58662247G + .11448223B`,
   `I = .59597799R − .27417610G − .32180189B`,
   `Q = .21147017R − .52261711G + .31114694B`,
   `delta = .5053·ΔY² + .299·ΔI² + .1957·ΔQ²`.
3. **Pick fixture colours with `delta ≥ 2 × maxDelta`.** Pale pastels that a
   person reads as clearly different often score below the limit; a saturated
   colour on the override side clears it.
4. **Prove the gate with a known-bad run before trusting a green one.** Break
   the feature on purpose (the canvas ignores the override) and require the gate
   to fail; record the diff percentage of both the broken and the fixed run.

| Pair | delta | Seen at 0.1 (352)? |
|------|-------|--------------------|
| `#ffe8cc` vs `#e7f0ff` (peach override on a pale-blue default) | 338 | No — 0 differing pixels |
| `#ffe066` vs `#e7f0ff` (saturated yellow override, same default) | ≈1805 | Yes — above 2 × 352, and above 1409 |

## Edge cases

| Case | Then |
|------|------|
| The gate also has `maxDiffPixels` / `maxDiffPixelRatio` | Those count only pixels that already exceeded the per-pixel threshold; a ratio of 0 cannot rescue colours below `maxDelta` |
| The suite runs Playwright's default `threshold: 0.2` | The limit is 1409: flat greys up to 52 levels apart compare equal (beaket/ui #994) — compute delta against 1409, not 352 |
| You plan to lower `threshold` instead of changing the fixture | Measure the noise of an unchanged tree first: one suite saw self-diffs up to 1314 at threshold 0.2 (juspay PR #626), so a lower threshold can turn capture noise into failures |
| The feature changes only a thin border or text colour | The changed pixel count is small; set the ratio budget from that region's area and still run step 4 |

## Instead of

| If you are about to | Do this instead | Why |
|---------------------|-----------------|-----|
| Choose two colours because they look different on screen | Compute their YIQ delta against `maxDelta` (steps 1–3) | Perceived difference and the gate's squared-YIQ limit disagree for pale colours |
| Cite a green visual gate as proof the colour feature works | Run the broken-feature mutant first and require red (step 4) | A gate that cannot see the colour passes whether or not the feature works |

## Sources

- https://github.com/mapbox/pixelmatch/blob/main/index.js — `maxDelta = 35215 * options.threshold * options.threshold` ("35215 is the maximum possible value for the YIQ difference metric"), default `threshold: 0.1`, the `colorDelta` Y/I/Q coefficients and the `0.5053/0.299/0.1957` weights
- https://github.com/microsoft/playwright/blob/main/packages/playwright-core/src/third_party/pixelmatch.js — Playwright's bundled copy with the same `maxDelta` rule
- https://github.com/beaket/ui/issues/994 — at Playwright's default 0.2 (maxDelta 1408.6) a flat grey can shift 52 levels and still compare equal; at 0.1 the largest passing grey step is 26
- https://github.com/juspay/svelte-ui-components/pull/626 — capture noise on an unchanged tree measured up to 1314.3 at threshold 0.2
- Field observation 2026-12-07 (pixelmatch, threshold 0.1): the mutant "canvas ignores the overridden background" passed with diff 0.00% using `#ffe8cc`; with `#ffe066` the same mutant failed at diff 8.35%. The `#ffe8cc`/`#e7f0ff` delta of 338 was recomputed by hand from the coefficients above
