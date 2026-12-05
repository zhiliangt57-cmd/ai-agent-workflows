# Evals Checklist — Testing an Agent Skill

How I test a recurring agent skill (a written procedure an AI agent follows) before trusting it in daily use. The set is deliberately small: **5 test cases**. A small set built from real work catches more real failures than a large set built from imagination.

---

## 1. Build the 5 Cases from Real Past Work

- [ ] Pick cases from work that actually happened — real inputs, real deliverables. Do not invent synthetic examples when real ones exist.
- [ ] Include at least:
  - one **typical** case (the normal, happy path),
  - one **long / large** case (scale is where procedures quietly break),
  - one **messy-input** case (missing separator, ambiguous instruction, partial data),
  - one **known past failure** (a case the skill previously got wrong — this is the most valuable case in the set),
  - one **boundary** case (something close to, but outside, what the skill is for).
- [ ] For each case, save: the original input, the expected deliverable (or a description precise enough to judge against), and the specific checks that decide pass / fail.
- [ ] Freeze the cases once written. A case may only be edited to fix an error in the case itself — never to make a failing run pass (see §3).

## 2. Run and Score

- [ ] Run each case end-to-end, in a clean session, with only the skill loaded — no hints from the person running the test.
- [ ] Score each case **pass / fail** against its checks. No partial credit at the case level; note partial observations in the run notes instead.
- [ ] Record the score as `passed / 5`, plus one line per failing case naming the exact step where the output diverged from the expected deliverable.
- [ ] Save the raw outputs of the run. A score without the outputs cannot be re-judged later.

Example record:

```text
Skill:            x-longform-translation
Eval set:         v1 (5 cases from real past translations)
Result:           4 / 5
Failing case:     Case 4 — delivered a summary instead of the full translation file
Fix applied:      Added a delivery self-check gate to the skill (see §3)
Re-run:           Case 4 only, after the fix — then the full set on the next skill change
```

## 3. Fix the Skill, Not the Test

The governing rule:

> **When a test fails, fix the skill — not the test.**

- [ ] Diagnose which instruction in the skill was missing, ambiguous, or easy to skip under pressure.
- [ ] Rewrite that instruction in the skill itself, in the step where the failure happened — not in a separate note the agent may never read.
- [ ] Prefer a **gate** over advice: a check the agent must pass before proceeding (e.g. "before delivering, confirm the deliverable is the full file itself; a summary does not count") beats a general reminder to "be careful".
- [ ] Re-run the failing case. Then, on the next change to the skill, re-run the full set — a fix for one case must not silently break another.
- [ ] The only legitimate reason to change a test case is that the case itself was wrong (wrong expected output, wrong input record). Document that change and why, separately from any skill fix.

## 4. When to Re-Run

- [ ] After any edit to the skill's instructions.
- [ ] After switching the model that runs the skill.
- [ ] After a real-world failure — add it as a case (replacing the weakest existing case, or growing the set) and re-run.
- [ ] Periodically, even with no changes, to catch drift in the underlying model or tools.

## 5. What "Good" Looks Like

- A passing score that was earned against frozen, real cases — not against cases edited to fit.
- Every real failure leaves two traces: a new or updated case, and a concrete change in the skill.
- The score history is kept, so improvement (or regression) is visible over time instead of remembered.
