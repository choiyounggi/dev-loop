---
id: testing-e2e-scroll-assertions-through-user-input
domain: testing
category: e2e
applies_to: [general, playwright]
confidence: verified
sources:
  - https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overflow
  - https://www.stefanjudis.com/today-i-learned/elements-with-overflow-hidden-are-scrollable/
  - https://playwright.dev/docs/api/class-mouse
  - "Field case 2026-12 (a web canvas editor, task m1-login; recorded by the originating session): a scrollLeft-assigning test stayed green on an `overflow: hidden` mutant; the mouse.wheel version failed it"
last_verified: 2026-12-07
related: [testing-e2e-e2e-stability, testing-quality-tests-that-cannot-fail]
---

# Proving an Element Scrolls Through User Input

## When this applies

A browser E2E test must prove a container scrolls for the user (a canvas
viewport, a list, a code panel, a horizontal track), or guards a CSS change
that could stop it scrolling (`overflow`, a fixed height, a wrapper swap).

## Do this

Scroll the way a user does, then read the scroll position. Setting
`scrollLeft`/`scrollTop` or calling `scrollTo()` from script scrolls an
`overflow: hidden` element too, so such a test passes while the user cannot
scroll at all.

1. Put the pointer over the container (`locator.hover()`, or
   `page.mouse.move(x, y)` inside its box). The wheel event goes to the element
   under the pointer.
2. Send user input:

| Axis | Do |
|------|----|
| Vertical | `await page.mouse.wheel(0, dy)` |
| Horizontal | `await page.mouse.wheel(dx, 0)` |
| Keyboard path is the feature (arrow keys, Page Down) | Focus an element inside the container, then `page.keyboard.press(...)` |

3. Read the position with a retrying assertion:
   `await expect.poll(() => el.evaluate(e => e.scrollLeft)).toBeGreaterThan(0)`.
   `mouse.wheel` returns before the scroll finishes.
4. Prove the test can fail: set the container to `overflow: hidden` (or remove
   the class that makes it scroll) and require red.

## Edge cases

| Case | Then |
|------|------|
| The scrolled position is only setup for another assertion, not the thing under test | Setting `scrollLeft`/`scrollTo()` is fine there — the test does not claim the user can scroll |
| The container handles `wheel` itself and calls `preventDefault()` (a canvas that zooms on wheel) | The wheel does not scroll it, by design. Assert the product's own pan/zoom result instead of `scrollLeft` |
| The container uses `overflow: clip` | It is not a scroll container: script assignment does nothing either, so both test forms fail. The script-only trap is `hidden` |
| You read `scrollLeft` right after `mouse.wheel` and get 0 | Poll instead of reading once; the scroll may still be running |

## Instead of

| If you are about to | Do this instead | Why |
|---------------------|-----------------|-----|
| `el.scrollLeft = 748` then assert `el.scrollLeft === 748` | Hover the container, `page.mouse.wheel(748, 0)`, then poll `scrollLeft` | Script assignment scrolls an `overflow: hidden` element, so the test cannot catch a lost scrollbar |

## Sources

- https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overflow — with `hidden` the box is still a scroll container; it can be scrolled with `scrollLeft`, `scrollTo()` or by focus, but the user cannot wheel or drag to the hidden content
- https://www.stefanjudis.com/today-i-learned/elements-with-overflow-hidden-are-scrollable/ — `overflow: hidden` stays scrollable from JavaScript; `overflow: clip` does not
- https://playwright.dev/docs/api/class-mouse — `mouse.wheel(deltaX, deltaY)` dispatches a wheel event; it "may cause scrolling if they are not handled" and "does not wait for the scrolling to finish before returning"
- Field case 2026-12 (web canvas editor, Chromium, Playwright 1.65; recorded by the originating session): with `.viewport` changed to `overflow: hidden`, the version that set `scrollLeft` still passed; the `mouse.wheel` version failed with `scrollLeft` 0 (expected 748)
