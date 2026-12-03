---
id: testing-quality-differential-run-agreement
domain: testing
category: quality
applies_to: [general]
confidence: verified
sources:
  - W. M. McKeeman, "Differential Testing for Software", Digital Technical Journal 10(1), 1998, pp. 100-107
  - https://arxiv.org/abs/2410.21904
  - https://pitest.org/quickstart/basic_concepts/
  - https://stryker-mutator.io/docs/mutation-testing-elements/mutant-states-and-metrics/
  - https://github.com/denishdholaria/BrAPI-genX/pull/51
  - https://github.com/twitter-archive/diffy
last_verified: 2026-12-03
related: [testing-strategy-differential-testing, testing-quality-harness-reverse-controls, testing-quality-tests-that-cannot-fail, testing-quality-minimum-case-set, testing-quality-stale-artifact-baselines, testing-data-harness-vs-run-path-fixtures]
---

# Citing an "Agree" Verdict from a Differential Run

## When this applies

You ran two implementations of one spec on the same input, the harness reported
agreement (`EQUIVALENT`, "no diff", "N/N checks pass"), and you are about to cite
that verdict as evidence in a commit, PR, README, or report. Also when the two
sides model different amounts of state — one has a repository, cache, clock, or
session the other stubs out, omits, or hard-codes. Also when you dumped two
versions' HTTP responses over one replayed conversation or request set and the
diff came back "0 differences".

## Do this

0. **Before counting differences, count what each side returned.** Tabulate
   each side's status codes and its response or message count, and require the
   expected success status on every request (or the expected per-request status
   from a fixture) before you read the diff. Two sides that both answered 422 to
   every request compare as "same", so a run that exercised nothing reads as a
   pass. Check each side against the expected status first, then compare bodies.
   When the code under test picks a random variant (greeting wording, a shuffled
   list), pin both sides to the same seed before the run; an unpinned seed makes
   false differences that hide the real ones.

1. **Before citing agreement, write down the state each side models and diff the
   two lists.** Every entry that appears on one side only is a dimension the run
   did not compare. A side that holds no repository cannot fail for a repository
   reason, so on any input where the repository does not decide the outcome it
   agrees with the stateful side by construction.

2. **Re-run with an input that makes each asymmetric dimension decide the
   outcome, and report that verdict separately from the default-input one.**
   Pick the input from what the dimension is:

| Asymmetric state | Input that makes it decide |
|------------------|----------------------------|
| Repository / persisted rows | Empty seed, or a seed missing exactly the row the flow reads |
| Uniqueness or key constraint | Two operations writing the same key in one run |
| Cache | Cold cache, then a second run against the warm one |
| Clock / deadline / TTL | A duration past the deadline the flow enforces |
| Session or auth context | A request with the identity absent or belonging to another owner |

3. **Read the default-input verdict as its literal claim: "the two sides agree on
   inputs where the unmodelled state does not decide the outcome."** That is a
   real result and a narrow one. Publish it in that form rather than as bare
   agreement.

4. **Treat divergence under the forcing input as the run's most informative
   output, not as a harness defect.** Record which side stopped and where — the
   step at which the two traces separate localizes the fault to one side.

5. **When the state-blind side cannot represent the forcing input at all,
   record the dimension as untested.** An input the harness cannot express is a
   coverage gap, and calling it agreement asserts something the run never
   evaluated.

6. **Ground the choice of input in reachability.** A fault is detected only when
   the test reaches it, infects the state, and propagates that state to the
   observed output (the RIP conditions). On the default input the asymmetric
   dimension is never reached, so no verdict about it is possible — the same
   reason a mutation-testing tool reports **no coverage** rather than **survived**
   for a mutant no test executes.

## Edge cases

| Case | Then |
|------|------|
| Both sides model the state, and they agree | The verdict is informative for that dimension; cite it with the forcing input named so a reader can see which dimension was exercised |
| The state-blind side is a deliberate reference model (a simplified oracle) | Scope the harness's claim to the modelled subset in its own output, and add a separate check that the unmodelled subset is covered elsewhere |
| The forcing input makes both sides fail identically | Confirm they fail for the same reason before counting it as agreement; identical failure text from different causes is a coincidence, not a comparison |
| Every request in a replay got the same error on both sides (all 422, all 500) | The run compared nothing. Fix the input (in the field case, a session id the API rejected) and re-run until the status table shows the expected success status, then read the diff |
| The code under test has no seed to pin, or its randomness lives in a dependency | Run the old version twice and treat the fields that differ between those two runs as noise, the way Diffy compares a primary with a secondary before comparing the candidate; report the noise fields beside the verdict |
| Agreement is reported across a matrix of inputs, all of them defaults | The matrix size is not evidence; one forcing input per asymmetric dimension outranks a hundred default rows |
| The harness reports agreement and the score has already been published | Re-run with the forcing inputs before defending the number, and correct the citation when a dimension turns out untested |
| One side is not a run but a previously published output file | Date that file's generation before comparing, and compare row by row — an aggregate agreement between a live run and a stale artifact hides which revision produced the difference ([testing-quality-stale-artifact-baselines]) |

## Instead of

| If you are about to | Do this instead | Why |
|---------------------|-----------------|-----|
| Cite `EQUIVALENT` on the default input as proof two implementations match | Cite it as agreement on inputs where the unmodelled state does not decide, plus the separate forcing-input verdict | The state-blind side agrees by construction on the happy path, so the verdict certifies nothing about the dimension the harness exists to check |
| Add more default-shaped inputs to raise confidence | Add one input per asymmetric dimension, chosen so that dimension decides the outcome | Inputs that never reach the asymmetry re-prove the same fact; RIP requires reachability before any detection is possible |
| Read a divergence under a forcing input as the harness being too strict | Read it as the finding, and localize by the step at which the traces separate | The forcing input is the only place the harness can produce information about that dimension |
| Report one combined verdict for a run with mixed inputs | Report the default verdict and the forcing verdict as two lines | A single line lets a narrow agreement read as full coverage |
| Cite "0 differences" from a response-dump diff | Cite it beside each side's status-code table and response count | Equal error responses compare as equal, so the diff count alone cannot tell a passing run from one where no request succeeded |

## Sources

- W. M. McKeeman, "Differential Testing for Software", Digital Technical Journal 10(1), 1998, pp. 100-107 — classic foundational work on differential testing methodology
- https://arxiv.org/abs/2410.21904 — Mirian-Hosseinabadi, "Formal Analysis of Reachability, Infection and Propagation Conditions in Mutation Testing" (2024) — formalizes the RIP (reachability, infection, propagation) conditions a mutation test must satisfy to detect a fault
- https://pitest.org/quickstart/basic_concepts/ — mutation testing concepts: no coverage, survived, killed
- https://stryker-mutator.io/docs/mutation-testing-elements/mutant-states-and-metrics/ — mutant states: killed (a test failed while the mutant was active), survived (all tests passed), no coverage (no test reached the mutant)
- https://github.com/denishdholaria/BrAPI-genX/pull/51 — "Reject shared incorrect status codes in runtime differential checker": two servers returning the same wrong status had counted as agreement; the fix fails when either side returns the wrong code before comparing normalized bodies, with regression tests for both-sides-wrong and one-side-wrong
- https://github.com/twitter-archive/diffy — Diffy sends each request to a candidate, a primary and a secondary running the same known-good code; differences between primary and secondary are non-deterministic noise (timestamps, random values) filtered out of the candidate comparison
- Field case (2026-12): a replay of 196 turns through two engine versions reported 0 differences while every turn on both sides returned 422 (a non-ASCII session id). With the id fixed, 9 turns differed, all randomly chosen greeting/farewell variants; with the seed pinned to 0 on both sides the diff returned to 0
